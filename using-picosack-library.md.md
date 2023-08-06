# Using the Picosack Library for Web Hosting

Picosack, the lightweight web server for ESP8266-based IoT devices, provides a user-friendly library that simplifies the process of creating web-enabled applications. By leveraging the Picosack library, you can quickly integrate web hosting capabilities into your projects and interact with your devices through web interfaces. In this guide, we'll explore how to use the Picosack library to build web-hosted applications.

## 1. Include Picosack Library

Before you start using the Picosack library, make sure you have installed it in your Arduino IDE. If you haven't added it yet, you can follow the installation steps mentioned in the [installation guide](installation-guide.md).

## 2. Basic Example: Serving Static Files

To demonstrate the usage of the Picosack library, let's create a basic example that serves a static HTML file:

1. Open the Arduino IDE.

2. Create a new sketch and include the Picosack library:

   ```cpp
   #include <Picosack.h>
   ```

3. Set up your WiFi credentials:

   ```cpp
   const char *ssid = "your-ssid";
   const char *password = "your-password";
   ```

4. Set up the Picosack web server and define a route to serve a static HTML file:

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

       // Serve a static HTML file at the root URL
       server.on("/", HTTP_GET, [](PicosackRequest &request, PicosackResponse &response) {
           response.sendStatic("/static/index.html");
       });

       // Start the server
       server.begin();
   }

   void loop() {
       // Handle client requests
       server.handleClient();
   }
   ```

5. Create a folder named `static` in your sketch directory and place an `index.html` file inside it.

6. Customize the `index.html` file to create your web page.

7. Upload the sketch to your ESP8266 device.

8. Access the web page by entering your ESP8266's IP address in a web browser.

## 3. Advanced Usage: Handling Form Submissions

In addition to serving static files, you can handle form submissions and process user input:

1. Extend the previous example by adding a route to handle form submissions:

   ```cpp
   // Handle form submissions
   server.on("/submit", HTTP_POST, [](PicosackRequest &request, PicosackResponse &response) {
       String data = request.getPostData();
       response.send("Received data: " + data);
   });
   ```

2. Create an HTML form in your `index.html` file:

   ```html
   <form action="/submit" method="post">
       <input type="text" name="data" placeholder="Enter data">
       <button type="submit">Submit</button>
   </form>
   ```

3. Upload the updated sketch to your ESP8266 device.

4. Access the web page and submit the form to see the processed data.

## Conclusion

The Picosack library simplifies the process of creating web-enabled applications for ESP8266-based IoT devices. By following this guide, you have learned how to serve static files, handle form submissions, and interact with your devices through web interfaces. Customize and expand upon these examples to build more complex and feature-rich web applications using Picosack.

For more advanced usage and additional features, refer to the [Picosack documentation](https://github.com/Toufick190/Picosack/docs).

---
