# Logiciels utilisés

Cette page présente les différents logiciels nécessaires au développement du projet, leur rôle, leur méthode d'installation ainsi que les commandes permettant de vérifier leur bonne installation.

## 1. Git SCM

**Version minimale requise : 2.51.0**

[Git SCM](https://git-scm.com/) est le système de gestion de versions utilisé pour suivre les modifications du projet et permettre la collaboration avec GitHub. Il permet notamment de créer des commits, de gérer les branches et de synchroniser le projet avec un dépôt distant.

### Installation

Sous Windows, Git peut être téléchargé depuis la page officielle :

[https://git-scm.com/install/windows](https://git-scm.com/install/windows)

Il suffit de télécharger l'installateur **Git for Windows**, puis de suivre les différentes étapes de l'assistant d'installation avec les options par défaut.

Il est également possible de l'installer avec **Windows Package Manager (winget)** :

```powershell
winget install --id Git.Git -e --source winget
```

La documentation officielle de Git fournit également des informations supplémentaires sur l'installation et l'utilisation du logiciel.

### Vérification de l'installation

Après l'installation, ouvrir **PowerShell**, **CMD** ou **Git Bash**, puis exécuter :

```bash
git --version
```

Exemple de résultat attendu :

```text
git version 2.55.0.windows.1
```

La version installée doit être **supérieure ou égale à 2.51.0**.

---

## 2. WebStorm

**Version minimale requise : 2025.2**

[WebStorm](https://www.jetbrains.com/webstorm/) est un environnement de développement intégré (**IDE - Integrated Development Environment**) développé par JetBrains. Il est principalement destiné au développement JavaScript et TypeScript et permet notamment d'écrire, modifier, exécuter et déboguer le code du projet.

### Installation

La page officielle de téléchargement de WebStorm est disponible ici :

[https://www.jetbrains.com/webstorm/download/?section=windows](https://www.jetbrains.com/webstorm/download/?section=windows)

Sous Windows, il suffit de télécharger l'installateur `.exe`, de l'exécuter et de suivre les étapes de l'assistant d'installation.

JetBrains recommande également l'utilisation de **JetBrains Toolbox**, qui permet d'installer et de gérer facilement WebStorm et ses différentes versions.

Documentation officielle :

[https://www.jetbrains.com/help/webstorm/installation-guide.html](https://www.jetbrains.com/help/webstorm/installation-guide.html)

### Vérification de l'installation

Pour vérifier la version installée, ouvrir WebStorm puis aller dans :

**Help → About**

La version de WebStorm est alors affichée dans la fenêtre d'informations.

Exemple :

```text
WebStorm 2026.2
```

La version installée doit être **supérieure ou égale à 2025.2**.

---

## 3. Node.js

**Version minimale requise : 22.18.0**

[Node.js](https://nodejs.org/) est un environnement d'exécution permettant d'exécuter du JavaScript en dehors d'un navigateur. Il est notamment utilisé pour exécuter les outils nécessaires au développement du projet et pour utiliser les paquets JavaScript installés avec npm.

> **Remarque :** Node.js est un environnement d'exécution JavaScript et non un framework.

### Installation

La page officielle de téléchargement de Node.js est disponible ici :

[https://nodejs.org/en/download](https://nodejs.org/en/download)

Sous Windows, il est recommandé d'utiliser la version **LTS** proposée sur le site officiel, puis de suivre les étapes de l'installateur.

La documentation npm recommande également l'utilisation d'un gestionnaire de versions Node.js lorsque cela est possible. Pour une installation classique sous Windows, l'installateur officiel Node.js convient également.

Documentation officielle :

[https://docs.npmjs.com/downloading-and-installing-node-js-and-npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)

### Vérification de l'installation

Après l'installation, ouvrir **PowerShell** ou **CMD** et exécuter :

```bash
node -v
```

Exemple :

```text
v24.19.0
```

La version installée doit être **supérieure ou égale à 22.18.0**.

---

## 4. npm

**Version minimale requise : 11.5.2**

[npm](https://www.npmjs.com/) est le gestionnaire de paquets de l'écosystème Node.js. Il permet d'installer, mettre à jour et gérer les dépendances JavaScript utilisées par le projet. Les dépendances peuvent notamment être définies dans le fichier `package.json`.

### Installation

npm est généralement installé automatiquement avec Node.js lorsque celui-ci est installé à l'aide de l'installateur officiel. Il n'est donc normalement pas nécessaire de réaliser une installation séparée.

La documentation officielle explique l'installation de Node.js et npm :

[https://docs.npmjs.com/downloading-and-installing-node-js-and-npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)

Pour mettre npm à jour vers la dernière version disponible, la commande suivante peut être utilisée :

```bash
npm install -g npm
```

### Vérification de l'installation

Après l'installation de Node.js, ouvrir **PowerShell** ou **CMD** et exécuter :

```bash
npm -v
```

Exemple :

```text
11.17.0
```

La version installée doit être **supérieure ou égale à 11.5.2**.

---

## Résumé des versions requises

| Logiciel | Version minimale | Rôle |
|---|---:|---|
| [Git SCM](https://git-scm.com/) | 2.51.0 | Système de gestion de versions (VCS) |
| [WebStorm](https://www.jetbrains.com/webstorm/) | 2025.2 | Environnement de développement intégré (IDE) |
| [Node.js](https://nodejs.org/) | 22.18.0 | Environnement d'exécution JavaScript |
| [npm](https://www.npmjs.com/) | 11.5.2 | Gestionnaire de paquets et de dépendances JavaScript |

## Preuves d'installation

Pour répondre à la consigne, les résultats des commandes de vérification ainsi qu'une capture d'écran de la version de WebStorm doivent être ajoutés à cette page.

Exemple pour Git :

```text
git --version
git version 2.55.0.windows.1
```

Exemple pour Node.js :

```text
node -v
v24.19.0
```

Exemple pour npm :

```text
npm -v
11.17.0
```

Pour WebStorm, une capture de la fenêtre **Help → About** montrant la version installée peut être ajoutée ici.