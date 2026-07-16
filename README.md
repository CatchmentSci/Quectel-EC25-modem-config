# Sixfab EC25 LTE Modem on Raspberry Pi 5

A field-tested configuration for running a Quectel EC25 LTE modem on a Raspberry Pi 5 through the Sixfab 3G/4G LTE Base HAT.

The setup uses:

- Raspberry Pi OS based on Debian Trixie
- the Linux `qmi_wwan` driver in raw-IP mode
- `libqmi` and `qmi-network`
- a modem-resident 3GPP data profile
- `udhcpc` for IPv4 configuration
- a custom systemd-supervised connection manager
- staged recovery with rate-limited modem resets

The final configuration deliberately does **not** use `qmi-proxy`, ModemManager, or NetworkManager to control the cellular interface.

> Replace all values written as `<PLACEHOLDER>` with settings supplied by your mobile network. Never commit SIM PINs, APN passwords, private keys, private IP addresses, or remote-access credentials to a public repository.

---

## Hardware

This configuration was developed using:

- Raspberry Pi 5
- Sixfab 3G/4G LTE Base HAT
- Quectel EC25 mini-PCIe modem
- LTE antennas connected to the modem
- activated data SIM

Use a stable power supply sized for both the Raspberry Pi 5 and the modem. Cellular modems can draw short current peaks that may expose marginal power or USB connections.

---

## Architecture

```text
Mobile network
      |
Quectel EC25
      |
qmi_wwan in raw-IP mode
      |
qmi-network owns the QMI CID and packet-data handle
      |
udhcpc configures IPv4, route and DNS
      |
sixfab-qmi-manager monitors end-to-end connectivity
      |
systemd supervises the manager process
```

The manager treats proven internet connectivity as the primary health signal. It does not rebuild a working bearer because of a single failed QMI status query.

---

## 1. Confirm that the modem is detected

Connect the Base HAT and modem, then run:

```bash
lsusb
lsusb -t
```

For an EC25, the USB device normally appears with vendor and product IDs similar to:

```text
2c7c:0125 Quectel Wireless Solutions Co., Ltd. EC25 LTE modem
```

Check that the expected devices exist:

```bash
ls /dev/cdc-wdm* /dev/ttyUSB* 2>/dev/null
ip -br link
```

A typical EC25 QMI installation exposes:

```text
/dev/cdc-wdm0
/dev/ttyUSB0
/dev/ttyUSB1
/dev/ttyUSB2
/dev/ttyUSB3
wwan0
```

The exact `cdc-wdm` and network-interface numbers can change after a modem reset. The supplied manager discovers the matching QMI device and interface dynamically.

---

## 2. Install the required packages

```bash
sudo apt update
sudo apt install -y \
  libqmi-utils \
  udhcpc \
  curl
```

Verify the tools:

```bash
qmicli --version
qmi-network --help
udhcpc --help
```

---

## 3. Prevent competing network managers

Only one component should control the modem.

### Disable ModemManager

```bash
sudo systemctl disable --now ModemManager.service
```

Check:

```bash
systemctl is-active ModemManager.service
systemctl is-enabled ModemManager.service
```

The expected states are `inactive` and `disabled`.

### Mark the EC25 interface as unmanaged by NetworkManager

Create a udev rule:

```bash
sudo tee /etc/udev/rules.d/80-sixfab-ec25-unmanaged.rules >/dev/null <<'EOF'
SUBSYSTEM=="net", ATTRS{idVendor}=="2c7c", ATTRS{idProduct}=="0125", ENV{NM_UNMANAGED}="1"
EOF
```

Reload the rules:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger
```

After reconnecting or resetting the modem, verify:

```bash
udevadm info \
  --query=property \
  --path=/sys/class/net/wwan0 |
grep '^NM_UNMANAGED='
```

Expected:

```text
NM_UNMANAGED=1
```

---

## 4. Check modem state and registration

Check the modem operating mode:

```bash
sudo qmicli -p -d /dev/cdc-wdm0 \
  --dms-get-operating-mode
