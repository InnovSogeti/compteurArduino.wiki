Notre module WIFI est rare et peu documenté : MOD WIFI ESP8266 de chez OLIMEX
On l'a branché comme ça 👍:
![](http://3.bp.blogspot.com/-e4c7hcs-ZiQ/VRCXbIJxp6I/AAAAAAAADok/MCyhFiqH2X0/s1600/Circuito-Arduino-Uno-Wifi-ESP8266.png) 

Le code pour envoyer pour envoyer des instructions 👍 
#include <SoftwareSerial.h>
// On crée une communication série software pour l'ESP8266
SoftwareSerial espSerial(3, 2); // RX, TX
void setup() {
  // On ouvre une communication serie hardware pour les messages destines au moniteur série
  Serial.begin(115200);
  // On ouvre la communication serie software pour l'ESP8266
  espSerial.begin(115200);
  
  delay(1000);
  Serial.println("Pret.");
  
}
void loop() { 
  // si l'ESP8266 a quelque chose a nous dire, on ecrit son message sur le moniteur série
  if (espSerial.available()) {
    Serial.write(espSerial.read());
  }
  // si quelque chose a été saisi dans le moniteur série, on l'envoie à l'ESP8266
  if (Serial.available()) {
    espSerial.write(Serial.read());
  }
}

ATTTENTION dans la console (le serial monitor) il faut selectionner le bon baud et les bonnes fin de lignes : LR/CR

Les instruction ensuite envoyées à notre ESP 👍 
* AT+RST
* ATE0
* AT+CWMODE=1
* AT+CWJAP="SSID","password"
* AT+CIPMUX=0
* AT+CIPCLOSE


Sources :
* http://forum.arduino.cc/index.php?topic=447452.0
* https://www.fais-le-toi-meme.fr/fr/electronique/materiel/esp8266-arduino-wifi-2-euros
