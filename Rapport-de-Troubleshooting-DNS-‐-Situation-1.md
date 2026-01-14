# Rapport de Troubleshooting DNS - Situation 1

**Auteur(s) :** Emmanuel Narcisi  
**Date :** 26 novembre 2025  
**Usage des IAGs :** Aide lorsque mes commandes échouaient

---

## 1. Bug Report

### Description du système

Le réseau woodytoys.lab est composé de :
- **OS** : Linux (distribution non spécifiée)
- **Services DNS** : Bind9
- **Topologie** :
  - Routeur : 192.168.0.254 (connecté à Internet)
  - Switch central
  - Serveur DHCP : 192.168.0.1
  - Serveur Resolver DNS : 192.168.0.2 (Bind9)
  - Serveur SOA DNS : 192.168.0.3 (Bind9)
  - Serveur WWW : 192.168.0.4
  - Serveur Mail : 192.168.0.5
  - Clients : direction, atelier (configuration DHCP)
- **Réseau** : 192.168.0.0/24

![Topologie réseau](https://github.com/user-attachments/assets/3af2730f-046a-4211-b287-39b40a363ae9)

### Circonstances

Le directeur rapporte des problèmes de connexion Internet et d'accès aux services internes de l'entreprise. Les tests sont effectués depuis le poste client "direction" configuré en DHCP.

### Bug observé

**Résultat attendu :**
- Le client devrait pouvoir résoudre les noms de domaine internes (*.woodytoys.lab) et externes
- Le client devrait pouvoir accéder aux services internes (www.woodytoys.lab, mail.woodytoys.lab, etc.)

**Résultat obtenu :**
-  Connectivité IP vers Internet fonctionne (`ping 8.8.8.8`)
-  Résolution DNS externe fonctionne (`ping www.google.com`)
-  Résolution DNS interne échoue (`ping www.woodytoys.lab` → "Nom ou service inconnu")
-  Requête DNS directe retourne "NXDOMAIN" pour les domaines internes

---

## 2. Collecte des symptômes

### 2.1 Outil : `ping`

**Machine :** Client "direction"  
**Commandes exécutées :**
```bash
ping 8.8.8.8
ping www.google.com
ping www.woodytoys.lab
```

**Output attendu :**
- `ping 8.8.8.8` : réponses ICMP (connectivité IP de base)
- `ping www.google.com` : résolution DNS + réponses ICMP
- `ping www.woodytoys.lab` : résolution DNS + réponses ICMP vers 192.168.0.4

**Output obtenu :**

![Tests ping initiaux](https://github.com/user-attachments/assets/ac1b94fc-eb1a-4bc2-9ead-1d8d180234d2)

**Déductions :**
-  La connectivité IP de base fonctionne (couche 3 OK)
-  La résolution DNS externe fonctionne
-  La résolution DNS interne ne fonctionne pas
- **Hypothèse préliminaire :** Le problème est spécifique au DNS interne

### 2.2 Outil : `nslookup`

**Machine :** Client "direction"  
**Commande exécutée :**
```bash
nslookup www.woodytoys.lab
```

**Output attendu :**
```
Server:     192.168.0.2
Address:    192.168.0.2#53

Name:   www.woodytoys.lab
Address: 192.168.0.4
```

**Output obtenu :**
```
** server can't find www.woodytoys.lab: NXDOMAIN
```

**Déductions :**
- Le serveur DNS ne trouve pas l'enregistrement demandé
- Le problème pourrait être :
  - Le resolver ne contacte pas le SOA
  - Le SOA n'est pas démarré
  - Configuration incorrecte

### 2.3 Outil : `cat` (fichiers système)

**Machine :** Client "direction"  
**Commande exécutée :**
```bash
cat /etc/resolv.conf
```

**Output attendu :**
```
nameserver 192.168.0.2
search woodytoys.lab
```

**Output obtenu :**

![Configuration resolv.conf](https://github.com/user-attachments/assets/ce984921-ce68-4dfb-a532-6e01289fa1f4)

**Déductions :**
-  Le client est configuré pour utiliser le resolver (192.168.0.2)
-  Le domaine de recherche est correct (woodytoys.lab)
- Le client utilise systemd-resolved (127.0.0.53) comme cache local
- **La configuration client est correcte**

### 2.4 Outil : `ping` + `nslookup` (test direct du resolver)

**Machine :** Client "direction"  
**Commandes exécutées :**
```bash
ping 192.168.0.2
nslookup www.woodytoys.lab 192.168.0.2
```

**Output attendu :**
- `ping 192.168.0.2` : réponses ICMP
- `nslookup` : résolution correcte du nom

**Output obtenu :**

![Test du resolver](https://github.com/user-attachments/assets/afbab23a-a600-4add-b484-0ffdae18bd91)

**Déductions :**
-  Le resolver est joignable au niveau réseau
-  Le service DNS refuse les connexions (port 53)
- **Hypothèse :** Le service named n'est pas démarré OU refuse les connexions du client

### 2.5 Outil : `ps` (vérification des processus)

**Machine :** Serveur Resolver (192.168.0.2)  
**Commande exécutée :**
```bash
ps aux | grep named
```

**Output attendu :**
```
bind      1234  ... /usr/sbin/named -u bind
```

**Output obtenu :**

![Processus named sur resolver](https://github.com/user-attachments/assets/c81b98b9-c211-4c95-b87b-729a08bd7778)

**Déductions :**
-  Le service named n'est PAS en cours d'exécution sur le resolver
- **Premier problème identifié :** Le service DNS doit être démarré

### 2.6 Outil : `cat` (fichiers de configuration)

**Machine :** Serveur Resolver (192.168.0.2)  
**Commande exécutée :**
```bash
cat /etc/bind/named.conf
```

**Output attendu :**
```
allow-recursion {
    192.168.0.0/24;
    127.0.0.1/32;
};
```

**Output obtenu :**

![Configuration named.conf partie 1](https://github.com/user-attachments/assets/d57e237b-735e-4b62-afdc-665a8728aced)

![Configuration named.conf partie 2](https://github.com/user-attachments/assets/3699d093-1a65-43b0-a0ec-37e4c3a2e322)

**Déductions :**
-  **ERREUR CRITIQUE IDENTIFIÉE** : `allow-recursion { 192.168.1.0/24; ... };`
- Le resolver accepte uniquement les requêtes du réseau 192.168.1.0/24
- Les clients sont sur le réseau 192.168.0.0/24
- **Même si le service démarre, il refusera les requêtes des clients**

### 2.7 Outil : `cat` (vérification DHCP)

**Machine :** Serveur DHCP (192.168.0.1)  
**Commande exécutée :**
```bash
cat /etc/dhcp/dhcpd.conf
ps aux | grep dhcpd
```

**Output attendu :**
```
subnet 192.168.0.0 netmask 255.255.255.0 {
    option domain-name-servers 192.168.0.2;
    option domain-name "woodytoys.lab";
    ...
}
```

**Output obtenu :**

![Configuration DHCP](https://github.com/user-attachments/assets/e2826e91-b683-4832-8871-ffcc960dadcb)

**Déductions :**
-  La configuration DHCP est correcte
-  Le service DHCP est actif
- **Le DHCP distribue les bonnes informations DNS aux clients**

### 2.8 Outil : `ps` (vérification SOA)

**Machine :** Serveur SOA (192.168.0.3)  
**Commande exécutée :**
```bash
ps aux | grep named
```

**Output attendu :**
```
bind      1234  ... /usr/sbin/named -u bind
```

**Output obtenu :**
(Aucun processus named visible)

**Déductions :**
-  Le service named n'est PAS en cours d'exécution sur le SOA
- **Deuxième problème identifié :** Le SOA doit également être démarré

---

## 3. Identification et description du problème

### Synthèse des indices récoltés

1. **Connectivité réseau** :  Le client peut joindre tous les serveurs (ping OK)
2. **Configuration client** :  Le client est correctement configuré (DNS: 192.168.0.2, domaine: woodytoys.lab)
3. **Configuration DHCP** :  Le serveur DHCP distribue les bonnes informations
4. **Service DNS Resolver** :  Le service named n'est pas démarré
5. **Configuration Resolver** :  La directive `allow-recursion` autorise le mauvais réseau (192.168.1.0/24 au lieu de 192.168.0.0/24)
6. **Service DNS SOA** :  Le service named n'est pas démarré

### Hypothèse expliquant le bug

**Problème principal identifié :**

Le serveur DNS resolver (192.168.0.2) présente deux problèmes critiques :

1. **Service non démarré** : Le service `named` n'est pas en cours d'exécution, ce qui explique pourquoi le port 53 refuse les connexions.

2. **Configuration erronée** : La directive `allow-recursion` dans `/etc/bind/named.conf` autorise uniquement le réseau **192.168.1.0/24**, alors que les clients sont sur le réseau **192.168.0.0/24**.

**Lien entre les indices et l'hypothèse :**
- Le "connection refused" sur le port 53 → service named non démarré
- L'absence de processus `named` dans `ps aux` → confirme que le service est arrêté
- La directive `allow-recursion { 192.168.1.0/24; }` → même une fois démarré, le service refusera les requêtes des clients 192.168.0.x

**Problème secondaire :**

Le serveur SOA (192.168.0.3) n'a pas le service `named` démarré, ce qui empêche le resolver de transférer les requêtes pour le domaine woodytoys.lab.

### Vérification dans les fichiers de configuration

La vérification du fichier `/etc/bind/named.conf` sur le resolver confirme l'erreur :

```bash
allow-recursion {
    192.168.1.0/24;  # ← MAUVAIS RÉSEAU
    127.0.0.1/32;
};
```

Le réseau correct devrait être **192.168.0.0/24**.

---

## 4. Proposition de solution

### Changements effectués

#### 4.1 Correction de la configuration du Resolver

**Fichier modifié :** `/etc/bind/named.conf` sur le serveur 192.168.0.2

**Modification effectuée :**
```bash
# AVANT (incorrect)
allow-recursion {
    192.168.1.0/24;
    127.0.0.1/32;
};

# APRÈS (correct)
allow-recursion {
    192.168.0.0/24;
    127.0.0.1/32;
};
```

**Commande utilisée :**
```bash
nano /etc/bind/named.conf
```

#### 4.2 Démarrage du service DNS sur le Resolver

**Commande exécutée :**
```bash
named -g
```

**Résultat :**
- Le service démarre correctement
- Écoute sur `eth0, 192.168.0.2#53`
- Zones chargées avec succès

#### 4.3 Démarrage du service DNS sur le SOA

**Commande exécutée sur le serveur 192.168.0.3 :**
```bash
named -g
```

**Résultat :**
- Le service démarre correctement
- Écoute sur `eth0, 192.168.0.3#53`
- Zone `woodytoys.lab` chargée (serial 2024111501)

### Validation de la résolution

#### Commandes de validation

```bash
# Test 1 : Résolution DNS externe via resolver
nslookup www.google.com 192.168.0.2
ping www.google.com

# Test 2 : Résolution DNS interne direct sur SOA
nslookup www.woodytoys.lab 192.168.0.3

# Test 3 : Résolution DNS interne via resolver
nslookup mail.woodytoys.lab 192.168.0.2
ping mail.woodytoys.lab
```

#### Preuve de résolution

**Résultats obtenus :**

-  **Résolution DNS externe via resolver** : OK  
-  **Résolution DNS interne direct sur SOA** : OK (www.woodytoys.lab → 192.168.0.4)  
-  **Résolution DNS interne via resolver** : OK (mail.woodytoys.lab → 192.168.0.5)  
-  **Ping vers mail.woodytoys.lab** : OK (réponses ICMP depuis 192.168.0.5)

**Conclusion :** Le bug est résolu. Les clients peuvent maintenant résoudre les noms de domaine internes et accéder aux services de l'entreprise.

---

## Annexe : Commandes utiles pour le troubleshooting DNS

```bash
# Vérifier le statut d'un service DNS
ps aux | grep named
systemctl status named

# Tester la connectivité réseau
ping <IP>

# Tester la résolution DNS
nslookup <nom> <serveur_dns>
dig @<serveur_dns> <nom>

# Démarrer named en mode debug
named -g

# Vérifier la configuration
named-checkconf /etc/bind/named.conf
named-checkzone woodytoys.lab /etc/bind/woodytoys.lab

# Vérifier les logs système
tail -f /var/log/syslog | grep named
journalctl -u named -f

# Tester avec netstat
netstat -tulpn | grep :53
```