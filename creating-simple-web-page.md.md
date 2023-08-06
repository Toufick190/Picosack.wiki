# Creating a Simple Web Page with Picosack

Picosack, the lightweight web server for ESP8266-based IoT devices, allows you to easily create and host web pages directly on your device. This guide will walk you through the process of creating a simple web page using Picosack's capabilities.

## 1. Include Picosack Library

Before you begin, make sure you have included the Picosack library in your Arduino sketch. If you haven't added it yet, you can follow the installation steps mentioned in the [installation guide](installation-guide.md).

## 2. Create a Basic Web Page

To create a simple web page using Picosack, follow these steps:

1. Open the Arduino IDE on your computer.

2. Create a new sketch or open an existing one.

3. Include the necessary headers at the beginning of your sketch:

   ```cpp
   #include <Picosack.h>
   ```

4. Set up your WiFi credentials:

   ```cpp
   const char *ssid = "your-ssid";
   const char *password = "your-password";
   ```

5. Set up the Picosack web server and define a route to serve your web page:

   ```cpp
   PicosackServer server;

   void setup() {
       // Initialize serial communication and connect to WiFi
       Serial.begin(115200);
       WiFi.begin(ssid, password);
       while (WiFi.status() != WL_CONNECTED) {
           delay(1000);
           Serial.println("Connecting to WiFi...");
       }
       Serial.println("Connected to WiFi");

       // Serve a simple web page
       server.on("/", HTTP_GET, [](PicosackRequest &request, PicosackResponse &response) {
           response.send("<html><body><h1>Hello from Picosack!</h1></body></html>");
       });

       // Start the server
       server.begin();
   }

   void loop() {
       // Handle client requests
       server.handleClient();
   }
   ```

6. Upload the sketch to your ESP8266 device.

7. Access the web page by entering your ESP8266's IP address in a web browser.

## 3. Customize Your Web Page

You can customize your web page further by adding HTML, CSS, and JavaScript to create a more engaging user interface. For example:

```cpp
// Serve a customized web page with HTML, CSS, and JavaScript
server.on("/", HTTP_GET, [](PicosackRequest &request, PicosackResponse &response) {
    response.send(
        "<html>"
        "<head>"
        "<style>"
        "body { font-family: Arial, sans-serif; text-align: center; background-color: #f4f4f4; }"
        "h1 { color: #333; }"
        "</style>"
        "<script>"
        "function greet() { alert('Hello from Picosack!'); }"
        "</script>"
        "</head>"
        "<body>"
        "<h1>Welcome to My Picosack Web Page</h1>"
        "<button onclick='greet()'>Click Me</button>"
        "</body>"
        "</html>"
    );
});
```

## Conclusion

Creating a simple web page with Picosack is straightforward and provides a foundation for building more advanced web applications on your ESP8266-based IoT device. By following this guide, you've learned how to serve basic HTML content and can now customize and expand your web pages using HTML, CSS, and JavaScript.

For more advanced usage and additional features, refer to the [Picosack documentation](https://github.com/Toufick190/Picosack/docs).