```

Expected:

```text
Mode: 'online'
```

Check mobile-network registration:

```bash
sudo qmicli -p -d /dev/cdc-wdm0 \
  --nas-get-serving-system
```

A usable LTE registration normally includes:

```text
Registration state: 'registered'
PS: 'attached'
Radio interfaces:
    [0]: 'lte'
```

Optional signal diagnostics:

```bash
sudo qmicli -p -d /dev/cdc-wdm0 \
  --nas-get-signal-strength
```

---

## 5. Create a persistent modem data profile

List existing 3GPP profiles first:

```bash
sudo qmicli -p -d /dev/cdc-wdm0 \
  --wds-get-profile-list=3gpp
```

Do not create duplicate profiles.

Create a modem-resident profile using the settings supplied by the mobile network:

```bash
sudo qmicli -p -d /dev/cdc-wdm0 \
  --wds-create-profile="3gpp,name=<PROFILE_NAME>,apn=<APN>,pdp-type=IP,auth=PAP,username=<APN_USERNAME>,password=<APN_PASSWORD>"
```

Example output:

```text
Profile created:
    Profile type: '3gpp'
    Profile index: '2'
```

Record the returned profile index. The examples below use `2`; replace it with the actual value.

Some networks use no authentication or CHAP rather than PAP. Use the authentication method required by the SIM provider.

List the profiles again to confirm creation:

```bash
sudo qmicli -p -d /dev/cdc-wdm0 \
  --wds-get-profile-list=3gpp
```

---

## 6. Configure `qmi-network`

Create `/etc/qmi-network.conf`:

```bash
sudo tee /etc/qmi-network.conf >/dev/null <<'EOF'
PROFILE=2
IP_TYPE=4
EOF
```

Set restrictive permissions:

```bash
sudo chown root:root /etc/qmi-network.conf
sudo chmod 600 /etc/qmi-network.conf
```

Verify:

```bash
sudo cat /etc/qmi-network.conf
sudo stat -c '%a %U:%G %n' /etc/qmi-network.conf
```

Expected:

```text
600 root:root /etc/qmi-network.conf
```

### Why `PROXY=yes` is omitted

The final tested configuration has one dedicated process controlling the QMI device. It therefore does not require `qmi-proxy`.

Removing proxy use also avoids introducing another process and another layer of QMI client-state management into the recovery path.

---

## 7. Disable modem-side WDS autoconnect

The modem must not create an unowned packet-data session before `qmi-network` starts.

Disable autoconnect:

```bash
sudo qmicli -p -d /dev/cdc-wdm0 \
  --wds-set-autoconnect-settings=disabled
```

Verify:

```bash
sudo qmicli -p -d /dev/cdc-wdm0 \
  --wds-get-autoconnect-settings
```

Expected:

```text
Status: 'disabled'
```

The connection manager repeats this check at startup and after a modem reset.

---

## 8. Perform the first clean manual connection

Stop any session already owned by `qmi-network`:

```bash
sudo qmi-network /dev/cdc-wdm0 stop 2>/dev/null || true
sudo rm -f /tmp/qmi-network-state-cdc-wdm*
```

Flush old Linux network settings:

```bash
sudo ip address flush dev wwan0 2>/dev/null || true
sudo ip route flush dev wwan0 2>/dev/null || true
```

Set raw-IP mode:

```bash
sudo ip link set wwan0 down
echo Y | sudo tee /sys/class/net/wwan0/qmi/raw_ip
sudo ip link set wwan0 up
```

Verify:

```bash
cat /sys/class/net/wwan0/qmi/raw_ip
```

Expected:

```text
Y
```

Start the numbered modem profile:

```bash
sudo qmi-network /dev/cdc-wdm0 start
```

A successful start includes a saved client ID and packet-data handle:

```text
Saving state ... CID: ...
Saving state ... PDH: ...
Network started successfully
```

Check ownership and status:

```bash
ls -l /tmp/qmi-network-state-cdc-wdm0
sudo qmi-network /dev/cdc-wdm0 status
```

Expected:

```text
Status: connected
```

Request IPv4 configuration:

```bash
sudo udhcpc -q -f -i wwan0
```

Check the result:

```bash
ip -4 address show wwan0
ip route
```

Test internet access and DNS:

```bash
ping -I wwan0 -c 5 1.1.1.1
ping -I wwan0 -c 5 8.8.8.8
ping -I wwan0 -c 5 example.com
```

Do not continue to automatic startup until the manual profile-based connection works.

---

## 9. Install the connection manager

Place the manager script in the repository as:

```text
scripts/sixfab-qmi-manager
```

Install it:

```bash
sudo install \
  -o root \
  -g root \
  -m 750 \
  scripts/sixfab-qmi-manager \
  /usr/local/sbin/sixfab-qmi-manager
