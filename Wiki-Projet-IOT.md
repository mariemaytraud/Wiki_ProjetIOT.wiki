# Surveillance biomédicale connectée avec ESP32, I2C, MQTT et Node-RED

## 1. Introduction

Ce projet est réalisé en groupe de 3 étudiants dans le cadre du module de Systèmes Embarqués Biomédicaux. L'objectif est de concevoir un prototype de surveillance de santé connecté autour de la thématique des douleurs thoraciques

Le système mesure en continu la fréquence cardiaque (BPM), la saturation en oxygène dans le sang ($\text{SpO}_2$) ainsi que la température et l'humidité ambiante. Les données sont transmises en Wi-Fi via le protocole **MQTT** vers un **Raspberry Pi 4** hébergeant un tableau de bord **Node-RED**. Lorsque la fréquence cardiaque dépasse le seuil critique fixé à **100 BPM**, une alarme visuelle s'affiche sur le dashboard et allume automatiquement une LED rouge sur une carte dédiée ; dès que le rythme redescend sous le seuil (ou que le doigt est retiré), la LED s'éteint d'elle-même. En parallèle, un bouton poussoir permet de simuler une demande d'aide envoyé par un patient sous forme de notification de demande d'aide sur le dashboard, tandis qu'une liaison filaire **I2C** surveille l'état matériel du nœud capteur.


*<img width="1024" height="768" alt="WhatsApp Image 2026-11-26 at 14 50 29" src="https://github.com/user-attachments/assets/44c3610c-cd93-4d08-b109-115a75b4c649" />*

---

## 2. Aperçu du projet

L'architecture repose sur quatre éléments qui communiquent selon deux canaux distincts (Wi-Fi/MQTT via le Raspberry Pi pour les mesures et commandes, et câble I2C direct pour le diagnostic matériel):

* **Raspberry Pi 4 (Serveur central)** : héberge le broker MQTT **Mosquitto** (qui joue le rôle de facteur entre les cartes) et **Node-RED** (qui affiche le dashboard, compare le rythme cardiaque au seuil de 100 BPM et pilote les alertes).
* **ESP32 n°1 — Slave I2C & Nœud Capteurs** : lit le capteur cardiaque/oxymètre MAX30102 et le capteur de température/humidité DHT11, publie les mesures en MQTT vers le Raspberry Pi, et tient à jour un code d'erreur système.
* **ESP32 n°2 — Master I2C (Nœud de diagnostic)** : relié uniquement par câble I2C à l'ESP32 Slave, il l'interroge toutes les** 2 secondes** comme une « valise de diagnostic » et affiche son état sur le Serial Monitor.
* **ESP32 n°3 — Module d'alerte et d'appel patient** : connecté en Wi-Fi/MQTT au Raspberry Pi, il pilote automatiquement une **LED rouge d'alerte** sur ordre de Node-RED (dépassement du seuil cardiaque) et transmet l'appui d'un **bouton poussoir** permettant au patient d'envoyer une demande d'aide.

*Diagramme d'architecture globale du projet*

```mermaid
graph TD
    PC[PC - Navigateur / SSH] <-->|HTTP / SSH| RPI[Raspberry Pi 4<br/>Mosquitto + Node-RED]
    RPI <-->|Wi-Fi / MQTT| SLAVE[ESP32 n°1 : Slave I2C 0x55<br/>MAX30102 + DHT11]
    RPI <-->|Wi-Fi / MQTT| ESP3[ESP32 n°3 : Module d'alerte<br/>LED rouge + Bouton]
    SLAVE <-->|Câble I2C SDA/SCL| MASTER[ESP32 n°2 : Master I2C<br/>Diagnostic Serial Monitor]
```

### Topics MQTT

