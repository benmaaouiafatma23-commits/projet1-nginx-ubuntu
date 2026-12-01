# Serveur web statique avec Nginx sur Ubuntu Server

Déploiement d'un serveur web statique **Nginx** sur **Ubuntu Server 22.04 LTS**, dans une machine virtuelle VirtualBox, protégé par le pare-feu **UFW**.

> Projet réalisé dans le cadre de ma formation en ingénierie informatique (spécialité **Systèmes et Réseaux**), ISI Kef – Université de Jendouba.

## Objectifs

- Installer et configurer un serveur web Nginx
- Sécuriser l'accès avec le pare-feu UFW
- Déployer une page HTML statique
- Tester l'accès depuis un navigateur sur un autre poste

## Technologies utilisées

| Outil | Version | Rôle |
|---|---|---|
| Ubuntu Server | 22.04 LTS | Système d'exploitation |
| Nginx | 1.18 | Serveur web |
| UFW | Inclus dans Ubuntu | Pare-feu |
| VirtualBox | 7.x | Virtualisation (mode réseau Bridged) |

## Architecture

```
PC Windows (navigateur)
       |
       |  http://<IP_DE_LA_VM>
       |
  VirtualBox (mode Bridged)
       |
  VM Ubuntu Server 22.04
       |
  Nginx (port 80)
       |
  /var/www/html/index.html
```

En mode **Bridged**, la VM obtient sa propre adresse IP sur le réseau local, ce qui permet de l'atteindre depuis un autre poste.

## Étapes d'installation

### 1. Mise à jour du système

```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Installation de Nginx

```bash
sudo apt install nginx -y
sudo systemctl enable --now nginx
```

### 3. Configuration du pare-feu UFW

On autorise SSH **avant** d'activer UFW, pour ne pas se bloquer hors de la VM.

```bash
sudo ufw allow 22/tcp
sudo ufw allow 'Nginx HTTP'
sudo ufw enable
sudo ufw status
```

### 4. Déploiement de la page HTML

```bash
sudo nano /var/www/html/index.html
```

Le fichier [`index.html`](index.html) de ce dépôt contient la page déployée.

### 5. Vérification

```bash
sudo systemctl status nginx
curl http://localhost
hostname -I
```

## Résultats en images

![Nginx actif](screenshots/nginx-status.png)
*Service Nginx actif (`systemctl status nginx`).*

![Pare-feu UFW](screenshots/ufw-status.png)
*Règles UFW : HTTP (Nginx) et SSH autorisés. Les ports 9090, 9100 et 3000 correspondent au projet de supervision hébergé sur la même VM.*

![Test avec curl](screenshots/curl-localhost.png)
*`curl http://localhost` renvoie bien la page HTML déployée.*

![Page dans le navigateur](screenshots/page-web-edge.png)
*Page accessible depuis le navigateur du PC Windows via l'adresse IP de la VM (ici `172.24.242.140`).*

## Résultat final

- Nginx actif et démarré automatiquement au boot
- Pare-feu UFW configuré (SSH et HTTP autorisés)
- Page HTML accessible depuis un autre poste via `http://<IP_DE_LA_VM>`

## Compétences acquises

- Administration Linux (Ubuntu Server 22.04)
- Configuration d'un serveur web (Nginx)
- Gestion des services avec systemd (`systemctl`)
- Sécurité de base avec un pare-feu (UFW)
- Virtualisation réseau (VirtualBox : modes NAT et Bridged)

## Pistes d'amélioration

- Passer en **HTTPS** avec un certificat auto-signé
- Définir explicitement la politique par défaut : `sudo ufw default deny incoming`
- Créer un *server block* dédié plutôt que modifier la page par défaut

## Auteure

**Fatma Benmaaouia** – étudiante en ingénierie de systèmes informatiques(Systèmes et Réseaux), ISI Kef, Université de Jendouba
GitHub : [benmaaouiafatma23-commits](https://github.com/benmaaouiafatma23-commits)
