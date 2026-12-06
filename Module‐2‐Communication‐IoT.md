Module 2 — Communication IoT
Responsable : Amine
Statut : En cours
1. Présentation du module
Ce module assure la communication entre l'ESP32 et le reste du système IoT. Il permet de transmettre les données récupérées par le capteur MQ-2 vers une interface utilisateur à travers un réseau Wi-Fi et le protocole MQTT.
2. Objectifs
Connecter l'ESP32 au réseau Wi-Fi.
Utiliser le protocole MQTT pour transmettre les données.
Envoyer les mesures vers un broker MQTT.
Permettre à l'interface utilisateur de recevoir les données.
3. Matériel et technologies utilisés
Technologie
Rôle
ESP32
Envoi des données
Wi-Fi
Connexion au réseau
MQTT
Protocole de communication
Broker MQTT
Réception et distribution des messages
4. Fonctionnement
L'ESP32 récupère les mesures du capteur MQ-2.
Il se connecte au réseau Wi-Fi.
Il établit une connexion avec le broker MQTT.
Il publie les mesures dans un sujet MQTT (topic).
L'interface utilisateur s'abonne à ce sujet pour recevoir les données.
5. Architecture de communication
Capteur MQ-2 → ESP32 → Wi-Fi → Broker MQTT → Interface utilisateur
6. Entrées et sorties
Entrées
Sorties
Mesures du capteur
Messages MQTT
Paramètres Wi-Fi
Connexion réseau
Données de l'ESP32
Données disponibles pour l'interface
7. Tests et validation
Test
Résultat attendu
Résultat obtenu
Connexion Wi-Fi
ESP32 connecté au réseau
À compléter
Connexion MQTT
ESP32 connecté au broker
À compléter
Publication MQTT
Message reçu par le broker
À compléter
Réception des données
Interface reçoit les mesures
À compléter
8. Difficultés rencontrées
À compléter selon les problèmes réellement rencontrés.
9. Améliorations possibles
Ajouter une reconnexion automatique en cas de perte du Wi-Fi.
Améliorer la fiabilité de la transmission.
Ajouter une sécurité à la communication MQTT.
10. Références
Documentation officielle MQTT.
Documentation ESP32.
Documentation du broker MQTT utilisé.