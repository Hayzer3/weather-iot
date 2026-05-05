#include <WiFi.h>
#include <WiFiClientSecure.h>
#include <PubSubClient.h>
#include <DHT.h>

const char* ssid = "Wokwi-GUEST";
const char* password = "";

const char* mqtt_server = "f64db21019354f1b904f3473c8390e58.s1.eu.hivemq.cloud";
const int mqtt_port = 8883;

const char* mqtt_user = "lucashyzr";
const char* mqtt_password = "Nocarrot215!";

const char* topic = "fiap/estacao/dados";

// Sensor DHT
#define DHTPIN 15
#define DHTTYPE DHT22

DHT dht(DHTPIN, DHTTYPE);


WiFiClientSecure espClient;
PubSubClient client(espClient);

void setup() {
  Serial.begin(115200);
  dht.begin();

  // Conecta Wi-Fi
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nWiFi Conectado");
  espClient.setInsecure();

  // Configura MQTT
  client.setServer(mqtt_server, mqtt_port);
}

void reconnect() {
  while (!client.connected()) {
    Serial.print("Conectando ao MQTT... ");

    if (client.connect("ESP32_Lucas_Client", mqtt_user, mqtt_password)) {
      Serial.println(" Conectado!");
    } else {
      Serial.print(" Falha, código: ");
      Serial.print(client.state());
      Serial.println(" -> tentando novamente em 5s");
      delay(5000);
    }
  }
}

void loop() {
  if (!client.connected()) reconnect();
  client.loop();

  float h = dht.readHumidity();
  float t = dht.readTemperature();

  if (isnan(h) || isnan(t)) {
    Serial.println("Erro ao ler DHT");
    return;
  }

  // Monta JSON
  String payload = "{\"temperatura\":" + String(t) + ",\"umidade\":" + String(h) + "}";

  Serial.print("Enviando: ");
  Serial.println(payload);

  client.publish(topic, payload.c_str());

  delay(5000);
}