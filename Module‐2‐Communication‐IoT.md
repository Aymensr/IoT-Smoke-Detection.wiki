# Module 2 — Communication IoT

## 1. Objectif

L'objectif de ce module est d'assurer la communication entre la carte ESP32 et le système de supervision à travers un réseau Wi-Fi et le protocole MQTT.

Ce module permet de transmettre les données collectées par le capteur MQ-2 vers un serveur afin qu'elles puissent être exploitées par l'interface utilisateur.

## 2. Matériel utilisé

- Carte ESP32 : assure la communication sans fil.
- Capteur MQ-2 : fournit les données à transmettre.
- Routeur Wi-Fi ou point d'accès : fournit la connexion réseau.

## 3. Technologies utilisées

- Wi-Fi : connexion de l'ESP32 au réseau.
- MQTT : protocole léger de communication IoT.
- Mosquitto : broker MQTT permettant de recevoir et distribuer les messages.
- Arduino IDE : programmation de l'ESP32.

## 4. Fonctionnement

La communication se déroule en plusieurs étapes :

1. L'ESP32 se connecte au réseau Wi-Fi.
2. L'ESP32 établit une connexion avec le broker MQTT.
3. Il récupère les valeurs mesurées par le capteur MQ-2.
4. Il publie les données dans un topic MQTT.
5. Le serveur MQTT reçoit les messages et les met à disposition des applications abonnées.

## 5. Exemple de structure MQTT

**Topic :**

```text
iot/smoke/sensor
```

**Exemple de message JSON :**

```json
{
  "sensor": "MQ-2",
  "value": 450,
  "status": "normal"
}
```

Les valeurs sont données à titre d'exemple.

## 6. Rôle du broker MQTT

Le broker MQTT joue le rôle d'intermédiaire entre les équipements IoT et les applications.

Il reçoit les messages publiés par l'ESP32 et les transmet aux clients abonnés au topic correspondant.

## 7. Résultat attendu

Les données du capteur sont transmises automatiquement à travers le réseau Wi-Fi vers le broker MQTT.

L'interface utilisateur peut ensuite récupérer ces informations pour afficher l'état du système.

## 8. Conclusion

Ce module assure la communication entre la partie matérielle et la partie logicielle du projet. Le protocole MQTT facilite l'échange des données grâce à sa légèreté et à son adaptation aux systèmes IoT.