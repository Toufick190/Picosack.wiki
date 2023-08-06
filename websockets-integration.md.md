# Websockets Integration with Picosack

Picosack, the lightweight web server for ESP8266-based IoT devices, offers seamless integration of websockets, enabling real-time communication between your IoT devices and web clients. This powerful feature allows you to create interactive applications that can push and receive data in real time. In this guide, we'll explore how to integrate websockets using Picosack.

## 1. Include Picosack Library

Before you begin, make sure you have included the Picosack library in your Arduino sketch. If you haven't added it yet, you can follow the installation steps mentioned in the [installation guide](installation-guide.md).

## 2. Integrate Websockets

To integrate websockets using Picosack, follow these steps:

1. Open your Arduino sketch that uses Picosack.

2. Include the necessary headers at the beginning of your sketch:

   ```cpp
   #include <Picosack.h>
   ```

3. Define a websocket route within your `setup()` function. For example, let's create a websocket route that echoes back any received message:

   ```cpp
   Picosack.onWebSocket("/ws", [](AsyncWebSocket *server, AsyncWebSocketClient *client, AwsEventType type, void *arg, uint8_t *data, size_t len) {
       if (type == WS_EVT_CONNECT) {
           // Handle client connection
       } else if (type == WS_EVT_DATA) {
           AwsFrameInfo *info = (AwsFrameInfo *)arg;
           if (info->final && info->index == 0 && info->len == len) {
               // Echo the received message back to the client
               client->text(data, len);
           }
       }
   });
   ```

   This code defines a websocket route at "/ws" and handles client connections and incoming data. It echoes back any received message to the client.

4. Upload your sketch to the ESP8266 device.

## 3. Test Websockets

With the sketch uploaded, you can test the websocket integration using a websocket client or browser extension. Follow these steps:

1. Open a websocket client or use a browser extension that supports websocket connections.

2. Connect to the websocket route you defined, e.g.:

   ```
   ws://<your-device-ip>/ws
   ```

   Replace `<your-device-ip>` with the IP address of your ESP8266 device.

3. Send a message through the websocket client.

4. You should receive the same message back from the ESP8266 device, demonstrating the websocket communication.

## Conclusion

Integrating websockets with Picosack allows you to create dynamic and real-time web applications that enable seamless communication between IoT devices and web clients. By following this guide, you can harness the power of websockets to build interactive and responsive applications.

For more advanced usage and additional features, refer to the [Picosack documentation](https://github.com/Toufick190/Picosack/docs).

---