| Topic | Sens | Valeurs | Rôle |
| :--- | :--- | :--- | :--- |
| `esp32/MAX30102/heartRate` | ESP32 Slave → Node-RED | Entier (ex. `78`, ou `-1` sans doigt) | Fréquence cardiaque en BPM, publiée toutes les 4 s |
| `esp32/MAX30102/spo2` | ESP32 Slave → Node-RED | Entier en % (ex. `98`, ou `-1`) | Saturation en oxygène dans le sang |
| `esp32/DHT11/temperature` | ESP32 Slave → Node-RED | Décimal en °C (ex. `22.00`) | Température ambiante |
| `esp32/DHT11/humidity` | ESP32 Slave → Node-RED | Décimal en % (ex. `46.20`) | Humidité ambiante|
| `esp32/error` | ESP32 Slave → Node-RED | Entier (`0` à `11`) | Code d'état/diagnostic du nœud capteur|
| `esp32/output` | Node-RED → ESP32 n°3 | `"1"` / `"0"` | Allume (`1`) ou éteint (`0`) la LED d'alarme|
| `esp32/button` | ESP32 n°3 → Node-RED | `"1"` / `"0"` | Appel patient (`1` = demande d'aide déclenchée, `0` = bouton relâché) |


### Déroulement d'un scénario complet

1. L'utilisateur pose son doigt sur le capteur de ryhtme cardiaque et oxymètre de pouls MAX30102. L'ESP32 Slave mesure le BPM et la $\text{SpO}_2$ et les publie toutes les 4 secondes en MQTT vers le Raspberry Pi.
2. Node-RED reçoit les mesures, met à jour les jauges et graphiques du dashboard, et compare le BPM au seuil de **100 BPM**.
3. **Alerte cardiaque automatique :** si le rythme dépasse **100 BPM**, Node-RED affiche une alerte sur le dashboard et publie `"1"` sur `esp32/output`, ce qui allume la LED rouge de l'ESP32 n°3. Dès que le BPM repasse sous 100 BPM ou que le doigt est retiré (valeur `-1` détectée par le Slave), Node-RED publie `"0"` et **la LED s'éteint automatiquement**.
4. **Demande d'aide manuelle (Bouton) :** indépendamment de la LED, lorsque le patient appuie sur le bouton poussoir de l'ESP32 n°3, la carte publie `"1"` sur `esp32/button`. Node-RED détecte l'appui et affiche immédiatement une notification pop-up **« Le patient a appuyé sur le bouton ! »** pendant 5 secondes sur l'interface *Surveillance Patient*.
5. En parallèle, l'ESP32 Master interroge le Slave toutes les 2 secondes via le bus I2C pour afficher l'état du matériel dans le Serial Monitor.
---

## 3. Prérequis

### Logiciels

| Outil | Rôle | Lien |
| :--- | :--- | :--- |
| **Arduino IDE ** | Programmation et téléversement sur les ESP32 Firebeetle | https://www.arduino.cc/en/software |
| **Board ESP32 (Espressif)** | Support des cartes DFRobot Firebeetle ESP32 | https://docs.espressif.com/projects/arduino-esp32/ |
| **Mosquitto (sur RPi 4)** | Broker MQTT local (`port 1883`) | https://mosquitto.org/|
| **Node-RED** | Traitement des flux MQTT et logique d'alarme (`port 1880`) | https://nodered.org/docs/getting-started/raspberrypi |
| **Node-RED Dashboard 2.0** | Interface graphique (`@flowfuse/node-red-dashboard`) | https://dashboard.flowfuse.com/ |
| **Client SSH (PowerShell / KiTTY)** | Administration à distance du Raspberry Pi 4 | https://www.chiark.greenend.org.uk/~sgtatham/putty/ |

### Configuration réseau et adresses MAC relevées

* **Réseau Wi-Fi utilisé :** SSID dédié aux TP IoT (2,4 GHz).
* **Broker MQTT :** hébergé sur le Raspberry Pi 4 (`IP : 172.18.32.43`, port `1883`, accès anonyme activé dans `/etc/mosquitto/mosquitto.conf`).
* **Tableau d'identification matériel :**

| Équipement | Rôle | Adresse MAC | Adresse IP |
| :--- | :--- | :--- | :--- |
| **Raspberry Pi 4** | Broker MQTT + Node-RED |  | `172.18.32.43` |
| **ESP32 Firebeetle #1** | Slave I2C (`0x55`) + Capteurs | `EC:62:60:11:91:B8` | Dynamique (DHCP) |
| **ESP32 Firebeetle #2** | Master I2C (Diagnostic) | `08:F9:E0:01:0D:00` | Non connecté au Wi-Fi |
| **ESP32 Firebeetle #3** | Module d'alerte et d'appel patient | `C4:DE:E2:B1:3E:C8` | Dynamique (DHCP)|

---

## 4. Composants nécessaires

### Cartes et modules

| Qté | Composant | Référence | Rôle dans le projet |
| :---: | :--- | :--- | :--- |
| 3 | Microcontrôleur ESP32 | DFRobot Firebeetle ESP32 | Slave capteurs, Master diagnostic et nœud LED et bouton |
| 1 | Nano-ordinateur | Raspberry Pi 4 | Serveur MQTT (Mosquitto) et logique Node-RED |
| 1 | Capteur rythme cardiaque & oxymètre | DFRobot Heart Rate & Oximeter (`MAX30102`) | Mesure du BPM, de la $\text{SpO}_2$ |
| 1 | Capteur température & humidité | Module DHT11 (3 broches) | Mesure de la température et de l'humidité ambiante |

### Autres composants

| Qté | Composant | Rôle |
| :---: | :--- | :--- |
| 1 | LED rouge 5 mm | Voyant d'alarme en cas de dépassement du seuil à 100 BPM |
| 1 | Résistance | Limitation du courant de la LED |
| 1 | Bouton poussoir 4 pattes | Déclenchement d'une notification de demande d'aide (appel patient) |
| 3 | Breadboards + fils Dupont mâle-mâle | Câblage des trois circuits et du bus I2C commun |

---

## 5. Présentation des modules

### 5.1 Capteur de rythme cardiaque et $\text{SpO}_2$ (MAX30102)
Ce capteur optique mesure l'absorption de lumière infrarouge et rouge au bout du doigt pour calculer la fréquence cardiaque (BPM) et la saturation en oxygène ($\text{SpO}_2$). Il communique en **I2C** à l'adresse fixe **`0x57`**. Comme il conserve sa dernière mesure lorsqu'on retire le doigt, notre code détecte la répétition de 3 valeurs identiques pour réinitialiser le capteur et renvoyer `-1`.

### 5.2 Capteur de température et d'humidité (DHT11)
Capteur numérique branché sur la broche **`GPIO 5`** de l'ESP32 Slave. Il fournit la température ambiante (en °C) et l'humidité relative (en %) toutes les 4 secondes. En cas de débranchement, sa lecture renvoie `NaN`, ce qui déclenche automatiquement le code d'erreur `3`.

### 5.3 Communication I2C inter-ESP32 (Master / Slave)
Les ESP32 n°1 et n°2 dialoguent via un bus I2C à 2 fils (`SDA` sur `GPIO 21`, `SCL` sur `GPIO 22`) avec masse commune (`GND`). L'ESP32 n°1 est configuré en **Slave** à l'adresse **`0x55`** et l'ESP32 n°2 en **Master**.
* **Choix d'architecture :** Afin d'éviter qu'un même contrôleur I2C ait à gérer simultanément le rôle de Slave (face au Master) et le rôle de Master (face au capteur MAX30102), nous utilisons les **deux contrôleurs I2C matériels de l'ESP32** : `Wire` (`GPIO 21/22`) pour le dialogue inter-ESP32, et `TwoWire` (`GPIO 25/26`) pour interroger le capteur de rythme cardiaque MAX30102.

---

## 6. Schémas électriques

<img width="1180" height="733" alt="WhatsApp Image 2026-11-26 at 18 54 16" src="https://github.com/user-attachments/assets/e18f95b0-067c-4db6-a944-0ab1c60208e9" />


### 6.1 ESP32 n°1 — Slave I2C & Capteurs (`EC:62:60:11:91:B8`)

| Carte | Broche ESP32 | Composant | Broche du composant | Rôle |
| :--- | :--- | :--- | :--- | :--- |
| ESP32 Slave | `3V3` | MAX30102 + DHT11 | `VCC` / `+` | Alimentation 3,3 V |
| ESP32 Slave | `GND` | MAX30102 + DHT11 + Master | `GND` / `-` | Masse commune |
| ESP32 Slave | `GPIO 5` | Capteur DHT11 | `DATA` (`OUT`) | Signal numérique température/humidité |
| ESP32 Slave | `GPIO 25` | Capteur MAX30102 | `SDA` | Bus I2C secondaire (`I2C_2`) |
| ESP32 Slave | `GPIO 26` | Capteur MAX30102 | `SCL` | Bus I2C secondaire (`I2C_2`) |
| ESP32 Slave | `GPIO 21` | ESP32 Master | `GPIO 21` (`SDA`) | Bus I2C principal (Slave `0x55`) |
| ESP32 Slave | `GPIO 22` | ESP32 Master | `GPIO 22` (`SCL`) | Bus I2C principal (Horloge) |


<img width="1024" height="768" alt="WhatsApp Image 2026-11-26 at 14 50 27" src="https://github.com/user-attachments/assets/496e1d56-ffc5-4589-9087-3c33c7907f06" />



### 6.2 ESP32 n°2 — Master I2C (Diagnostic)

| Carte | Broche ESP32 | Composant | Broche du composant | Rôle |
| :--- | :--- | :--- | :--- | :--- |
| ESP32 Master | `GPIO 21` | ESP32 Slave | `GPIO 21` (`SDA`) | Ligne de données I2C |
| ESP32 Master | `GPIO 22` | ESP32 Slave | `GPIO 22` (`SCL`) | Ligne d'horloge I2C|
| ESP32 Master | `GND` | ESP32 Slave | `GND` | Masse commune |

<img width="1024" height="768" alt="WhatsApp Image 2026-11-26 at 14 50 26" src="https://github.com/user-attachments/assets/a2385900-6b77-4b9f-8088-6b124df0e782" />


### 6.3 ESP32 n°3 — Module d'alerte et d'appel patient ( led et bouton )

| Carte | Broche ESP32 | Composant | Broche du composant | Rôle |
| :--- | :--- | :--- | :--- | :--- |
| ESP32 n°3 | `GPIO 25` | Résistance → LED | Anode (`+`) | Commande de la LED d'alarme |
| ESP32 n°3 | `GND` | LED | (`-`) | Retour à la masse de la LED |
| ESP32 n°3 | `GPIO 26` | Bouton poussoir | Borne 1 | Lecture avec `INPUT_PULLUP` interne |
| ESP32 n°3 | `GND` | Bouton poussoir | Borne 2 | Mise à la masse lors de l'appui |

<img width="1024" height="768" alt="WhatsApp Image 2026-11-26 at 14 50 24" src="https://github.com/user-attachments/assets/0cc586c8-1ac4-46e5-8687-611aa9031109" />

---

## 7. Préparer l'IDE Arduino

### 7.1 Installer la carte DFRobot Firebeetle ESP32
1. Dans Arduino IDE, ouvrir **Fichier → Préférences** et ajouter l'URL des cartes ESP32.
2. Ouvrir **Outils → Type de carte → Gestionnaire de cartes**, installer **esp32 by Espressif Systems**.
3. Sélectionner **FireBeetle-ESP32** (ou **ESP32 Dev Module**) et le port COM correspondant à chaque carte.

### 7.2 Installer les bibliothèques

| Bibliothèque | Rôle | Usage |
| :--- | :--- | :--- |
| `PubSubClient` | Client MQTT léger | Connexion au broker Mosquitto, `publish()` et `subscribe()`|
| `DHT sensor library` | Lecture du DHT11 | Acquisition température et humidité |
| `DFRobot_BloodOxygen_S` | Pilotage du MAX30102 | Calcul embarqué du BPM et de la $\text{SpO}_2$ via I2C |
| `WiFi` & `Wire` | Natives ESP32 | Gestion du Wi-Fi et des deux bus I2C (`Wire` et `TwoWire(1)`) |

### 7.3 Téléverser les programmes
1. Renseigner les identifiants Wi-Fi (`ssid`, `password`) et l'IP du Raspberry Pi (`172.18.32.43`) dans le code du **Slave** et de l'**ESP32 n°3** (masqués par `"xxxx"` sur le dépôt GitHub).
2. Téléverser respectivement les trois croquis sur les trois cartes et ouvrir le **Serial Monitor à 115200 bauds**.

---

## 8. Explications du code

### 8.1 Double bus I2C et codes d'erreur personnalisés (ESP32 Slave)
L'ESP32 Slave (`esp32_slave_max30102.ino`) initialise deux contrôleurs I2C matériels distincts : `I2C_2` pour communiquer avec le capteur cardiaque MAX30102 (`0x57`), et `Wire` configuré en mode Slave (`0x55`) pour répondre aux requêtes de diagnostic de l'ESP32 Master :

```cpp
// Bus I2C secondaire pour le capteur MAX30102 (SDA=25, SCL=26)
I2C_2.begin(25, 26, 100000);
if (MAX30102.begin()) {
  MAX30102.sensorStartCollect();
  max30102OK = true;
}

// Bus I2C principal en mode Slave (adresse 0x55, SDA=21, SCL=22)
Wire.begin((uint8_t)I2C_DEV_ADDR, 21, 22, 100000);
Wire.onRequest([]() {
  Wire.write(errorCode); // Envoie l'octet d'état au Master
});
```

Lorsqu'une anomalie survient, la variable `errorCode` est mise à jour en temps réel selon la table suivante :

| Code | Constante | Signification technique | Détection dans le projet |
| :---: | :--- | :--- | :--- |
| `0` | `ERR_NONE` | Aucune erreur | Fonctionnement nominal |
| `1` | `ERR_WIFI_LOST` | Perte de connexion Wi-Fi | `WiFi.status() != WL_CONNECTED` |
| `2` | `ERR_SENSOR_DISCONNECT` | Capteur cardiaque déconnecté | Le MAX30102 ne répond plus sur `I2C_2` (`0x57`) |
| `3` | `ERR_SENSOR_READ` | Erreur de lecture capteur | Le DHT11 renvoie `NaN` |
| `4`–`10` | `ERR_TEMP_LIMIT` ... `ERR_UNKNOWN` | Alertes système réservées | Table d'erreurs étendue du firmware |
| `11` | `ERR_MQTT_LOST` | Broker MQTT injoignable | `!client.connected()` alors que le Wi-Fi est actif |

### 8.2 Lecture non bloquante, détection du retrait du doigt et suivi des erreurs (ESP32 Slave)
Pour ne pas bloquer la boucle MQTT ni les interruptions I2C, les capteurs sont lus et publiés toutes les `4000 ms` via `millis()` :
- **Détection de l'absence de doigt :** comme le MAX30102 conserve sa dernière mesure en mémoire lorsqu'on retire le doigt, le programme détecte la répétition de mesures identiques ou invalides, bascule les valeurs à `-1` et affiche un suivi compact dans le Serial Monitor (`SpO2 : -1 % | FC : -1 BPM | lectures invalides : X`). Cela permet à Node-RED d'éteindre automatiquement la LED et de remettre les jauges à `0`.
- **Traçabilité du code d'erreur :** à chaque cycle d'envoi MQTT (toutes les 4 secondes), le Slave affiche `Code erreur envoye : X` dans le Serial Monitor en parallèle de sa publication sur `esp32/error` et de sa lecture par le Master en I2C.

### 8.3 Diagnostic par I2C (ESP32 Master)
Toutes les 2 secondes, l'ESP32 Master interroge le Slave (`0x55`) sur 1 octet et traduit le code reçu en message explicite dans le Serial Monitor (incluant le code `11` pour la perte du broker MQTT) :

```cpp
uint8_t bytesReceived = Wire.requestFrom((uint8_t)I2C_DEV_ADDR, (uint8_t)1);
if (bytesReceived == 1 && Wire.available()) {
  uint8_t receivedCode = Wire.read();
  Serial.print("Code erreur : ");
  Serial.println(receivedCode);
  Serial.print("Description : ");
  Serial.println(getErrorMessage(receivedCode));
} else {
  Serial.println("Erreur: aucune reponse du Slave");
}
```

### 8.4 Pilotage automatique de la LED et bouton d'appel patient (ESP32 n°3)
L'ESP32 n°3 gère deux périphériques indépendants :
- **La LED rouge (`GPIO 25`) :** s'allume à réception de `"1"` sur `esp32/output` et s'éteint automatiquement à réception de `"0"` (`Message MQTT : 0` affiché dans le Serial Monitor à chaque cycle normal).
- **Le bouton poussoir (`GPIO 26`) :** configuré en `INPUT_PULLUP` avec un anti-rebond logiciel (`debounceDelay = 50 ms`) afin de publier `"1"` (appui) ou `"0"` (relâchement) sur `esp32/button` uniquement lors d'un réel changement d'état :

```cpp
if ((millis() - lastDebounceTime) > debounceDelay) {
  if (reading != buttonState) {
    buttonState = reading;
    if (buttonState == LOW) {
      client.publish(topicButton, "1"); // Appui patient
    } else {
      client.publish(topicButton, "0"); // Relâchement
    }
  }
}
```

---

## 9. Le flow Node-RED

### 9.1 Importer le flow
1. Ouvrir l'éditeur Node-RED à l'adresse `http://172.18.32.43:1880`.
2. Ouvrir le menu en haut à droite → **Import**, coller le fichier `flows_projet_sante.json` du dépôt, puis cliquer sur **Déployer**.
3. Accéder à l'interface graphique sur `http://172.18.32.43:1880/sante` (Dashboard 2.0 — page **Surveillance Patient**).

<img width="1249" height="732" alt="Capture d&#39;écran 2026-11-26 163158" src="https://github.com/user-attachments/assets/ebfb1ab2-3971-4b1e-a73a-4f350591526a" />


### 9.2 Vue d'ensemble des nœuds

| Type de nœud | Topic | Rôle |
| :--- | :--- | :--- |
| `mqtt in` | `esp32/MAX30102/heartRate` | Reçoit le BPM et alimente le contrôle de seuil |
| `mqtt in` | `esp32/MAX30102/spo2` | Reçoit la saturation en oxygène et filtre les valeurs invalides |
| `mqtt in` | `esp32/DHT11/temperature` & `humidity` | Alimente les jauges de température et d'humidité |
| `mqtt in` | `esp32/error` | Transmet le code d'état du Slave (`0` à `11`) au traducteur |
| `mqtt in` | `esp32/button` | Reçoit l'état du bouton poussoir de l'ESP32 n°3 |
| `function` | *(Logique interne)* | Compare `BPM > 100` (watchdog 12 s), détecte l'appui bouton et traduit les codes erreur |
| `mqtt out` | `esp32/output` | Envoie `"1"` (allumer) ou `"0"` (éteindre) à la LED de l'ESP32 n°3 |
| `ui-notification` | *(Dashboard 2.0)* | Affiche une pop-up d'alerte pendant 5 s sur *Surveillance Patient* lors d'un appui bouton |

### 9.3 Logique d'alarme cardiaque, appel patient et diagnostic

Trois traitements distincts sont implémentés dans les nœuds `function` de Node-RED :

1. **Contrôle automatique de la LED (`Controle du seuil 100 BPM`) :**
   - **Mesure invalide (`BPM < 30` ou `BPM > 220`, ou silence > 12 s) :** jauge remise à `0`, LED éteinte automatiquement (`"0"`), statut *« En attente de mesure »*.
   - **Rythme normal (`BPM <= 100`) :** LED éteinte automatiquement (`"0"`), statut *« Pas de dépassement du seuil configuré »*.
   - **Dépassement (`BPM > 100`) :** affichage de l'alerte cardiaque sur le dashboard et envoi de `"1"` sur `esp32/output` (LED allumée tant que le seuil est dépassé, puis éteinte automatiquement dès le retour à la normale).

2. **Notification d'appel patient (`Etat du bouton` — 2 sorties) :**
   - **Sortie 1 (vers le texte `Etat bouton`) :** affiche en continu `BOUTON APPUYE` ou `BOUTON RELACHE`.
   - **Sortie 2 (vers `ui-notification`) :** détecte uniquement le front montant (`appuye && !precedent`) pour déclencher la pop-up **« Le patient a appuye sur le bouton ! »** pendant 5 secondes sur l'UI *Surveillance Patient*, indépendamment de la LED.

3. **Diagnostic système (`Traduction des codes erreur`) :**
   - Convertit l'entier reçu sur `esp32/error` en libellé clair sur le dashboard (codes `0` à `11`, incluant `11 - Broker MQTT injoignable`). *Remarque : en cas d'arrêt du broker MQTT (code `11`), seul le Master I2C peut afficher ce défaut en temps réel par câble ; Node-RED met à jour l'affichage dès le rétablissement de la connexion.*

### 9.4 Le dashboard

Dashboard Node-Red pas de doigt sur le capteur 

<img width="1725" height="842" alt="Capture d&#39;écran 2026-11-26 155511" src="https://github.com/user-attachments/assets/74afb227-719b-490c-a8fb-a4a0e71364e1" />

Dashboard rythme cardiaque supérieur à 100 BPM

 
<img width="1919" height="909" alt="Capture d&#39;écran 2026-11-26 131559" src="https://github.com/user-attachments/assets/adfe51ae-76bb-4e29-aca0-d4fcea30c268" />

---

## 10. Résultats des tests & Dépannage

### 10.1 Validation fonctionnelle
- **Test unitaire MAX30102 & DHT11 (Serial Monitor du Slave) :**
  - Sans doigt posé sur le capteur : affichage de `SpO2 : -1 % | FC : -1 BPM | lectures invalides : X` et `Code erreur envoye : 0` toutes les 4 secondes.
  - Avec doigt posé : stabilisation du BPM et de la $\text{SpO}_2$ après ~8 à 10 secondes, accompagnés des mesures de température et d'humidité du DHT11.


<img width="1180" height="419" alt="Capture d&#39;écran 2026-11-26 155332" src="https://github.com/user-attachments/assets/3c700def-a60f-4545-93d0-8c8aec306ca7" />


- **Test de diagnostic I2C (Master ↔ Slave) :**
  - Fonctionnement nominal : le Master affiche `Code erreur : 0 - Aucune erreur`.
  - Débranchement du capteur MAX30102 : le Master détecte immédiatement `Code erreur : 2 - Capteur non connecte`.
  - Débranchement du DHT11 : le Master affiche `Code erreur : 3 - Erreur de lecture du capteur`.
  - Coupure Wi-Fi / arrêt de Mosquitto : le Master affiche `Code erreur : 1 - Perte du Wifi` ou `Code erreur : 11 - Broker MQTT injoignable` via le câble I2C alors que Node-RED n'est plus joignable.

<img width="875" height="405" alt="Capture d&#39;écran 2026-11-26 161906" src="https://github.com/user-attachments/assets/a43fb045-b58b-45ac-9c6b-4cec3e73e117" />
<img width="1005" height="279" alt="Capture d&#39;écran 2026-11-26 161951" src="https://github.com/user-attachments/assets/15b13573-2eee-477c-99c4-3a95309dc4d7" />

- **Test bout-en-bout MQTT & Dashboard Node-RED :**
  - Dépassement du seuil de 100 BPM → allumage automatique de la LED rouge sur l'ESP32 n°3, puis extinction automatique dès le retour sous 100 BPM ou le retrait du doigt (`Message MQTT : 0` reçu par l'ESP32 n°3).
  - Appui sur le bouton poussoir → passage de l'état à `BOUTON APPUYE` et apparition immédiate de la notification pop-up **« Le patient a appuye sur le bouton ! »** pendant 5 secondes.

