# TP-DHCP-IPv4-README.md
# TP DHCP IPv4 – Attribution automatique d’adresses

## Objectif

Configurer un serveur DHCP sur un routeur Cisco afin d’attribuer automatiquement des adresses IPv4 aux postes clients.

## Contexte

Dans un réseau, configurer manuellement chaque poste peut être long et source d’erreurs.  
Le protocole DHCP permet d’automatiser cette configuration.

Un serveur DHCP fournit automatiquement :

- une adresse IP ;
- un masque de sous-réseau ;
- une passerelle par défaut ;
- un serveur DNS.

## Configuration réalisée

Le routeur est configuré comme serveur DHCP pour le réseau local.

## Commandes principales

```bash
ip dhcp excluded-address 192.168.1.1 192.168.1.10

ip dhcp pool LAN
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 8.8.8.8
