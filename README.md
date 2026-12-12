# Base-Template

# 🚀 R2v | FiveM Base Template

Bienvenue sur **R2v Base Template**, une base FiveM conçue pour offrir une fondation propre, optimisée et facilement personnalisable pour la création de votre serveur FiveM.

Cette base intègre des ressources essentielles, notamment **oxmysql** et **ox_inventory**, afin de faciliter le développement et la gestion de votre serveur.

---

## 📦 Fonctionnalités

- ⚡ Base FiveM propre et organisée.
- 🗄️ Intégration de **oxmysql** pour la gestion de la base de données.
- 🎒 Intégration de **ox_inventory** pour la gestion de l'inventaire.
- 🛠️ Structure pensée pour faciliter l'ajout de scripts et de ressources.
- 🔧 Configuration personnalisable.
- 🚀 Base conçue pour être évolutive et facile à prendre en main.

## 🧰 Dépendances

Les ressources suivantes sont nécessaires au fonctionnement de la base :

| Ressource | Description |
|---|---|
| [oxmysql](https://github.com/overextended/oxmysql) | Gestion de la base de données MySQL |
| [ox_inventory](https://github.com/overextended/ox_inventory) | Système d'inventaire |
| [FXServer](https://runtime.fivem.net/artifacts/fivem/build_server_windows/master/) | Serveur FiveM |

## 📥 Installation

1. Téléchargez ou clonez le repository.
2. Placez les fichiers dans votre dossier serveur FiveM.
3. Configurez votre connexion MySQL dans le fichier `server.cfg`.
4. Importez les fichiers SQL nécessaires dans votre base de données.
5. Vérifiez que toutes les dépendances sont installées.
6. Configurez vos ressources dans le `server.cfg`.
7. Démarrez votre serveur.

## ⚙️ Configuration

Exemple de configuration pour `server.cfg` :

```cfg
# Database
set mysql_connection_string "mysql://user:password@localhost/database?charset=utf8mb4"

# Core dependencies
ensure oxmysql
ensure ox_lib
ensure ox_inventory

# Resources
ensure [standalone]
ensure [dependencies]
ensure [scripts]
```

**Attention :** adaptez les noms des dossiers et l'ordre de démarrage selon votre installation.

## 📁 Organisation

La structure du serveur peut être organisée de la manière suivante :

## 👨‍💻 Créateur

**R2v**

Créateur et développeur de cette base template FiveM.

## 📜 Licence

Projet destiné à servir de base de développement pour vos propres projets FiveM.

Merci de respecter les licences originales des ressources utilisées dans ce projet.

---

<p align="center">
  **R2v Base Template**
  <br>
  Made with ❤️ by R2v
</p>
