# FakeGPS

A Windows driver and command-line utility to spoof your system-wide Geolocation.

## 🛠 Prerequisites

1. **Enable Test Mode:** Open Command Prompt (Admin) and run:
`bcdedit /set testsigning on`
*Restart your PC. You will see a "Test Mode" watermark in the bottom-right corner.*
2. **Enable Geolocation Service:**
* Press `Win + R`, type `services.msc`, and press Enter.
* Find **Geolocation Service**, set **Startup type** to **Automatic**, and click **Start**.


3. **Privacy Settings:** In Windows Settings, ensure **Location Services** and **Let desktop apps access your location** are both **ON**.

## 🚀 Installation

1. **Download and Extract:** Download the latest release `.zip` and extract it to a folder (e.g., `C:\FakeGPS`).
2. **Install the Driver:**
* Open **Device Manager**.
* Click any item, then go to the top menu: **Action > Add legacy hardware**.
* Select **Install the hardware that I manually select from a list (Advanced)**.
* Click **Next** on "Show All Devices," then click **Have Disk...**.
* Browse to your extracted folder and select **`FakeGPS.inf`**.
* If Windows warns you about an unsigned driver, select **Install this driver software anyway**.



## 💻 Usage

You must run these commands in a **Command Prompt (Admin)**.

* **Set your location:** `FakeGPS -s 40.7580,-73.9855` (Example: New York)
* **Verify the location:** `FakeGPS -g`
* **Force Update:** If apps still show your old location, open **Device Manager**, right-click the **FakeGPS** device, select **Disable**, then **Enable** it again to clear the Windows cache.

## 🔧 Troubleshooting

* **Registry Access Error:** You must run the Command Prompt as an **Administrator**.
* **NaN Result:** This usually means the **Geolocation Service** is stopped or your Windows Privacy settings are blocking location access.
* **Driver won't load:** Ensure Secure Boot is disabled in your BIOS (required for Test Mode drivers).

---