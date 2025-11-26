# Rapport de Troubleshooting DNS - Situation 1

**Nom:** Emmanuel Narcisi  
**Matricule:** HE202422
**Date de publication:** 26 novembre 2025  
**Exercice:** Situation 1  

---

## 1. Contexte et topologie réseau

### Description du réseau
Le réseau woodytoys.lab est composé de :
- Un routeur (192.168.0.254) connecté à Internet
- Un switch central
- Serveurs :
  - DHCP (192.168.0.1)
  - Resolver DNS (192.168.0.2)
  - SOA DNS (192.168.0.3)
  - WWW, Mail, etc.
- Clients : direction, atelier (configuration DHCP)

**[<img width="944" height="645" alt="image" src="https://github.com/user-attachments/assets/3af2730f-046a-4211-b287-39b40a363ae9" />]**

---

## 2. Symptômes initiaux

### Plainte utilisateur
Le directeur se plaint de problèmes de connexion Internet et d'accès aux services de l'entreprise.

### Tests préliminaires effectués sur le client "direction"
```bash
ping 8.8.8.8
ping www.google.com
ping www.woodytoys.lab
nslookup www.woodytoys.lab
cat /etc/resolv.conf
```

**[<img width="792" height="486" alt="image" src="https://github.com/user-attachments/assets/ac1b94fc-eb1a-4bc2-9ead-1d8d180234d2" />]**


### Observations
-  Connectivité IP basique : `ping 8.8.8.8` fonctionne
-  Résolution DNS externe : `ping www.google.com` fonctionne
-  Résolution DNS interne : `ping www.woodytoys.lab` échoue avec "Nom ou service inconnu"
-  `nslookup www.woodytoys.lab` retourne "NXDOMAIN"

---

## 3. Méthodologie de diagnostic

### 3.1 Vérification de la configuration réseau du client
```bash
cat /etc/resolv.conf
ip addr show
```

**[<img width="820" height="576" alt="image" src="https://github.com/user-attachments/assets/ce984921-ce68-4dfb-a532-6e01289fa1f4" />]**

**Observations :**
- Client utilise 127.0.0.53 (systemd-resolved) comme DNS local
- DNS configuré : `nameserver 192.168.0.2`
- Domaine de recherche : `search woodytoys.lab`

### 3.2 Test direct du serveur DNS Resolver
```bash
ping 192.168.0.2
nslookup www.woodytoys.lab 192.168.0.2
```

**[<img width="832" height="593" alt="image" src="https://github.com/user-attachments/assets/afbab23a-a600-4add-b484-0ffdae18bd91" />]**

**Résultat :** 
-  Connectivité réseau : `ping 192.168.0.2` fonctionne
-  Service DNS : "connection refused" sur le port 53

**Conclusion partielle :** Le serveur resolver est joignable mais le service DNS ne répond pas ou refuse les connexions.

---

## 4. Investigation du serveur Resolver (192.168.0.2)

### 4.1 Vérification du service named
```bash
ps aux | grep named
ip addr show
```

**[<img width="831" height="123" alt="image" src="https://github.com/user-attachments/assets/c81b98b9-c211-4c95-b87b-729a08bd7778" />]**

**Observation :** Le service named n'était pas démarré sur le resolver.

### 4.2 Vérification de la configuration
```bash
cat /etc/bind/named.conf
```

**[<img width="819" height="514" alt="image" src="https://github.com/user-attachments/assets/d57e237b-735e-4b62-afdc-665a8728aced" />]**
**[<img width="823" height="487" alt="image" src="https://github.com/user-attachments/assets/3699d093-1a65-43b0-a0ec-37e4c3a2e322" />]**

**Analyse de la configuration :**
```bash
options {
    directory "/var/cache/bind";
    allow-recursion {
        192.168.1.0/24;  ←  ERREUR IDENTIFIÉE !
        127.0.0.1/32;
    };
    listen-on { any; };
    listen-on-v6 { none; };
    pid-file "/var/run/named/named.pid";
    allow-transfer { none; };
    dnssec-validation no;
};

zone "woodytoys.lab" IN {
    type forward;
    forwarders{192.168.0.3;};
};
```

### 4.3 Identification de la cause racine

**PROBLÈME IDENTIFIÉ :**
La directive `allow-recursion` autorise uniquement le réseau **192.168.1.0/24**, alors que les clients sont sur le réseau **192.168.0.0/24**.

**Impact :** Le serveur resolver refuse toutes les requêtes DNS provenant des clients du réseau 192.168.0.0/24.

---

## 5. Vérification du serveur DHCP

