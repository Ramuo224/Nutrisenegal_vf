# 🇸🇳 NutriSénégal

**Plateforme numérique de lutte contre la malnutrition infantile au Sénégal : dépistage terrain, prévention par SMS en français et wolof, et cartographie prédictive en temps réel.**

🏆 *Projet conçu et développé dans le cadre d'un **Hackathon** en équipe avec **Desmond Batchi**, **Aïda Thiam**, **Jean Fransnel Ebata** et **Ramuo224**.*

👉 **[Tester la démonstration en ligne](https://TON-LIEN-DEMO.com)** *(remplace par ton lien de déploiement ou retire la ligne si local)*

---

## 💡 Comment ça marche ?

NutriSénégal connecte trois acteurs essentiels autour d'une même boucle de données en temps réel :

1. **Le terrain (`NutriScan`) :** L'agent de santé saisit les mesures de l'enfant (poids, taille, périmètre brachial, œdèmes). L'algorithme applique le protocole OMS et déclenche une alerte SMS immédiate vers le centre de santé en cas d'urgence (`ROUGE`).
2. **La famille (`MamaMenu`) :** Les mères de la zone reçoivent automatiquement des conseils nutritionnels et des recettes locales adaptées à faible coût par SMS, en **français** ou en **wolof**.
3. **Les décideurs (`MaliMap`) :** Une carte interactive croise les cas actifs avec les données météo (pluviométrie) et les prix alimentaires pour anticiper les zones à risque avant qu'une crise ne survienne.

---

## ✨ Fonctionnalités principales

* **🩺 Dépistage rapide selon les normes OMS :** Évaluation automatique basée sur le pire indicateur (œdèmes bilatéraux, périmètre brachial, poids-pour-âge, IMC pédiatrique).
* **📲 Prévention SMS bilingue (Français / Wolof) :** Inscription via formulaire ou par SMS (`9 DIOURBEL`, `WO`), avec simulateur intégré pour tester sans crédit téléphonique.
* **🔄 Suivi complet des cas :** Cycle de prise en charge tracé (`NOUVEAU → PRIS EN CHARGE → TRAITÉ`) ; dès qu'un enfant est guéri, le score de risque de sa région baisse en direct sur la carte.
* **🗺️ Cartographie prédictive (`MaliMap`) :** Calcul d'un score de vulnérabilité sur 100 pour les 14 régions du Sénégal grâce aux données pluviométriques actualisées toutes les 3 heures.
* **🔐 Sécurité & Protection des données de santé :** Accès cloisonné par rôle (**Agent** vs **Admin**), journal complet des activités et hachage sécurisé des mots de passe (PBKDF2-SHA256).

---

## 🛠️ Technologies utilisées

* **Backend :** Python, Flask / FastAPI, Uvicorn
* **Base de données & Cartographie :** SQLite (mode WAL), Folium, GeoJSON
* **APIs & Services :** Open-Meteo (météo en temps réel), Twilio (passerelle SMS avec mode simulation intégré)
* **Sécurité :** Authentification par cookies signés, hachage PBKDF2-HMAC-SHA256

---

## 💻 Installer et tester en local

Aucune clé API n'est requise pour tester : le système bascule automatiquement en **mode simulation SMS** directement visible sur le tableau de bord.

```bash
# 1. Installer les dépendances
pip install -r requirements.txt

# 2. Générer 90 dépistages réalistes de démonstration
python seed_demo.py

# 3. Lancer le serveur
uvicorn main:app --reload
```

Ouvrez ensuite **`http://localhost:8000`** dans votre navigateur.

### 🔑 Comptes de démonstration inclus

| Identifiant | Mot de passe | Rôle | Accès |
| :--- | :--- | :--- | :--- |
| **`awa`** | `demo2026` | Agent terrain (Touba) | Dépistage (`NutriScan`) & Prévention (`MamaMenu`) |
| **`moussa`** | `demo2026` | Agent terrain (Matam) | Dépistage (`NutriScan`) & Prévention (`MamaMenu`) |
| **`admin`** | `admin2026` | Coordination nationale | Accès complet, carte `MaliMap`, suivi des cas & journal |

---

## 🏗️ Architecture du projet

```text
FastAPI (main.py)
├── nutriscan.py   # Moteur de diagnostic OMS et alertes urgentes
├── mamamenu.py    # Recommandation nutritionnelle et bot SMS (FR / WO)
├── malimap.py     # Score de risque régional et carte interactive Folium
├── scheduler.py   # Mise à jour météo (Open-Meteo) et prix toutes les 3 h
├── sms.py         # Passerelle Twilio avec mode simulation intégré
└── db.py          # Base de données SQLite et gestion des accès
```

---

## 👥 Équipe Hackathon

* **Desmond Batchi**
* **Aïda Thiam**
* **Jean Fransnel Ebata**
* **Ramuo224**

---

© 2026 Équipe NutriSénégal — Tous droits réservés.
