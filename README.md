# WatchDog - Utilizando o método Get com a Esp32

## Missão

Como Técnico em Análise e Desenvolvimento, fui encarregado de programar um ESP32 para atuar como um "Cão de Guarda" (Watchdog de conectividade). Ele deve ficar na parede da fábrica verificando continuamente o status do servidor.

## Os Requisitos
 - Resiliência de Rede: Utilize a lógica do wifi para conectar ao Wi-Fi. Se a conexão cair, o ESP32 deve tentar se reconectar automaticamente.
 - Checagem de Saúde (Health Check): Utilize a base do material de http para fazer uma requisição GET segura (HTTPS) a cada 15 segundos para a URL de teste: https://jsonplaceholder.typicode.com/todos/1.Sinalização Física

# Atividade
 - LED VERDE. Acende APENAS se a requisição HTTP retornar o código 200 (Sucesso).
 - LED VERMELHO. Acende se o Wi-Fi estiver desconectado OU se o servidor retornar qualquer erro (código diferente de 200, falha de conexão, etc.).


https://github.com/user-attachments/assets/695afe16-129b-4902-9829-08d363e29a45


### Código

```
#include <WiFi.h>
#include <HTTPClient.h>
#include <WiFiClientSecure.h>

const char* ssid = "Digite a senha:";
const char* password = "password";

const int PINO_VERDE = 18;
const int PINO_VERMELHO = 19;

const char* serverName = "https://jsonplaceholder.typicode.com/todos/1";

void reconnectWiFi() {

  digitalWrite(PINO_VERDE, LOW);
  digitalWrite(PINO_VERMELHO, HIGH);

  int tentativas = 0;

  if (WiFi.status() != WL_CONNECTED)
    while (WiFi.status() != WL_CONNECTED) {
      delay(500);
      Serial.println("Falha ao acessar conexão wifi, tentando reconectar..");
      tentativas++;
    }
}

void setup() {

  pinMode(PINO_VERDE, OUTPUT);
  pinMode(PINO_VERMELHO, OUTPUT);

  Serial.begin(115200);
  Serial.print("Conectando ao WiFi");

  WiFi.begin(ssid, password);

  reconnectWiFi();

  Serial.println("\nConectado com sucesso!");
  Serial.println(ssid);

}

void loop() {
  if (WiFi.status() == WL_CONNECTED) {
    WiFiClientSecure* client = new WiFiClientSecure;

    if (client) {

      client->setInsecure();

      HTTPClient https;

      Serial.print("[HTTPS] Iniciando nova requisição... \n");

      if (https.begin(*client, serverName)) {

        int httpCode = https.GET();

        if (httpCode > 0) {
          Serial.printf("[HTTPS] Código de resposta: %d\n", httpCode);

          if (httpCode == HTTP_CODE_OK) {
            digitalWrite(PINO_VERDE, HIGH);
            digitalWrite(PINO_VERMELHO, LOW);
            String payload = https.getString();
            Serial.println("Conteúdo recebido:");
            Serial.println(payload);
          }
        } else {
          Serial.printf("[HTTPS] Falha na requisição, erro %s\n", https.errorToString(httpCode).c_str());

          reconnectWiFi();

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
  delay(15000);
}

```