Bien que le problème DNS soit identifié, nous avons vérifié que le serveur DHCP fournit bien la bonne configuration aux clients.
```bash
cat /etc/dhcp/dhcpd.conf
ps aux | grep dhcpd
```

**[<img width="1568" height="768" alt="image" src="https://github.com/user-attachments/assets/e2826e91-b683-4832-8871-ffcc960dadcb" />]**

**Observations :**
- Configuration DHCP correcte :
  - Réseau : 192.168.0.0/24
  - DNS server : 192.168.0.2 
  - Domaine : woodytoys.lab 
- Service DHCP en cours d'exécution 

---

## 6. Vérification du serveur SOA (192.168.0.3)

### 6.1 État initial
```bash
ps aux | grep named
ip addr show
```

**[SCREENSHOT 9 : Vérification que named ne tourne PAS sur le SOA]**

**Observation :** Le service named n'était pas démarré sur le serveur SOA.

### 6.2 Configuration du SOA
```bash
cat /etc/bind/named.conf
cat /etc/bind/woodytoys.lab
```


**Observations :**
- Configuration du SOA correcte
- Fichier de zone `woodytoys.lab` contient les bons enregistrements :
  - www → 192.168.0.4
  - mail → 192.168.0.5
  - etc.

---

## 7. Solution mise en œuvre

### 7.1 Correction de la configuration du Resolver

**Édition du fichier `/etc/bind/named.conf` sur le serveur resolver :**
```bash
nano /etc/bind/named.conf
```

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


### 7.2 Démarrage du service DNS sur le Resolver
```bash
named -g
```

**[SCREENSHOT 12 : Démarrage réussi de named sur le resolver]**

**Observations :**
- Named démarre correctement
- Écoute sur `eth0, 192.168.0.2#53`
- Zones chargées avec succès

### 7.3 Démarrage du service DNS sur le SOA
```bash
named -g
```


**Observations :**
- Named démarre correctement
- Écoute sur `eth0, 192.168.0.3#53`
- Zone `woodytoys.lab` chargée : serial 2024111501

---

## 8. Vérification de la solution

### 8.1 Tests depuis le client "direction"
```bash
# Test DNS externe
nslookup www.google.com 192.168.0.2
ping www.google.com

# Test DNS interne direct sur SOA
nslookup www.woodytoys.lab 192.168.0.3

# Test DNS interne via resolver
nslookup mail.woodytoys.lab 192.168.0.2
ping mail.woodytoys.lab
```


**Résultats :**
-  Résolution DNS externe via resolver : OK
-  Résolution DNS interne direct sur SOA : OK
-  Résolution DNS interne via resolver : OK
-  Ping vers mail.woodytoys.lab : OK (192.168.0.5)

---

## 9. Analyse et conclusion

### Cause racine du problème
Le serveur DNS resolver était configuré pour n'accepter les requêtes récursives que depuis le réseau **192.168.1.0/24**, alors que les clients étaient sur le réseau **192.168.0.0/24**.

### Impact
- Les clients ne pouvaient pas résoudre les noms de domaine internes (*.woodytoys.lab)
- Les clients pouvaient résoudre les noms externes car ils passaient par le DNS système (systemd-resolved) qui avait peut-être des forwarders configurés

### Solution appliquée
Correction de la directive `allow-recursion` dans `/etc/bind/named.conf` du serveur resolver pour autoriser le réseau correct : **192.168.0.0/24**

### Leçons apprises
1. Toujours vérifier que les services DNS sont bien démarrés avant de débugger la configuration
2. Vérifier que les directives `allow-recursion`, `allow-query` correspondent au réseau réel des clients
3. Utiliser une approche méthodique : tester d'abord la connectivité réseau, puis les services, puis les configurations
4. Distinguer les tests DNS directs (vers un serveur spécifique) des tests via la configuration système

### Points de vigilance
- Les erreurs "network unreachable" liées à IPv6 dans les logs ne sont pas critiques dans un environnement IPv4 uniquement
- Le cache DNS peut retenir des réponses NXDOMAIN : il peut être nécessaire de redémarrer les services DNS ou vider les caches après correction

---

## 10. Commandes utiles pour le troubleshooting DNS
```bash
# Vérifier le statut d'un service DNS
ps aux | grep named

# Tester la connectivité réseau
ping <IP>

# Tester la résolution DNS
nslookup <nom> <serveur_dns>

# Démarrer named en mode debug
named -g

# Vérifier la configuration
named-checkconf /etc/bind/named.conf
named-checkzone woodytoys.lab /etc/bind/woodytoys.lab

# Vérifier les logs système
tail -f /var/log/syslog | grep named
```

---

**Fin du rapport**