<img width="849" height="652" alt="Capture d&#39;écran 2026-11-26 155426" src="https://github.com/user-attachments/assets/5311552c-d854-413c-8faf-29b994d85f48" />


### 10.2 Problèmes rencontrés et solutions (Dépannage)

| Symptôme | Cause identifiée | Solution appliquée |
| :--- | :--- | :--- |
| Conflit matériel I2C pressenti entre le capteur MAX30102 et la liaison Master/Slave | Un même bus I2C ne peut pas gérer facilement les rôles Master et Slave simultanément | Utilisation du **2e bus I2C matériel (`TwoWire(1)`)** sur GPIO 25/26 pour le MAX30102 |
| Le dashboard restait bloqué sur `ALERTE` et sur la dernière valeur après retrait du doigt | Le MAX30102 conserve sa dernière mesure en mémoire et le nœud Node-RED renvoyait `null` | Détection des mesures figées/invalides côté Slave (envoi de `-1`) + remise à zéro automatique sur Node-RED |
| Messages MQTT publiés en double sur le broker | `mqttInterval` (2 s) était deux fois plus rapide que `sensorInterval` (4 s) | Synchronisation de `publishSensors()` directement à la fin de `readSensors()` toutes les 4 s |
| Deux LED réagissaient à `esp32/output` | Une LED de test était restée configurée sur la broche 4 du Slave | Suppression de `ledPin` dans le code du Slave pour laisser l'exclusivité à l'ESP32 n°3 |
| Rebonds multiples lors d'un seul appui sur le bouton | Rebonds mécaniques du bouton poussoir | Ajout d'un anti-rebond logiciel (`debounceDelay = 50 ms`) sur l'ESP32 n°3 |
| Couplage non souhaité entre le bouton et la LED | L'ancienne logique acquittait la LED au lieu d'envoyer un appel patient indépendant | Séparation des flux dans Node-RED : extinction automatique de la LED + pop-up `ui-notification` dédiée au bouton |

