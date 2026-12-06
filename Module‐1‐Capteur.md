# Module 1 — Capteur et acquisition

## 1. Objectif

L'objectif de ce module est de détecter la présence de fumée et de gaz dans l'environnement à l'aide d'un capteur MQ-2 connecté à une carte ESP32.

Ce module permet de mesurer le niveau de gaz et de fumée, puis de transmettre les valeurs mesurées au système.

## 2. Matériel utilisé

- Capteur MQ-2 : détection de fumée et de gaz.
- Carte ESP32 : traitement des données du capteur.
- Fils de connexion : liaison entre les composants.
- Câble USB : alimentation et programmation de l'ESP32.

## 3. Technologies utilisées

- Arduino IDE : programmation de la carte ESP32.
- Langage C/C++ : développement du programme.
- Capteur MQ-2 : acquisition des données environnementales.

## 4. Fonctionnement

Le fonctionnement de ce module se déroule en plusieurs étapes :

1. Le capteur MQ-2 détecte la présence de fumée ou de gaz.
2. Il fournit une valeur analogique correspondant à la concentration détectée.
3. L'ESP32 récupère cette valeur à travers une entrée analogique.
4. Le programme traite la valeur mesurée.
5. Les données sont préparées pour être transmises au module de communication IoT.

## 5. Exemple de code

```cpp
#define MQ2_PIN 34

void setup() {
  Serial.begin(115200);
}

void loop() {
  int valeur = analogRead(MQ2_PIN);

  Serial.print("Valeur du capteur MQ-2 : ");
  Serial.println(valeur);

  delay(1000);
}
```

## 6. Résultat attendu

Le capteur permet de récupérer régulièrement des mesures liées à la présence de fumée ou de gaz.

Les valeurs sont affichées sur le moniteur série de l'IDE Arduino et peuvent ensuite être transmises au système IoT.

## 7. Conclusion

Ce module constitue la première partie du système de détection de fumée. Il assure l'acquisition des données nécessaires au fonctionnement global du projet.