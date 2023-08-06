# Flashing Picosack Firmware to ESP8266

Flashing Picosack firmware to an ESP8266-based IoT device is a crucial step in setting up the web server. This process involves uploading the compiled code to the device's memory, enabling it to host web applications and respond to HTTP requests. In this guide, we'll walk you through the process of flashing Picosack firmware to your ESP8266 device.

## 1. Prepare Your Environment

Before you begin, ensure you have the following prerequisites in place:

- **Arduino IDE:** Download and install the latest version of the Arduino IDE from the official Arduino website: [https://www.arduino.cc/en/software](https://www.arduino.cc/en/software)

- **ESP8266 Board Package:** Install the ESP8266 board package in Arduino IDE using the following steps:

  - Open Arduino IDE.
  - Go to **File** > **Preferences**.
  - In the "Additional Boards Manager URLs" field, enter the following URL and click **OK**:
    ```
    http://arduino.esp8266.com/stable/package_esp8266com_index.json
    ```
  - Go to **Tools** > **Board** > **Boards Manager**.
  - Search for "esp8266" and install the board package by **ESP8266 Community**.

## 2. Download and Open Picosack Sketch

1. Download the Picosack repository from GitHub: [https://github.com/Toufick190/Picosack](https://github.com/Toufick190/Picosack)

2. Extract the downloaded ZIP file to a location of your choice.

3. Open the `Picosack.ino` sketch file located inside the extracted folder using the Arduino IDE.

## 3. Select ESP8266 Board

1. In the Arduino IDE, go to **Tools** > **Board** and select the appropriate ESP8266 board variant you are using (e.g., NodeMCU, Wemos D1 Mini).

2. Select the appropriate CPU frequency, flash size, and upload speed settings for your ESP8266 device. These settings can usually be found under the **Tools** > **Flash Size** and **Tools** > **Upload Speed** menus.

## 4. Configure WiFi Settings

1. Locate the following lines in the sketch:

   ```cpp
   const char *ssid = "your-ssid";
   const char *password = "your-password";
   ```

2. Replace `"your-ssid"` with your WiFi network's SSID (name) and `"your-password"` with the WiFi password.

## 5. Upload Firmware

1. Connect your ESP8266 device to your computer using a USB cable.

2. Click the "Upload" button in the Arduino IDE to compile and upload the Picosack firmware to your ESP8266 device.

3. Observe the upload progress in the Arduino IDE's status bar. Once the upload is complete, you should see a "Done uploading" message.

## 6. Access the Web Server

1. Once the firmware is successfully flashed, your ESP8266 device will act as a web server.

2. Find the IP address assigned to your ESP8266 device. You can typically see the IP address in the Arduino IDE's console during the upload process.

3. Open a web browser and enter the IP address in the address bar. You should see the default Picosack web page.

## Conclusion

Flashing Picosack firmware to your ESP8266-based IoT device is a straightforward process that enables you to host web applications and interact with them through HTTP requests. By following this guide, you have successfully set up your ESP8266 device as a web server using Picosack.

For more advanced usage and additional features, refer to the [Picosack documentation](https://github.com/Toufick190/Picosack/docs).

---
