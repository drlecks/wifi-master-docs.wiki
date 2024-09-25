# Spy Devices

The **Spy Devices** step scans the network for devices that expose services on common ports. These services could potentially be used for surveillance, file sharing, or other security-compromising activities. This step helps identify devices that might be acting as "spy devices," such as rogue cameras or unauthorized servers.

## What This Step Does

Wi-Fi Master performs a port scan on all detected devices in the network, checking for open ports commonly associated with specific services. The focus is on identifying ports that could be linked to surveillance devices, unauthorized file-sharing, or unsecured services.

### List of Common Ports Scanned
   
- Ports 21 (FTP), 22 (SSH), 23 (Telnet): These are often used for file transfer or remote login but can be exploited if not secured properly.
- Port 53 (DNS): DNS services, often run by routers, can be manipulated in attacks like DNS spoofing.
- Ports 80 (HTTP) & 443 (HTTPS): Web servers running on devices could expose interfaces used to control devices remotely (such as admin panels for routers or IoT devices).
- Port 554 (RTSP): Used for real-time video streaming, this port is often associated with surveillance cameras.
- Port 1900 (UPnP): Devices using UPnP can expose internal services to the network. This protocol is widely used by IoT devices and can be vulnerable to attacks if not configured correctly.
- Port 8080 (HTTP alternative): Many web services use this port as an alternative to port 80.
- Ports 8000, 8889, and 49152: Commonly used by surveillance devices and alternative protocols for HTTP/HTTPS.
- Port 1935: Used for live video streaming, this is another indicator that a camera or live feed might be operating on your network.
 

### Why It’s Important
- Rogue Cameras: If a device exposes ports used for RTSP, HTTP, or video streaming, it could potentially be a camera broadcasting without your knowledge.
- Unsecured Servers: Devices exposing FTP, Telnet, or HTTP services without proper security could be exploited by attackers.
- Network Intrusion: If unfamiliar devices expose these services, it may indicate unauthorized access or devices acting as backdoors into your network.

### How Wi-Fi Master Enhances This Step
- Detailed Analysis: For each device, Wi-Fi Master checks for open ports and identifies the associated service. This gives a clear picture of what each device is doing on the network.
- Risk Evaluation: If a port associated with surveillance cameras or file-sharing services is found on an unexpected device, Wi-Fi Master raises an alert, helping you identify potential spy devices or rogue services.

#### Information Collected
For each device scanned, Wi-Fi Master provides: 
- IP Address: The IP of the device exposing the service.
- Open Ports: List of open ports and the services running on them.
- Service Names: The name of the service identified by the open port.
- This step plays a crucial role in ensuring that there are no devices in your network exposing risky services that might compromise your privacy or security.

By performing a thorough scan of common ports associated with surveillance and file-sharing services, this step helps you identify potential threats or spy devices in your network.