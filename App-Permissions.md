# Permissions

Our app values your privacy and uses only the permissions required to provide accurate and secure results. Below, you'll find a list of the permissions used and clear explanations of why they are necessary.

---

### 📍 Location: `ACCESS_FINE_LOCATION`
- **Why We Need It:** Location permission helps the app detect nearby Wi-Fi networks accurately. This is needed to gather technical details about the Wi-Fi you’re connected to, ensuring network security checks are reliable.
- **What We Don’t Do:** This app **does not track** or use your physical location for any other purpose. It only uses location services to get Wi-Fi information due to Android security restrictions on Wi-Fi data.

---

### 🌐 Network State: `ACCESS_NETWORK_STATE` & `READ_PHONE_STATE`
- **Why We Need It:** This permission helps the app check if you’re connected to a network, which is necessary to evaluate network security and detect nearby devices.
- **What We Don’t Do:** This does not access your internet browsing data or personal information. It only checks the network connection status to ensure the app functions correctly.

---

### 📶 Wi-Fi State: `ACCESS_WIFI_STATE`
- **Why We Need It:** The app uses this to gather information about your current Wi-Fi connection, like signal strength and security type. This helps you assess the quality and security of the networks you connect to.
- **What We Don’t Do:** This permission does not access your personal data or internet traffic.

---

### 🔄 Internet: `INTERNET`
- **Why We Need It:** Some features of the app, like checking for updates or retrieving network data, require internet access to function correctly.
- **What We Don’t Do:** The app does not send any of your private information over the internet. Internet access is solely for the app’s functionality and to retrieve the most accurate data for you.

---

### 📡 Wi-Fi Control: `CHANGE_WIFI_STATE` 
- **Why We Need It:** This permission allows the app to control Wi-Fi settings, which is necessary for specific features that scan and analyze new networks for security assessments.
- **What We Don’t Do:** The app doesn’t alter or control Wi-Fi settings without your awareness. Changes are limited to scanning purposes.

---

### 📶 Multicast Reception: `CHANGE_WIFI_MULTICAST_STATE`
- **Why We Need It:** Multicast capability helps the app detect all devices on the network for security checks, even if they don’t communicate directly.
- **What We Don’t Do:** The app doesn’t use multicast to access or share personal data. It’s only used to improve network analysis accuracy.

---

### 🔒 VPN Service: `BIND_VPN_SERVICE`
- **Why We Need It:** This permission allows the app to create a local VPN service. This VPN is strictly local, meaning it doesn’t send any data to external servers and doesn’t read packet content. Its sole purpose is to enable advanced network monitoring for security analysis.

---

If you have further questions about any of these permissions, please feel free to reach out. Your security and privacy are our top priorities.
