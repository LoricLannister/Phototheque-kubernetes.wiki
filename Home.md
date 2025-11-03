# 🏠 1. Home

## Photothèque – Kubernetes Deployment Pipeline

Bienvenue sur le wiki du projet **Photothèque**, une application Node.js déployée sur un cluster Kubernetes distribué.

Ce wiki a pour but de documenter de manière claire et détaillée l'ensemble de l'infrastructure. Il explique comment déployer les composants, comprendre leur interaction et superviser le système. Bien que le projet simule un cycle Dev → Test → Prod, l'implémentation se concentre sur un environnement `dev` complet et fonctionnel, déployé sur un cluster local.

L'application au cœur de ce projet, **Photothèque**, est un service web simple mais fonctionnel permettant aux utilisateurs de créer des albums et de téléverser leurs photos. Elle sert à démontrer la robustesse de l'infrastructure mise en place.

---

## 🎯 Objectif du projet

Mettre en place une infrastructure complète, automatisée et observable, démontrant les concepts suivants :

* **Une base de données MongoDB shardée** et répliquée pour garantir la disponibilité et la scalabilité.
* **Une application Node.js répliquée** via un `Deployment` Kubernetes pour assurer la tolérance aux pannes.
* **Un reverse proxy (Nginx) et une couche de cache (Varnish)** pour optimiser les performances et exposer l'application via un point d'entrée unique.
* **Un pipeline CI/CD avec GitHub Actions** assurant le test, le build et la publication automatique des images Docker.
* **Un monitoring avec Prometheus et Grafana** pour observer la charge CPU/RAM et la santé du système en temps réel.

---

## 🏗️ Vue d'ensemble de l'Architecture

Voici un schéma représentant l'interaction entre les différents composants de notre infrastructure une fois déployés sur Kubernetes :

A finir 



---

## 📚 Sommaire du Wiki

Ce wiki est organisé en plusieurs sections pour vous guider à travers le projet.

* **2. Installation et Déploiement :** Le guide de démarrage rapide pour lancer l'infrastructure.
* **3. Architecture Détaillée :** Une description du rôle de chaque composant.
* **4. Base de Données : MongoDB Shardée :** Un focus sur la configuration de notre base de données distribuée.
* **5. Pipeline CI/CD : GitHub Actions :** Le fonctionnement de notre chaîne d'intégration continue.
* **6. Déploiement Automatique :** L'explication du mécanisme de mise à jour automatique.
* **7. Monitoring : Grafana et Prometheus :** Comment observer et superviser notre application.