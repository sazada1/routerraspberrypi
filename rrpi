Thanks for the clarification! Since you’re running **OpenWrt on Raspberry Pi** and using **WWAN (wwan0)** for your public connection, I’ll help you adapt the script for this setup. I'll make sure that it works for **OpenWrt on Raspberry Pi** with **OpenVPN**, **raw-nft NAT**, and **policy-based routing (PBR)**, while using **wwan0** as the public interface.

### Here's the fully adapted script for **OpenWrt on Raspberry Pi** with **WWAN** (`wwan0` as your public interface):

---

```sh
#!/bin/sh
# OpenWrt Road-Warrior Setup on Raspberry Pi using WWAN (wwan0)
# OpenVPN server (no data encryption) + PBR (Road-Warrior -> external tun*) via raw-nft
# SSH/LuCI management via mgmt table (no firewall rules), web access for downloading .ovpn

# --------- UI helpers ----------
say() { printf "\033[1;32m[RW]\033[0m %s\n" "$*"; }
warn() { printf "\033[1;33m[RW]\033[0m %s\n" "$*"; }
err()  { printf "\033[1;31m[RW]\033[0m %s\n" "$*"; }

# --------- small helpers ----------
ask_var() {
  local _q="$1" _name="$2" _def="${3:-}"; local _val
  printf "%s [%s]: " "$_q" "$_def"; read -r _val || true
  eval "$_name=\"${_val:-$_def}\""
}

check_interface() { ip link show "$1" >/dev/null 2>&1; }
have_bin() { command -v "$1" >/dev/null 2>&1; }

say "=== Road-Warrior Auto Setup (OpenWrt) ==="
say "Checking basic parameters..."

# --------- detection ----------
PUB_DEV="wwan0"  # Public interface is WWAN
PUB_GW="$(ip -4 route show default 2>/dev/null | awk '{print $3; exit}')"
PUB_IP="$(ip -4 -o addr show dev "$PUB_DEV" 2>/dev/null | awk '{print $4}' | cut -d/ -f1 )"

say "Public dev: $PUB_DEV"
say "Public IP : ${PUB_IP:-UNKNOWN}"
say "Public GW : ${PUB_GW:-UNKNOWN}"

if ! check_interface "$PUB_DEV"; then
  err "Public interface $PUB_DEV not found — aborting."
  exit 1
fi

# --------- packages ----------
say "=== Installing base packages ==="
opkg update || warn "opkg update: errors occurred (continuing)"
install_pkg() {
  local p="$1"
  say "Installing: $p"
  opkg install -V1 "$p" >/dev/null 2>&1 || warn "Failed to install $p (continuing)"
}
for p in ca-bundle curl wget jq ip-full iptables-nft nftables nftables-json iptables-mod-nat-extra \
         openssl-util luci luci-ssl luci-compat luci-app-openvpn \
         openvpn-openssl kmod-tun openvpn-easy-rsa unzip nano; do
  install_pkg "$p"
done

# --------- root password (stable input) ----------
say "=== Root password (also for LuCI) ==="
if [ -z "${ROOT_PW:-}" ]; then
  TTY=/dev/tty
  if [ -r "$TTY" ]; then
    printf "Enter root password (Enter = keep current / set 12345 if empty): " >"$TTY"
    stty -echo <"$TTY" 2>/dev/null || true
    IFS= read -r ROOT_PW <"$TTY" || ROOT_PW=""
    stty echo <"$TTY" 2>/dev/null || true
    printf "\n" >"$TTY"
  else
    warn "TTY not available — skipping interactive input (will keep current password or set 12345 if empty)."
    ROOT_PW="12345"
  fi
fi

# Set password
if [ -n "${ROOT_PW:-}" ]; then
  printf "%s\n%s\n" "$ROOT_PW" "$ROOT_PW" | passwd root >/dev/null 2>&1 && {
    say "✓ Root password set (user-defined)";
  } || warn "Failed to set user-defined password"
else
  printf "%s\n%s\n" "12345" "12345" | passwd root >/dev/null 2>&1 && {
    say "✓ Root password set: 12345";
  } || warn "Failed to set default password"
fi

# --------- OpenVPN server (tun0) ----------
say "=== Configuring OpenVPN server (tun0) ==="
ask_var "OpenVPN port (UDP)" OPORT "1194"
ask_var "Client name (ovpn file)" CLIENT "client1"
ask_var "VPN IPv4 subnet" VPN4_NET "10.99.0.0/24"
ask_var "VPN IPv6 subnet" VPN6_NET "fd42:4242:4242:1::/64"

OVPN_PKI="/etc/openvpn/pki"; mkdir -p "$OVPN_PKI"
cat > "$OVPN_PKI/openssl.cnf" << 'EOF_OCNF'
[ req ]
default_bits = 2048
prompt = no
default_md = sha256
distinguished_name = dn

[ dn ]
CN = OpenWrt-VPN-CA

[ v3_ca ]
basicConstraints = critical,CA:TRUE
keyUsage = critical,keyCertSign,cRLSign
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid:always,issuer

[ server ]
basicConstraints = CA:FALSE
keyUsage = digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer

[ client ]
basicConstraints = CA:FALSE
keyUsage = digitalSignature
extendedKeyUsage = clientAuth
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid,issuer
EOF_OCNF

[ -f "$OVPN_PKI/ca.crt" ] || {
  openssl genrsa -out "$OVPN_PKI/ca.key" 2048
  openssl req -new -x509 -days 3650 -key "$OVPN_PKI/ca.key" -out "$OVPN_PKI/ca.crt" \
    -subj "/CN=OpenWrt-VPN-CA" -extensions v3_ca -config "$OVPN_PKI/openssl.cnf"
  say "✓ CA created"
}

# Generate server certificate
[ -f "$OVPN_PKI/server.crt" ] || {
  openssl genrsa -out "$OVPN_PKI/server.key" 2048
  openssl req -new -key "$OVPN_PKI/server.key" -out "$OVPN_PKI/server.csr" -subj "/CN=server" \
    -config "$OVPN_PKI/openssl.cnf"
  openssl x509 -req -in "$OVPN_PKI/server.csr" -CA "$OVPN_PKI/ca.crt" -CAkey "$OVPN_PKI/ca.key" \
    -CAcreateserial -out "$OVPN_PKI/server.crt" -days 3650 -extensions server -extfile "$OVPN_PKI/openssl.cnf"
  say "✓ Server certificate created"
}

# Generate client certificate
[ -f "$OVPN_PKI/$CLIENT.crt" ] || {
  openssl genrsa -out "$OVPN_PKI/$CLIENT.key" 2048
  openssl req -new -key "$OVPN_PKI/$CLIENT.key" -out "$OVPN_PKI/$CLIENT.csr" -subj "/CN=$CLIENT" \
    -config "$OVPN_PKI/openssl.cnf"
  openssl x509 -req -in "$OVPN_PKI/$CLIENT.csr" -CA "$OVPN_PKI/ca.crt" -CAkey "$OVPN_PKI/ca.key" \
    -CAcreateserial -out "$OVPN_PKI/$CLIENT.crt" -days 3650 -extensions client -extfile "$OVPN_PKI/openssl.cnf"
  say "✓ Client certificate created"
}

# Generate TLS crypt key
openvpn --genkey secret "$OVPN_PKI/tc.key" 2>/dev/null && say "✓ TLS-crypt key generated"

OVPN4="${VPN4_NET%/*}"; MASK4="$(cidr2mask "$VPN4_NET")"

# Configure OpenVPN settings
uci -q delete openvpn.rw
uci set openvpn.rw=openvpn
uci set openvpn.rw.enabled='1'
uci set openvpn.rw.dev='tun'
uci set openvpn.rw.proto='udp'
uci set openvpn.rw.port="$OPORT"
uci set openvpn.rw.topology='subnet'
uci set openvpn.rw.server="$OVPN4 $MASK4"
uci set openvpn.rw.server_ipv6="$VPN6_NET"
uci set openvpn.rw.keepalive='10 60'
uci set openvpn.rw.persist_key='1'
uci set openvpn.rw.persist_tun='1'
uci set openvpn.rw.explicit_exit_notify='1'
uci add_list openvpn.rw.data_ciphers='none'
uci set openvpn.rw.data_ciphers_fallback='none'
uci set openvpn.rw
```
