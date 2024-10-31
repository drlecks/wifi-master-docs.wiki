# Wi-Fi Network Information

The **Wi-Fi Network Information** step provides essential details about the current network you are connected to. This analysis step helps you understand key aspects of the network, which can aid in identifying potential security risks or performance issues.

## What This Step Does

This step retrieves and displays the following network information:

- **SSID (Service Set Identifier)**: The name of the Wi-Fi network.
- **BSSID (Basic Service Set Identifier)**: The unique identifier for the access point (typically its MAC address). 
- **Signal Strength (RSSI)**: The received signal strength indicator, which reflects the quality of the connection.
- **Security Type**: Identifies the security protocol being used (e.g., WPA2, WPA3, Open).
- **IP Address**: The IP address assigned to your device by the router.
- **Gateway IP**: The IP address of the router (gateway) that your device is connected to.
- **Public IP**: The public IP address of this network.
- **Channel Info**: Basic information about the network's channel: Frequency (e.g., 2.4 GHz, 5 GHz), number, congestion...

## Why It’s Important

Understanding these key network properties is crucial for assessing the security and reliability of the Wi-Fi connection. For example:
- **Unsecured Networks**: If the security type is "Open" or using weak encryption (like WEP), the network is vulnerable to attacks.
- **Gateway IP Discrepancies**: If the IP address of the router doesn’t match the expected range (e.g., a private IP like 192.168.x.x or 10.x.x.x), it could indicate a rogue access point.
- **Signal Strength**: A weak signal may cause intermittent disconnections or slow performance, which could also point to a poorly configured network.
- **Frequency Mismatch**: Connecting to the wrong frequency band (e.g., 2.4 GHz instead of 5 GHz) may lead to slower speeds or higher interference.

## How Wi-Fi Master Enhances This Step

- **Security Alerts**: If Wi-Fi Master detects an insecure or weak network, it will flag this during the analysis, allowing you to take immediate action.

---

This step serves as a foundational check before deeper security analyses, like detecting rogue DHCP servers or ARP spoofing.

[Back to the index](../Home.md)