
# Système d'alerte IoT pour la détection de fumée

Bienvenue dans le Wiki collaboratif de notre projet IoT.

Ce Wiki centralise la documentation technique, les travaux des membres, les tests et les décisions prises pendant le développement du projet.

---

## 1. Informations générales

| Information | Description |
|---|---|
| Nom du projet | Système d'alerte IoT pour la détection de fumée |
| Domaine | Internet des objets (IoT) |
| Capteur | MQ-2 |
| Carte électronique | ESP32 |
| Communication | Wi-Fi / MQTT |
| Nombre de membres | 3 |
| Responsable Module 1 | Aymen |
| Responsable Module 2 | Amine |
| Responsable Module 3 | Hamid |

---

## 2. Sommaire

1. [Présentation du projet](#3-présentation-du-projet)
2. [Objectifs](#4-objectifs)
3. [Architecture générale](#5-architecture-générale)
4. [Organisation de l'équipe](#6-organisation-de-léquipe)
5. [Modules techniques](#7-modules-techniques)
6. [Documentation du projet](#8-documentation-du-projet)
7. [Tests et validations](#9-tests-et-validations)
8. [Discussion et collaboration](#10-discussion-et-collaboration)
9. [Conclusion](#11-conclusion)

---

## 3. Présentation du projet

Ce projet consiste à concevoir un système intelligent basé sur l'Internet des objets (IoT), capable de détecter la présence de fumée et d'envoyer une alerte à l'utilisateur.

Le système utilise un capteur MQ-2 connecté à un microcontrôleur ESP32. Les données sont transmises via Wi-Fi et MQTT vers une interface utilisateur.

Le projet est divisé en trois modules techniques réalisés par les trois membres du groupe.

---

## 4. Objectifs

- Détecter la présence de fumée.
- Collecter les données du capteur.
- Traiter les informations avec ESP32.
- Transmettre les données via Wi-Fi et MQTT.
- Afficher les alertes sur une interface.
- Enregistrer les événements.

---

## 5. Architecture générale

Le système est organisé selon l'architecture suivante :

**Capteur MQ-2 → ESP32 → Wi-Fi / MQTT → Interface utilisateur → Base de données**

Chaque élément possède un rôle précis dans la collecte, la transmission et la visualisation des données.

---

## 6. Organisation de l'équipe

| Membre | Module | Responsabilité |
|---|---|---|
| Aymen | Module 1 | Capteur et acquisition |
| Amine | Module 2 | Communication IoT |
| Hamid | Module 3 | Interface utilisateur |

---

## 7. Modules techniques

### Module 1 — Capteur et acquisition

**Responsable : Aymen**

Ce module assure la détection de fumée à l'aide du capteur MQ-2 et la récupération des données par l'ESP32.

[Consulter le Module 1 — Capteur et acquisition](Module-1-Capteur)

### Module 2 — Communication IoT

**Responsable : Amine**

Ce module assure la transmission des données entre l'ESP32 et le système IoT à travers Wi-Fi et MQTT.

[Consulter le Module 2 — Communication IoT](Module-2-Communication-IoT)

### Module 3 — Interface utilisateur

**Responsable : Hamid**

Ce module permet de visualiser les données reçues et d'afficher les alertes à l'utilisateur.

[Consulter le Module 3 — Interface utilisateur](Module-3-Interface-Utilisateur)

---

## 8. Documentation du projet

Cette section regroupe les différentes ressources documentaires.

- [Index de la documentation](Index-Documentation)
- [Modèle de documentation des modules](Template-Module)

---

## 9. Tests et validations

Cette page regroupe les tests réalisés par les trois membres pour vérifier le fonctionnement de chaque module et du système complet.

[Consulter les tests et validations](Tests-et-Validations)

---

## 10. Discussion et collaboration

Cette page permet aux membres de partager leurs propositions, remarques et décisions concernant le projet.

[Accéder à la discussion du projet](Discussion)

---

## 11. Conclusion

Ce projet permet de mettre en pratique les technologies IoT, les réseaux sans fil et la communication MQTT.

Le Wiki collaboratif permet aux trois membres de partager leurs connaissances, documenter leurs travaux, suivre les modifications et organiser la documentation technique du projet.

[Consulter le Module 1 — Capteur et acquisition](./Module-1-Capteur)

[Consulter le Module 2 — Communication IoT](./Module-2-Communication-IoT)

[Consulter le Module 3 — Interface utilisateur](./Module-3-Interface-Utilisateur)
---

**Équipe du projet : Aymen – Amine – Hamid**
