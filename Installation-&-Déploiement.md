# 🚀 2. Installation & Déploiement

Ce guide vous accompagne pour déployer l'intégralité de l'infrastructure **Photothèque** sur votre cluster local. Chaque étape est conçue pour être simple et reproductible.

---

## ✅ Prérequis

Avant de commencer, il est essentiel de s'assurer que votre environnement de travail dispose des outils suivants :

* **Docker Desktop** : C'est la solution que nous recommandons. Assurez-vous que le moteur Kubernetes est bien activé dans `Settings > Kubernetes`.
* **kubectl** : L'outil en ligne de commande pour interagir avec l'API Kubernetes. Il est inclus par défaut avec Docker Desktop.
* **Git** : Pour cloner le dépôt contenant tous les fichiers de configuration du projet.

---

## ⚙️ Séquence de Déploiement

L'ordre des commandes est important pour garantir que les dépendances entre les services soient respectées, notamment que la base de données soit prête avant que l'application ne tente de s'y connecter.

### 1. Cloner le Dépôt du Projet

Ouvrez un terminal et placez-vous dans votre répertoire de travail habituel pour cloner le projet.

```bash
# Remplacez l'URL par celle de votre dépôt GitHub
git clone [https://github.com/votre-user/Phototheque-kubernetes.git](https://github.com/votre-user/Phototheque-kubernetes.git)

# Naviguez à la racine du projet cloné
cd Phototheque-kubernetes