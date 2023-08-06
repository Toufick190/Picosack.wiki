# Handling HTTP Requests with Picosack

Picosack, the lightweight web server for ESP8266-based IoT devices, not only enables you to serve static files but also allows you to handle different types of HTTP requests. This capability is essential for creating interactive web applications that can receive and process user input. In this guide, we'll explore how to handle HTTP requests using Picosack.

## 1. Include Picosack Library

Before you start, make sure you have included the Picosack library in your Arduino sketch. If you haven't added it yet, you can do so by following the installation steps mentioned in the [installation guide](installation-guide.md).

## 2. Handling HTTP Requests

To handle HTTP requests using Picosack, follow these steps:

1. Open your Arduino sketch that uses Picosack.

2. Include the necessary headers at the beginning of your sketch:

   ```cpp
   #include <Picosack.h>
   ```

3. Define routes to handle different HTTP requests. For example, let's create a route that handles a GET request to "/api/data" and responds with a JSON object:

   ```cpp
   Picosack.addRoute("/api/data", HTTP_GET, [](AsyncWebServerRequest *request){
       StaticJsonDocument<200> jsonDoc;
       jsonDoc["message"] = "Hello from Picosack!";
       String jsonString;
       serializeJson(jsonDoc, jsonString);
       request->send(200, "application/json", jsonString);
   });
   ```

   This code defines a route that responds to a GET request at "/api/data". It creates a JSON object containing a message and sends it as the response with the "application/json" content type.

4. Upload your sketch to the ESP8266 device.

## 3. Test the HTTP Request

With the sketch uploaded, you can now test the HTTP request using a web browser or tools like `curl` or Postman. Follow these steps:

1. Open a web browser or use a tool like `curl` or Postman.

2. Make a GET request to the defined route, e.g.:

   ```
   http://<your-device-ip>/api/data
   ```

   Replace `<your-device-ip>` with the IP address of your ESP8266 device.

3. You should receive a JSON response containing the message "Hello from Picosack!"

## Conclusion

Handling HTTP requests with Picosack allows you to create web applications that can interact with your ESP8266-based IoT devices. By following this guide, you can effectively process different types of requests and provide dynamic responses to users.

For more advanced usage and additional features, refer to the [Picosack documentation](https://github.com/Toufick190/Picosack/docs).

