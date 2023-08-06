# Creating Custom Routes with Picosack

Picosack, the lightweight web server for ESP8266-based IoT devices, empowers you to create custom routes for handling specific URL paths and HTTP methods. This feature enables you to build dynamic and interactive web applications tailored to your project's requirements. In this guide, we'll explore how to create custom routes using Picosack.

## 1. Include Picosack Library

Before you begin, ensure you have included the Picosack library in your Arduino sketch. If you haven't added it yet, you can follow the installation steps mentioned in the [installation guide](installation-guide.md).

## 2. Define Custom Routes

To define custom routes using Picosack, follow these steps:

1. Open your Arduino sketch that uses Picosack.

2. Include the necessary headers at the beginning of your sketch:

   ```cpp
   #include <Picosack.h>
   ```

3. Define custom routes within your `setup()` function. For example, let's create a route that handles a POST request to "/api/submit" and processes form data:

   ```cpp
   Picosack.addRoute("/api/submit", HTTP_POST, [](AsyncWebServerRequest *request){
       String formData = request->getParam("data")->value();
       // Process the received form data and perform actions
       request->send(200, "text/plain", "Data received and processed");
   });
   ```

   This code defines a route that listens for a POST request at "/api/submit". It retrieves the form data parameter named "data," processes the data, and sends a response.

4. Upload your sketch to the ESP8266 device.

## 3. Test the Custom Route

With the sketch uploaded, you can test the custom route using tools like `curl` or Postman. Follow these steps:

1. Open a terminal or use a tool like Postman.

2. Make a POST request to the defined route, e.g.:

   ```bash
   curl -X POST -d "data=HelloPicosack" http://<your-device-ip>/api/submit
   ```

   Replace `<your-device-ip>` with the IP address of your ESP8266 device.

3. You should receive a response indicating that the data was received and processed.

## Conclusion

Creating custom routes with Picosack allows you to design web applications that handle specific URL paths and HTTP methods according to your project's needs. By following this guide, you can create tailored interactions and provide dynamic responses based on user input.

For more advanced usage and additional features, refer to the [Picosack documentation](https://github.com/Toufick190/Picosack/docs).

---
