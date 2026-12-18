# MQTT-broker-setup-and-ESP32-publish-subscribe-

Name: HARI KARTHIK S
Register Number: 212224080017

## Aim

To establish MQTT communication between ESP32 and an MQTT broker using publish and subscribe methods.

## Components Required

ESP32

Potentiometer

LED

Wokwi Simulator

Node-RED

HiveMQ MQTT Broker

PubSubClient library


## Procedure

1) Create an ESP32 project in Wokwi.

2) Connect the potentiometer and LED.

3) Install the PubSubClient library.

4) Configure Wi-Fi and MQTT broker details.

5) Publish analog readings.

6) Subscribe to LED control commands.

7) Use Node-RED to monitor data and send ON/OFF commands.

## Program


#include <WiFi.h>
#include <PubSubClient.h>

const char* ssid = "Wokwi-GUEST";
const char* password = "";

const char* mqtt_server = "broker.hivemq.com";

const char* sensorTopic = "lab/esp32/analog";
const char* commandTopic = "lab/esp32/led/cmd";

#define LED_PIN 2
#define SENSOR_PIN 34

WiFiClient espClient;
PubSubClient client(espClient);

void callback(char* topic, byte* payload,
              unsigned int length) {

  String message = "";

  for (int i = 0; i < length; i++) {
    message += (char)payload[i];
  }

  Serial.print("Command received: ");
  Serial.println(message);

  if (String(topic) == commandTopic) {

  if (message == "ON") {
      digitalWrite(LED_PIN, HIGH);
      Serial.println("LED ON");
    }

  else if (message == "OFF") {
      digitalWrite(LED_PIN, LOW);
      Serial.println("LED OFF");
    }
  }
}

void reconnect() {

  while (!client.connected()) {

  Serial.print("Connecting to MQTT...");

  String id = "ESP32-" +
      String((uint32_t)ESP.getEfuseMac(), HEX);

  if (client.connect(id.c_str())) {

  Serial.println("Connected!");

  client.subscribe(commandTopic);
    }

  else {
      Serial.print("Failed: ");
      Serial.println(client.state());
      delay(2000);
    }
  }
}

void setup() {

  Serial.begin(115200);

  pinMode(LED_PIN, OUTPUT);
  digitalWrite(LED_PIN, LOW);

  WiFi.begin(ssid, password, 6);

  Serial.print("Connecting WiFi");

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nWiFi Connected!");

  client.setServer(mqtt_server, 1883);
  client.setCallback(callback);

  reconnect();
}

void loop() {

  if (WiFi.status() != WL_CONNECTED) {
    return;
  }

  if (!client.connected()) {
    reconnect();
  }

  client.loop();

  static unsigned long lastTime = 0;

  if (millis() - lastTime >= 5000) {

  lastTime = millis();

  int value = analogRead(SENSOR_PIN);

  char data[16];
    snprintf(data, sizeof(data), "%d", value);

  client.publish(sensorTopic, data);

  Serial.print("Published sensor value: ");
    Serial.println(value);
  }
}


## Expected Output

MQTT Connected
Analog Value: 1800
Message Published

LED Command: ON
LED Command: OFF

## Output
<img width="1920" height="1080" alt="Screenshot (161)" src="https://github.com/user-attachments/assets/090243c8-9d30-48ab-8217-715e8ee68700" />
<img width="1920" height="1080" alt="Screenshot (162)" src="https://github.com/user-attachments/assets/c9d2c41c-70dc-44ce-972b-67e904f86e0c" />



## Result 

MQTT publish/subscribe communication between ESP32 and a broker/client 
is demonstrated. 

## Viva Questions 

• What is an MQTT broker? 
• What is a topic? 
• What is QoS? 
• Why is a local broker useful in a teaching lab? 
• What should never be hard-coded in a public project? 

## Troubleshooting 

• Connection refused: confirm broker service and IP/port. 
• Wi-Fi connects but MQTT does not: verify broker address and credentials. 
• Messages not visible: check exact topic name. 
• Frequent reconnects: improve Wi-Fi and broker network stability. 

## Extension Activity  

Add retained status or Last Will and Testament in a controlled lab 
demonstration.
