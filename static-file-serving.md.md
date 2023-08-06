# Static File Serving with Picosack

Picosack, the lightweight web server for ESP8266-based IoT devices, allows you to serve static files such as HTML, CSS, JavaScript, images, and more. This capability is particularly useful for creating dynamic web applications that offer a rich user experience. In this guide, we'll explore how to serve static files using Picosack.

## 1. Organize Your Files

Before you start, make sure you have the static files you want to serve organized in a folder. Create a directory within your Picosack project directory (where your Arduino sketch is located), and place your static files inside it. For example, you might create a folder named `static` and place your HTML, CSS, and JavaScript files inside it.

## 2. Include Picosack Library

Make sure you have included the Picosack library in your Arduino sketch. If you haven't added it yet, you can do so by following the installation steps mentioned in the [installation guide](installation-guide.md).

## 3. Serve Static Files

To serve static files using Picosack, follow these steps:

1. Open your Arduino sketch that uses Picosack.

2. Include the necessary headers at the beginning of your sketch:

   ```cpp
   #include <Picosack.h>
   #include <FS.h> // Required for SPIFFS (file system) functions
   ```

3. Define a route to handle static file requests. Add this code within your `setup()` function:

   ```cpp
   Picosack.addRoute("/", HTTP_GET, [](AsyncWebServerRequest *request) {
       if (SPIFFS.exists("/static/index.html")) {
           request->send(SPIFFS, "/static/index.html", "text/html");
       } else {
           request->send(404);
       }
   });
   ```

   This code defines a route that handles requests to the root path ("/") with the HTTP GET method. If the file `index.html` exists in the `/static` folder, it is served as a response with the "text/html" content type. If the file doesn't exist, a 404 error is sent.

4. Upload your sketch to the ESP8266 device.

5. Place your static files (e.g., `index.html`, `style.css`, `script.js`) inside the `/static` folder within your project directory.

## 4. Access the Static Files

With the sketch uploaded and the static files in place, you can now access the static files through a web browser. Simply enter the IP address of your ESP8266 device in the browser's address bar, and the served static files should be displayed.

## Conclusion

Serving static files with Picosack allows you to create dynamic and interactive web applications directly on your ESP8266-based IoT devices. By following this guide, you can enhance user experiences and build versatile web interfaces for your IoT projects.

For more advanced usage and additional features, refer to the [Picosack documentation](https://github.com/Toufick190/Picosack/docs).

---
