# Connected Devices

The **Connected Devices** step discovers and lists all the devices connected to your local network. This analysis step is crucial for identifying unauthorized devices or potential security threats within your network.

## What This Step Does

Wi-Fi Master performs device discovery using three different techniques to ensure a comprehensive scan of all devices in your network:

### 1. Subnet Querying (Ping Sweep)
In this method, Wi-Fi Master sends ICMP (ping) requests to each IP address within the local subnet. If a device responds, it’s considered as an active device. This technique is reliable for discovering devices that respond to ICMP packets, such as computers, phones, and smart TVs.

### 2. UPnP (Universal Plug and Play)
UPnP is a protocol that allows devices on a network to automatically discover each other. Wi-Fi Master uses UPnP to query for devices that have UPnP services enabled (e.g., smart TVs, media servers, game consoles). This method is particularly useful for identifying devices offering services like media sharing or remote access.

### 3. mDNS (Multicast DNS)
mDNS is another discovery protocol that helps find devices on a local network. It’s commonly used by devices like printers, cameras, and smart home gadgets (e.g., Apple devices use a protocol called Bonjour which is based on mDNS). Wi-Fi Master leverages mDNS to identify devices broadcasting their services.

## Why It’s Important

Identifying all connected devices is essential for network security. For example:
- **Unauthorized Devices**: If you find a device that you don’t recognize, it could be an unauthorized user or device connected to your network.
- **Rogue Devices**: Some attackers may set up rogue devices that try to mimic legitimate ones. Recognizing unknown or unusual device types can help mitigate this risk.
- **Service Detection**: Some devices may expose unnecessary or risky services (like web servers or media shares), making them targets for attacks. Detecting these services can help ensure proper security configurations.
- **Unsecured Servers**: Devices exposing FTP, Telnet, or HTTP services without proper security could be exploited by attackers.

## How Wi-Fi Master Enhances This Step

- **Comprehensive Discovery**: Using three discovery techniques ensures that no device slips through the cracks, even if it doesn’t respond to pings or traditional queries.
- **Device Fingerprinting**: Wi-Fi Master attempts to identify the device type, manufacturer, and sometimes even the model, based on the data collected. This helps you quickly recognize familiar devices and spot any unusual ones.
- **Detailed Analysis**: For each device, Wi-Fi Master checks for open ports and identifies the associated service. This gives a clear picture of what each device is doing on the network.
- **Risk Evaluation**: If a port associated with surveillance cameras or file-sharing services is found on an unexpected device, Wi-Fi Master raises an alert, helping you identify potential spy devices or rogue services.

### Information Collected

For each device detected, Wi-Fi Master gathers:
- **IP Address**: The network address of the device.
- **Device Type**: Information about the device type and role on the network (e.g., smart TV, smartphone, laptop).
- **Open Ports**: List of open ports and the services running on them.
- **Service Names**: The name of the service identified by the open port.

---

By detecting all devices on the local network, this step helps maintain visibility over network activity, highlighting potential intrusions or security risks. 
