# Issue:
My Arduino Uno Q was connecting to the 5GHz network, when I needed it to connect to 2.4GHz

# Solution:
## 1. Check which Wi-Fi Access Points visible:
```
nmcli -f IN-USE,SSID,BSSID,CHAN,FREQ,SIGNAL device wifi list
```
- SSID: network name
- BSSID: MAC address
- FREQ: frequency
- SIGNAL: signal strength

## 2. Create Connection for 2.4GHz

```
sudo nmcli connection add \
  type wifi \
  con-name fritz-test-1 \
  ifname wlan0 \
  ssid "HOSTNAME" \
  wifi.bssid AA:BB:CC:DD:EE:FF \
  wifi-sec.key-mgmt wpa-psk \
  wifi-sec.psk "YOUR_WIFI_PASSWORD" \
  ipv4.method auto \
  ipv6.method auto
```

## 3. Activate connection

```
sudo nmcli connection up fritz-test-1
```

## 4. Test Connection

```
ping 1.1.1.1
```
