# 🚗 Car Rental Website hhhh

## 📌 Description

Ce projet est une application web simple de **location de voitures** développée en **HTML, CSS et JavaScript**.
Il permet aux utilisateurs de consulter des voitures disponibles, voir leurs détails et effectuer une réservation basique.

---

## 🎯 Fonctionnalités

* 📋 Affichage des voitures disponibles
* 🔍 Détails de chaque voiture (nom, prix, image, description)
* 📅 Réservation d'une voiture
* 🧮 Calcul du prix selon la durée de location
* 📱 Design responsive (compatible mobile et desktop)

---

## 🛠️ Technologies utilisées

* **HTML5** : Structure du site
* **CSS3** : Style et mise en page
* **JavaScript (Vanilla JS)** : Interaction et logique

---

## 📂 Structure du projet

```
car-rental/
│
├── index.html        # Page principale
├── style.css         # Fichier de style
├── script.js         # Script JavaScript
├── images/           # Images des voitures
└── README.md         # Documentation
```

---

## 🚀 Installation

1. Télécharger ou cloner le projet :

```bash
git clone https://github.com/votre-repo/car-rental.git
```

2. Ouvrir le fichier :

```
index.html
```

dans votre navigateur.

---

## 💡 Exemple de fonctionnalités JS

* Calcul automatique du prix :

```javascript
function calculerPrix(jours, prixParJour) {
    return jours * prixParJour;
}
```

* Affichage dynamique des voitures :

```javascript
const voitures = [
    { nom: "BMW", prix: 100 },
    { nom: "Audi", prix: 90 }
];

voitures.forEach(v => {
    console.log(v.nom + " - " + v.prix + "€/jour");
});
```

---

## 🎨 Améliorations possibles

* 🔐 Ajouter un système de connexion
* 💳 Intégrer un paiement en ligne
* 🗄️ Connecter à une base de données
* ⭐ Ajouter un système d'avis clients

---

## 👨‍💻 Auteur

*El Idrissi Hamza
*Benjelloun Othmane

---

## 📄 Licence

Ce projet est libre d'utilisation à des fins éducatives.

---