---

## 11. État d'avancement, limites et pistes d'amélioration

### Avancement du projet
- **TP1 – TP2 :** Prise en main des ESP32 Firebeetle, installation de Linux/Mosquitto/Node-RED sur Raspberry Pi 4 et tests unitaires MQTT validés.
- **TP3 :** Architecture complète à **3 ESP32** opérationnelle (I2C Master/Slave avec diagnostic réel de `0` à `11` + capteurs biomédicaux MAX30102/DHT11 + remontée MQTT + dashboard Node-RED avec alerte automatique LED et notification d'appel patient).

### Limites actuelles
- Le capteur MAX30102 reste sensible aux mouvements du doigt et à la lumière ambiante.
- Le broker Mosquitto fonctionne sans chiffrement TLS ni authentification (`allow_anonymous true`) sur le réseau local de TP.
- La détection d'anomalie cardiaque repose actuellement sur un seuil fixe de 100 BPM.

### Pistes d'amélioration (Prochaines étapes)

- **Intégration mécanique :** Conception d'un boîtier ergonomique imprimé en 3D pour maintenir le doigt stable sur le capteur optique.

---

## 12. Fichiers joints et ressources

### Fichiers du dépôt GitHub

- Code de l'ESP32 n°1 (Slave I2C `0x55`, lecture MAX30102 + DHT11, diagnostic et publication MQTT) https://github.com/jiheneca/tp1/blob/main/slave.ino
- Code de l'ESP32 n°2 (Master I2C de diagnostic et traduction des codes erreur) https://github.com/jiheneca/tp1/blob/main/master.ino
- Code de l'ESP32 n°3 (Pilotage LED externe via MQTT + bouton d'appel patient anti-rebond) https://github.com/jiheneca/tp1/blob/main/alarme.ino
- Export JSON complet du flow et du dashboard Node-RED https://github.com/jiheneca/tp1/blob/main/flows-nodered.json

### Ressources utilisées
- **Dépôt de cours IoT :** [AICOISIS/TpMqttNodeRed](https://github.com/AICOISIS/TpMqttNodeRed/tree/main) — Base des exemples MQTT, I2C Master/Slave et configuration Node-RED.
- **Cirkit Designer :** [app.cirkitdesigner.com](https://app.cirkitdesigner.com) — Réalisation des schémas de câblage avec ESP32 Firebeetle.
- **Wiki DFRobot MAX30102 :** [DFRobot Blood Oxygen & Heart Rate Sensor](https://wiki.dfrobot.com/Heart_Rate_and_Oximeter_Sensor_V2_SKU_SEN0344) — Documentation et bibliothèque I2C du capteur cardiaque.
- **Documentation Arduino-ESP32 I2C :** [Espressif I2C API](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/i2c.html) — Gestion du double contrôleur `TwoWire` et du mode Slave.