```

Validate its shell syntax:

```bash
sudo bash -n /usr/local/sbin/sixfab-qmi-manager
```

No output means the syntax is valid.

The manager dynamically discovers:

- `/dev/cdc-wdm*`
- the network interface attached to the same USB QMI device
- the corresponding `qmi-network` state file

### Recovery policy

The tested manager uses these key settings:

```bash
CHECK_INTERVAL=30
HEARTBEAT_INTERVAL=900
FAILED_RECOVERY_RETRY=300
HEALTH_FAILURE_LIMIT=3
RECONNECT_ATTEMPTS=1
MODEM_RESET_COOLDOWN=1800
RESET_AFTER_FAILED_RECOVERY_CYCLES=3
PING_TARGETS=("1.1.1.1" "8.8.8.8")
```

The recovery sequence is:

1. Accept isolated packet loss without intervention.
2. Require three consecutive failed health checks.
3. Attempt DHCP repair when the address or default route is missing.
4. Perform one controlled packet-session reconnect.
5. Wait five minutes before another failed recovery cycle.
6. Reset the modem only after three failed recovery cycles.
7. Suppress further modem resets for 30 minutes.
8. Avoid rebooting the entire Raspberry Pi automatically.

The manager also checks HTTP connectivity when both ICMP targets fail.

---

## 10. Install the systemd service

Create `/etc/systemd/system/sixfab-qmi-manager.service`:

```ini
[Unit]
Description=Sixfab EC25 persistent QMI connection manager
StartLimitIntervalSec=300
StartLimitBurst=5

[Service]
Type=exec
ExecStart=/usr/local/sbin/sixfab-qmi-manager
Restart=on-failure
RestartSec=15
TimeoutStopSec=30
KillMode=control-group
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

Install, enable and start it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now sixfab-qmi-manager.service
```

Check the service:

```bash
systemctl status sixfab-qmi-manager.service \
  -l \
  --no-pager
```

Follow its log:

```bash
journalctl -u sixfab-qmi-manager.service -f
```

A healthy startup should show either:

```text
Adopted existing healthy qmi-network session
```

or a new controlled connection sequence ending with:

```text
Cellular internet connection is operational
```

---

## 11. Verify automatic operation

Check the main components:

```bash
systemctl is-active sixfab-qmi-manager.service
sudo qmi-network /dev/cdc-wdm0 status
ip -4 address show wwan0
ip route
```

Check end-to-end connectivity:

```bash
ping -I wwan0 -c 5 1.1.1.1
ping -I wwan0 -c 5 8.8.8.8
ping -I wwan0 -c 5 example.com
```

Check recent manager messages:

```bash
sudo journalctl \
  -u sixfab-qmi-manager.service \
  --since "1 hour ago" \
  --no-pager
