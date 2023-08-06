# Basic Usage of Picosack

Once you have installed Picosack on your ESP8266-based IoT device, you can start using it to host web applications and serve content to web clients. This guide will walk you through the basic steps of using Picosack to create a simple web page and interact with it through a web browser.

## 1. Create a Simple Web Page

To get started, let's create a basic HTML web page that will be hosted by Picosack on your IoT device. Follow these steps:

1. Open the Arduino IDE on your computer.

2. Go to **File** > **Examples** > **Picosack** > **BasicWebServer** to open the "BasicWebServer" example.

3. Modify the HTML content inside the `index.html` variable to create your desired web page. For example:

   ```cpp
   const char index_html[] PROGMEM = R"rawliteral(
   <!DOCTYPE html>
   <html>
   <head>
       <title>My Picosack Web Page</title>
   </head>
   <body>
       <h1>Hello from Picosack!</h1>
   </body>
   </html>
   )rawliteral";
   ```

4. Save your changes.

## 2. Upload and Test

Now, let's upload the modified example code to your ESP8266 device and test the hosted web page:

1. Connect your ESP8266 device to your computer using a USB cable.

2. Click the "Upload" button in the Arduino IDE to compile and upload the code to your ESP8266 device.

3. Once the upload is complete, open a web browser on your computer.

4. Enter the IP address of your IoT device in the browser's address bar (you can find the IP address in the Arduino IDE's console when the code is uploaded).

5. You should see the simple web page you created displayed in your web browser.

## 3. Interact with the Web Page

Congratulations! You have successfully hosted a web page on your ESP8266 device using Picosack. You can interact with the web page by opening it in different web browsers, devices, or even from different locations, as long as they are connected to the same network as your IoT device.

Feel free to customize the web page further, add CSS styles, JavaScript interactions, and experiment with Picosack's features to create more advanced web applications.

## Conclusion

Picosack simplifies the process of hosting web applications on ESP8266-based IoT devices. By following this basic usage guide, you can quickly create and serve web content, opening up a world of possibilities for interacting with your IoT projects over the web.

For more advanced usage and additional features, refer to the [Picosack documentation](https://github.com/Toufick190/Picosack/docs).

---
