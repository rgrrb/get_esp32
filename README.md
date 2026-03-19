# get_esp32


```
#include <WiFi.h>
#include <HTTPClient.h>
#include <WiFiClientSecure.h>

const char* ssid = "iPhone 13";
const char* password = "md123456";

const int PINO_VERDE = 13;
const int PINO_VERMELHO = 14;


const char* serverName = "https://jsonplaceholder.typicode.com/todos/1";

void setup() {

  pinMode(PINO_VERDE, OUTPUT);
  pinMode(PINO_VERDE, OUTPUT);

  Serial.begin(57600);
  Serial.print("Conectando ao WiFi");

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.println(".");
  }

  Serial.println("\nConectado com sucesso!");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  int tentativas = 0;

  while (WiFi.status() != WL_CONNECTED && tentativas < 20) {
    delay(500);
    Serial.print(".");
    tentativas++;
  }
}

void loop() {
  if(WiFi.status() == WL_CONNECTED){
    WiFiClientSecure* client = new WiFiClientSecure;

    if(client){

      client->setInsecure();

      HTTPClient https;

      Serial.print("[HTTPS] Iniciando nova requisição... \n");

      if(https.begin(*client, serverName)) {

        int httpCode = https.GET();

        if(httpCode > 0) {
          Serial.printf("[HTTPS] Código de resposta: %d\n", httpCode);

          if(httpCode == HTTP_CODE_OK) {
            digitalWrite(PINO_VERMELHO, LOW);
            digitalWrite(PINO_VERDE, HIGH);
            String payload = https.getString();
            Serial.println("Conteúdo recebido:");
            Serial.println(payload);
          }
        } else {
          Serial.printf("[HTTPS] Falha na requisição, erro %s\n", https.errorToString(httpCode).c_str());
          digitalWrite(PINO_VERMELHO, HIGH);
          digitalWrite(PINO_VERDE, LOW);
        }
              https.end();
      } else {
        Serial.printf("[HTTPS] Não foi possível conectar ao servidor!");
        digitalWrite(PINO_VERMELHO, HIGH);
      }
      delete client;
    }
  }
  digitalWrite(PINO_VERDE, LOW);
  delay(10000);
}

```
