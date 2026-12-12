# Wireless Security Hardening and IoT Segmentation

## Objective

Reduce wireless authentication risks and limit
potential lateral movement from untrusted IoT devices.

## Implemented Security Controls

- Configured a dedicated guest network for IoT devices.
- Established separate trusted and guest IPv4 subnets.
- Configured a dedicated guest firewall zone.
- Enabled WPA2/WPA3-SAE transition mode on 5 GHz guest Wi-Fi.
- Enabled guest wireless client isolation.
- Preserved guest-to-WAN internet connectivity.

## Network Architecture

Trusted LAN: 192.168.8.0/24
Guest LAN: 192.168.9.0/24
Guest gateway: 192.168.9.1

## Wireless Authentication

- Main 2.4 GHz: WPA2-PSK
- Main 5 GHz: WPA2-PSK
- Guest 5 GHz: WPA2/WPA3-SAE transition mode
- Guest 2.4 GHz: Disabled
- Upstream repeater: WPA2-PSK

## Validation Results

- Separate guest subnet: PASS
- Guest access to trusted router SSH: DENIED
- Guest access to trusted router HTTPS: DENIED
- Guest internet connectivity: PASS
- WPA2/WPA3 configuration: VERIFIED
- Wireless client isolation configuration: VERIFIED

## Security Benefits

- Reduced exposure of trusted management services.
- Established separate network trust boundaries.
- Reduced potential for IoT lateral movement.
- Improved wireless authentication capabilities.
- Maintained compatibility with WPA2 devices.

## Residual Risks and Limitations

- Main wireless networks remain on WPA2-PSK.
- WPA3 negotiation by individual clients not verified.
- Full guest-to-LAN isolation not independently verified.
- Guest-to-guest isolation requires functional testing.
- Guest gateway management access not tested.
- IPv6 segmentation not assessed.
- Firmware upgrade remains pending.

## Evidence

validation/wireless-security-validation.txt
validation/guest-network-isolation.txt
validation/guest-firewall-policy.txt
