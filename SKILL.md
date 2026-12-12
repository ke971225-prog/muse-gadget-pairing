---
name: muse-gadget-pairing
description: Pair and onboard Meta Muse accounts using the official Muse Gadget SDK (BLE pairing on a local Linux host + migration to a cloud carrier VPS with residential proxy egress + MCP verification). Use when pairing new Muse accounts, rotating device tokens, or troubleshooting Muse Gadget SDK connections.
---

# Muse Gadget SDK Pairing & Onboarding

Use this skill to pair Meta Muse accounts via the official Gadget SDK (`musegadget`) over Bluetooth Low Energy (BLE) on a local Linux host, migrate the resulting device credentials to a cloud carrier VPS behind residential proxy egress, and verify native message delivery via `muse_gadget_list` and `muse_gadget_send`.

## 1. Architecture & Prerequisites

- **Carrier Host (`<CARRIER_HOST>`)**: Cloud VPS running `musegadget@.service` systemd template, local residential proxy ports (e.g., `127.0.0.1:10809`, `10811`, `10812`), and Feishu Muse Cloud MCP (`muse_gadget_list`, `muse_gadget_send`).
- **BLE Host (`<BLE_LINUX_HOST>`)**: Local Linux machine with BlueZ Bluetooth hardware, `/usr/local/bin/musegadget`, and Tailscale connectivity to `<CARRIER_HOST>`.
- **Control Plane**: Always verify Tailscale connectivity and SSH key access before starting.

## 2. Step-by-Step Pairing Workflow

### Step 1: Start Temporary Proxy Forwarder on Carrier Host
If `<BLE_LINUX_HOST>` does not have direct residential egress, expose `<CARRIER_HOST>`'s local proxy (`127.0.0.1:<PROXY_PORT>`) on its Tailscale IP (`<CARRIER_TS_IP>:18089`) temporarily:

```bash
python3 -c '
import socket, threading
def pipe(a, b):
    try:
        while True:
            d = a.recv(65536)
            if not d: break
            b.sendall(d)
    except Exception: pass
    finally: a.close(); b.close()
s = socket.socket()
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(("<CARRIER_TS_IP>", 18089))
s.listen(64)
while True:
    c, _ = s.accept()
    u = socket.create_connection(("127.0.0.1", <PROXY_PORT>), timeout=10)
    threading.Thread(target=pipe, args=(c, u), daemon=True).start()
    threading.Thread(target=pipe, args=(u, c), daemon=True).start()
'
```

Verify from `<BLE_LINUX_HOST>`:
```bash
curl -s --max-time 8 -x http://<CARRIER_TS_IP>:18089 https://api.ipify.org
```

### Step 2: Write Token & Launch BLE Broadcast on BLE Host
`sdk_token` values expire in **10 minutes**. On `<BLE_LINUX_HOST>`:

```bash
rm -f /var/lib/musegadget/identity.json /var/lib/musegadget/pairing.json
printf "%s" "<SDK_TOKEN>" > /var/lib/musegadget/sdk_token
chmod 600 /var/lib/musegadget/sdk_token

nohup env HTTPS_PROXY=http://<CARRIER_TS_IP>:18089 HTTP_PROXY=http://<CARRIER_TS_IP>:18089 \
  /usr/local/bin/musegadget pair --timeout 600 --force >/tmp/musegadget_pair.log 2>&1 </dev/null &
sleep 3 && cat /tmp/musegadget_pair.log
```

Record the advertised BLE device name (`advertising as MuseGadgetXXXXXX`).

### Step 3: Complete Mobile App Pairing
In the target account's Muse App:
1. Go to `Settings -> Devices -> +`
2. Select `MuseGadgetXXXXXX`
3. Select the Wi-Fi network and wait for `auth_ok` / `setup complete` / `Paired.` in `/tmp/musegadget_pair.log`.

### Step 4: Migrate Credentials & Start Systemd Service
1. Archive `/var/lib/musegadget/{identity.json,pairing.json,sdk_token}` from `<BLE_LINUX_HOST>` and extract to `<CARRIER_HOST>:/var/lib/musegadget/<ACCOUNT_ID>/` (`chmod 700` dir, `chmod 600` files).
2. Create `/etc/musegadget/<ACCOUNT_ID>.env` pointing `HTTP_PROXY`/`HTTPS_PROXY` to `http://127.0.0.1:<PROXY_PORT>` (balance accounts evenly across residential egress ports).
3. Enable and start the service:
   ```bash
   systemctl enable --now musegadget@<ACCOUNT_ID>.service
   systemctl is-active musegadget@<ACCOUNT_ID>.service
   ls -la /run/musegadget/<ACCOUNT_ID>.sock
   ```
4. **Close the temporary `18089` forwarder** on `<CARRIER_HOST>` (`pkill -f '[f]wd18089.py'`).

### Step 5: Verify via MCP
1. Call `muse_gadget_list` and confirm `<ACCOUNT_ID>` shows `service_status: "active"`, `socket_ready: true`, `ready: true`.
2. Call `muse_gadget_send` with `account_id: "<ACCOUNT_ID>"`, a short first-person test message, and `wait_seconds: 20` to confirm real reply delivery.

## 3. Troubleshooting Guardrails

- **Windows Tailscale `NoState`**: If `tailscale status` reports `Logged out`, logging into the web console alone is not enough — authorize the local device using the CLI login URL.
- **SSH `AllowTcpForwarding no`**: If `ProxyJump` (`-J`) fails with `Connection closed`, connect directly over Tailscale instead of jumping through the carrier VPS.
- **`pkill -f` Self-Kill Trap**: Always bracket the first character (`pkill -f '[f]wd18089.py'`) so the remote SSH shell does not kill itself.
- **State Directory**: `musegadget pair` reads/writes `/var/lib/musegadget/{identity.json,pairing.json,sdk_token}` directly; always verify timestamps before migrating.