```

A healthy system is mostly quiet, with a heartbeat approximately every 15 minutes:

```text
Health check passed: modem registered, IPv4 configured, internet reachable
```

---

## 12. Recovery tests

Perform these tests only while local keyboard and display access are available.

### Remove the IPv4 address

```bash
sudo ip address flush dev wwan0
```

The manager should detect incomplete IPv4 configuration and run DHCP again.

### Stop the packet session

```bash
sudo qmi-network /dev/cdc-wdm0 stop
```

The manager should recreate the packet session and restore IPv4 connectivity.

### Reset the modem

```bash
sudo qmicli -p -d /dev/cdc-wdm0 \
  --dms-set-operating-mode=reset
```

A reset temporarily removes the USB interfaces. The manager should wait for re-enumeration, rediscover the device, disable modem autoconnect, wait for registration and reconnect.

### Kill the manager process

```bash
PID="$(
  systemctl show \
    --property=MainPID \
    --value \
    sixfab-qmi-manager.service
)"

sudo kill -9 "$PID"
```

Systemd should restart it after approximately 15 seconds.

---

## 13. Stability testing

A single ICMP packet can be lost on a healthy cellular connection. Use repeated checks and inspect whether failures are isolated or consecutive.

### Six-hour test

```bash
nohup bash -c '
for i in $(seq 1 720); do
    printf "%s " "$(date -Is)"

    if ping -I wwan0 -c 1 -W 5 1.1.1.1 >/dev/null 2>&1; then
        echo PASS
    else
        echo FAIL
    fi

    sleep 30
done
' > ~/sixfab_6h_stability.log 2>&1 &
```

Count failures:

```bash
grep -c 'FAIL' ~/sixfab_6h_stability.log
```

Show their surrounding records:

```bash
grep -n -B 2 -A 2 'FAIL' ~/sixfab_6h_stability.log
```

Isolated failures surrounded by successful checks are normal packet loss. Consecutive failures indicate an interruption.

### Twenty-four-hour test

This version accepts either of two external targets:

```bash
nohup bash -c '
for i in $(seq 1 1440); do
    printf "%s " "$(date -Is)"

    if ping -I wwan0 -c 1 -W 5 1.1.1.1 >/dev/null 2>&1 ||
       ping -I wwan0 -c 1 -W 5 8.8.8.8 >/dev/null 2>&1; then
        echo PASS
    else
        echo FAIL
    fi

    sleep 60
done
' > ~/sixfab_24h_stability.log 2>&1 &
```

Review recovery actions:

```bash
sudo journalctl \
  -u sixfab-qmi-manager.service \
  --since "24 hours ago" \
  --no-pager |
grep -E \
  'External connectivity check failed|Controlled reconnect|Starting profile-based|Cellular internet connection is operational|Resetting EC25|control device has disappeared'
```

The important criteria are:

- isolated packet loss does not trigger recovery;
- short outages recover automatically;
- modem resets are uncommon;
- the manager does not enter a rapid reconnect loop;
- no outage remains unrecovered indefinitely.

---

## 14. Persistent, bounded logs

Create a journald drop-in:

```bash
sudo mkdir -p /etc/systemd/journald.conf.d

sudo tee /etc/systemd/journald.conf.d/50-sixfab-field.conf >/dev/null <<'EOF'
[Journal]
Storage=persistent
SystemMaxUse=100M
MaxRetentionSec=14day
EOF
```

Restart journald:

```bash
sudo systemctl restart systemd-journald
journalctl --disk-usage
```

---

## Troubleshooting

### `QMI protocol error (26): NoEffect`

When this occurs during `qmi-network start`, the modem commonly already has an active packet-data context.

Check:

```bash
sudo qmicli -p -d /dev/cdc-wdm0 \
  --wds-get-autoconnect-settings

sudo qmicli -p -d /dev/cdc-wdm0 \
  --wds-get-current-settings
```

Disable modem-side autoconnect:

```bash
sudo qmicli -p -d /dev/cdc-wdm0 \
  --wds-set-autoconnect-settings=disabled
