# Rapport d'analyse statique - UnCrackable-Level1

## Informations générales


* **Analyste :** Ella Vanessa MUGISHA
* **APK analysé :** UnCrackable-Level1.apk
* **Outils utilisés :** JADX GUI v1.5.5, dex2jar v2.4, JD-GUI v1.6.x

---

## Résumé

Cette analyse statique a révélé **4 vulnérabilités potentielles** dans l'application UnCrackable-Level1.
Les principales préoccupations concernent la présence d’un secret codé en dur, une logique de validation côté client et l’activation du mode debug.
Le niveau de risque global est évalué comme **élevé**.

Actions prioritaires recommandées :

1. Supprimer les secrets codés en dur et utiliser un stockage sécurisé.
2. Déplacer la logique critique côté serveur.
3. Désactiver le mode debug en production.

---

## Constats détaillés

### Constat #1 : Secret codé en dur

**Sévérité :** Élevée
**Description :** Une chaîne contenant un secret est directement présente dans le code source de l’application.
**Localisation :** `sg.vantagepoint.uncrackable1.MainActivity.verify()`
**Impact potentiel :** Un attaquant peut récupérer ce secret via reverse engineering et contourner la sécurité.
**Remédiation recommandée :** Stocker les secrets de manière sécurisée (ex : Android Keystore) ou côté serveur.
<img width="1917" height="1141" alt="image" src="https://github.com/user-attachments/assets/7811a282-957c-4dbe-8269-2ca82d0f04e1" />

---

### Constat #2 : Logique sensible côté client

**Sévérité :** Élevée
**Description :** La validation du mot de passe est effectuée directement dans le code de l’application.
**Localisation :** `MainActivity.verify()`
**Impact potentiel :** La logique peut être analysée et contournée facilement.
**Remédiation recommandée :** Déplacer la validation côté serveur ou utiliser des mécanismes sécurisés.
<img width="1917" height="1141" alt="image" src="https://github.com/user-attachments/assets/5ffdaf85-ec81-4340-933c-7655f9921024" />


---


### Constat #3 : Mode debug activé

**Sévérité :** Moyenne
**Description :** L’application contient des indicateurs montrant qu’elle peut être exécutée en mode debug.
**Localisation :** `MainActivity.onCreate()`
**Impact potentiel :** Facilite l’analyse dynamique et le reverse engineering.
**Remédiation recommandée :** Désactiver le mode debug en production (`android:debuggable="false"`).
<img width="1917" height="1141" alt="image" src="https://github.com/user-attachments/assets/9c8a50ec-dd13-4fe9-a57a-cf010265125d" />

---

### Constat #4 : Détection d’environnement root contournable

**Sévérité :** Moyenne
**Description :** L’application vérifie la présence de "test-keys" pour détecter un environnement non sécurisé.
**Localisation :** `sg.vantagepoint.a.c.b()`
**Impact potentiel :** Cette protection peut être contournée par un attaquant expérimenté.
**Remédiation recommandée :** Implémenter des mécanismes de sécurité renforcés (root detection avancée, checks côté serveur).
<img width="1918" height="877" alt="image" src="https://github.com/user-attachments/assets/500953fd-2d9f-4683-afe4-cc67059765b4" />

---
### Annexes
Permissions demandées
Aucune permission critique identifiée dans cette analyse
Composants exportés
Aucun composant exporté critique identifié

---


### Autres éléments 

* Le code est facilement décompilable, indiquant une absence d’obfuscation efficace
* Le fichier `app.jar` a été généré avec succès pour une analyse complémentaire
  <img width="1493" height="464" alt="image" src="https://github.com/user-attachments/assets/a0e7e6f2-2a35-44c8-a09e-be76fb433761" />

--- 


  ## Questions guidées

### 1. Permissions excessives

Aucune permission excessive n’a été identifiée dans cette application.
L’application étant simple (crackme), elle ne requiert pas d’accès particulier aux ressources sensibles.

---

### 2. Composant exporté exploitable

Aucun composant exporté critique n’a été identifié.
De manière générale, un composant exporté pourrait être exploité par une application malveillante pour lancer des activités ou services sans autorisation, entraînant des actions non prévues.

---

### 3. URL en clair

Aucune URL en clair n’a été trouvée.
Si c’était le cas, il serait recommandé d’utiliser HTTPS, d’éviter le hardcoding et de stocker les endpoints côté serveur ou dans une configuration sécurisée.

---

### 4. Obfuscation et analyse statique

L’obfuscation complique l’analyse en rendant les noms de classes et méthodes illisibles.
Cependant, certaines parties restent généralement accessibles :

* les chaînes de caractères
* les ressources (XML)
* la logique globale de l’application

---

### 5. Token : mémoire vs SharedPreferences

Un token en mémoire est temporaire et disparaît à la fermeture de l’application.
Un token dans SharedPreferences est persistant et peut être extrait, ce qui représente un risque plus élevé.

---

### 6. android:allowBackup="true"

Ce paramètre permet l’extraction des données de l’application via des sauvegardes.
Le risque est une fuite d’informations sensibles.
Correction :

```xml
android:allowBackup="false"
```

---

### 7. exported="true" vs intent-filter

Un composant avec `exported="true"` est explicitement accessible.
Un composant avec un intent-filter sans attribut `exported` peut être implicitement exposé, ce qui augmente le risque car moins visible.

---

### 8. WebView.setJavaScriptEnabled(true)

Activer JavaScript dans une WebView augmente les risques d’attaques (XSS, injection).
Il est recommandé de limiter son usage et de sécuriser les contenus chargés.



