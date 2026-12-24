# Home Lab : Active Directory et SIEM (Splunk)

## Table des matières

* [À propos du projet](#à-propos-du-projet)
* [Architecture du réseau](#architecture-du-réseau)
* [Technologies et outils utilisés](#technologies-et-outils-utilisés)
* [Étapes réalisées](#étapes-réalisées)
* [Prochaines étapes](#prochaines-étapes)
* [Crédits et ressources](#crédits-et-ressources)

## À propos du projet

Ce dépôt documente la mise en place d'un laboratoire personnel (Home Lab) simulant un environnement d'entreprise avec un domaine Active Directory (`aymen.local`) et un serveur SIEM (Splunk).

L'objectif est de pratiquer l'administration système, la configuration de la collecte de logs (télémétrie) et, dans un second temps, la détection d'intrusions.

*Statut actuel : L'infrastructure de base et la remontée des logs vers Splunk sont fonctionnelles. La prochaine étape consistera à ajouter une machine Kali Linux pour simuler des attaques et analyser les traces générées.*

## Architecture du réseau

L'ensemble des machines virtuelles évolue dans le sous-réseau `192.168.69.0/24`.

<img width="601" height="583" alt="image" src="https://github.com/user-attachments/assets/6879f71c-1e0a-49e3-a715-9778679ab59b" />

### Inventaire des machines virtuelles

| Machine | Système d'exploitation | Rôle | Adresse IP | Ressources (RAM / CPU) |
| :--- | :--- | :--- | :--- | :--- |
| **Serveur SIEM** | Ubuntu Server | Serveur Splunk (Collecte et analyse) | `192.168.69.10` | 4 Go RAM / CPU par défaut |
| **Contrôleur de Domaine (DC)** | Windows Server `[2019/2022]` | Active Directory (AD DS), DNS | `192.168.69.7` | 4 Go RAM / CPU par défaut |
| **Poste Client (Target PC)** | Windows 11 | Poste utilisateur joint au domaine | Choisi par DHCP | 4 Go RAM / CPU par défaut |
| **Machine d'attaque** *(À venir)* | Kali Linux | Simulation d'attaques | `192.168.69.250` | 4 Go RAM / CPU par défaut |

## Technologies et outils utilisés

* **Hyperviseur :** VMware Workstation
* **Gestion des identités :** Active Directory Domain Services (AD DS)
* **SIEM :** Splunk Enterprise
* **Collecte de logs :**
  * Splunk Universal Forwarder
  * Sysmon (System Monitor) avec la configuration d'Olaf Hartong
* **Systèmes d'exploitation :** Windows Server, Windows 10, Ubuntu Server

## Étapes réalisées

### 1. Préparation de l'environnement

* Configuration d'un réseau virtuel dédié sur le sous-réseau `192.168.69.0/24` dans VMware Workstation.
* Allocation de 4 Go de RAM (et configuration CPU par défaut) pour chaque machine virtuelle.
* Planification de l'adressage IP statique pour les serveurs.

### 2. Déploiement du SIEM (Splunk)

* Installation et configuration de base d'Ubuntu Server.
* Installation de Splunk Enterprise et configuration de l'écoute sur le port `9997`.
* Création d'un index dédié pour recevoir les données des machines Windows.

### 3. Mise en place du Contrôleur de Domaine

* Installation de Windows Server et promotion en Contrôleur de Domaine (AD DS).
* Création du domaine `aymen.local` et mise en place des premiers comptes utilisateurs (un utilisateur dans le groupe `IT` et un utilisateur dans le groupe `HR`).
* Installation de Sysmon (avec la configuration d'Olaf Hartong) et du Splunk Universal Forwarder pour transférer les journaux Windows (Security, Application, System) ainsi que les événements Sysmon vers Splunk.
<img width="975" height="738" alt="image" src="https://github.com/user-attachments/assets/6e8c83ab-8993-4cac-a36a-c247f33bcd8d" />
<img width="975" height="733" alt="image" src="https://github.com/user-attachments/assets/92147b01-5a29-4717-b4bd-c0ff6a537ba4" />


### 4. Déploiement du poste client et validation

* Installation d'un poste Windows 10 et jonction au domaine `aymen.local`.
* Déploiement de Sysmon et du Splunk Universal Forwarder sur le poste client.
* Vérification dans l'interface Splunk de la bonne réception des logs en provenance du DC et du poste client.

## Prochaines étapes

* [ ] **Déploiement de Kali Linux :** Ajout d'une machine d'attaque dans le sous-réseau `192.168.69.0/24`.
* [ ] **Simulation d'attaques :** Exécution de scénarios contre le poste cible et Active Directory (force brute, énumération, mouvements latéraux).
* [ ] **Analyse et détection :** Rédaction de requêtes SPL dans Splunk pour repérer les indicateurs de compromission (IoC) et création d'alertes.

## Crédits et ressources

* Projet basé sur la playlist Active Directory de [MyDFIR](https://www.youtube.com/@MyDFIR).
* Configuration Sysmon : [Olaf Hartong (sysmon-modular)](https://github.com/olafhartong/sysmon-modular).
* Documentation officielle de Splunk et Microsoft Sysinternals.