```

Attempt to clear the automatic context:

```bash
sudo qmicli -p -d /dev/cdc-wdm0 \
  --wds-stop-network=disable-autoconnect || true
```

When this returns:

```text
QMI protocol error (15): OutOfCall
```

there is no active data call, which is the desired clean state before retrying `qmi-network start`.

### QMI and DHCP succeed but internet traffic fails

Check:

```bash
sudo qmi-network /dev/cdc-wdm0 status
ip -4 address show wwan0
ip route
sudo qmicli -p -d /dev/cdc-wdm0 \
  --wds-get-current-settings
```

A valid QMI session and DHCP lease do not guarantee that the upstream mobile data path is currently passing traffic. The manager waits for repeated end-to-end failures before reconnecting and escalates slowly to avoid unnecessary reset loops.

### `wwan0` disappears during a modem reset

A deliberate EC25 reset causes the modem to leave and rejoin the USB bus. Kernel messages may include:

```text
USB disconnect
qmi_wwan ... unregister
New USB device found
cdc-wdm0: USB WDM device
qmi_wwan ... register
```

This is expected when it occurs immediately after a commanded modem reset.

Check recent kernel messages:

```bash
sudo journalctl -k --since "15 minutes ago" --no-pager |
grep -Ei \
  'USB disconnect|2c7c|Quectel|qmi_wwan|cdc-wdm|ttyUSB|reset|under.?voltage'
```

Unexpected USB disconnects that occur without a commanded reset should prompt checks of the power supply, USB connection, HAT seating and modem hardware.

### Check for Raspberry Pi power warnings

```bash
vcgencmd get_throttled
```

A result of:

```text
throttled=0x0
```

means that no under-voltage or throttling flags have been recorded since boot.

### Check signal and registration

```bash
sudo qmicli -p -d /dev/cdc-wdm0 \
  --nas-get-signal-strength

sudo qmicli -p -d /dev/cdc-wdm0 \
  --nas-get-serving-system
```

Poor radio conditions can cause packet loss or temporary bearer interruption even while the modem remains registered.

---

## Security and public-repository guidance

Do not publish:

- APN usernames or passwords
- SIM PIN or PUK values
- modem IMEI or SIM ICCID
- private or carrier-assigned IP addresses from logs
- Tailscale, VPN or SSH credentials
- hostnames that identify a private deployment
- private keys
- full modem profile dumps containing credentials

Recommended practices:

- keep `/etc/qmi-network.conf` owned by `root`;
- use mode `600` for configuration files;
- use mode `750` for the root-owned manager script;
- store APN credentials only in the modem profile, not in the repository;
- replace real carrier values with placeholders in public documentation;
- inspect logs before attaching them to a public issue.

---

## Useful commands

```bash
# Hardware
lsusb
lsusb -t
ls /dev/cdc-wdm* /dev/ttyUSB* 2>/dev/null
ip -br link

# Modem state
sudo qmicli -p -d /dev/cdc-wdm0 --dms-get-operating-mode
sudo qmicli -p -d /dev/cdc-wdm0 --nas-get-serving-system
sudo qmicli -p -d /dev/cdc-wdm0 --nas-get-signal-strength

# Data connection
sudo qmi-network /dev/cdc-wdm0 status
sudo qmicli -p -d /dev/cdc-wdm0 --wds-get-current-settings
ip -4 address show wwan0
ip route

# Service
systemctl status sixfab-qmi-manager.service --no-pager
journalctl -u sixfab-qmi-manager.service -f

# Connectivity
ping -I wwan0 -c 5 1.1.1.1
ping -I wwan0 -c 5 8.8.8.8
```

---

## Tested behaviour

The final configuration has been exercised through manual disconnects, modem resets, service-process termination and multi-hour connectivity tests.

Observed isolated single-packet losses did not trigger unnecessary recovery. A brief sustained interruption was automatically repaired by one controlled packet-session reconnect, without requiring a modem reset.

---

## Licence

Add the licence appropriate for your repository and project.
