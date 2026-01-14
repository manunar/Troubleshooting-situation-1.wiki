# Rapport de Troubleshooting - Situation 1

**Auteur :** Emmanuel Narcisi  
**Date :** 14 janvier 2025
## Problème d'envoi d'emails

---

## 1. Description du problème

### Énoncé du labo

<img width="1507" height="634" alt="image" src="https://github.com/user-attachments/assets/e2163cc7-5e8a-45a9-bab4-f6079a5c6f15" />
 Énoncé du labo - Exercices de troubleshooting Mail



### Topologie réseau
<img width="1568" height="765" alt="image" src="https://github.com/user-attachments/assets/6dd668f1-d219-478a-b475-6b883fb05966" /> Topologie réseau woodytoys.lab



### Symptômes observés

**Symptôme principal :** Les employés peuvent consulter leurs emails via mutt (réception fonctionnelle), mais ne peuvent pas en envoyer.

**Manifestation technique :**
- Lors de la tentative d'envoi d'email, l'erreur suivante apparaît :
  ```
  Error sending message, child exited 127 (Exec error)
  ```
- La réception d'emails via Dovecot fonctionne correctement

**Infrastructure concernée :**
- **Serveur mail :** 192.168.0.5
- **Clients :** directeur (192.168.0.10), atelier (DHCP)
- **Services :** Postfix (SMTP pour l'envoi), Dovecot (IMAP pour la réception)
- **Réseau :** 192.168.0.0/24

---

## 2. Démarche de diagnostic

### Étape 1 : Vérification des services de base

**Action :** Démarrage et vérification des services essentiels

Sur le serveur DNS (192.168.0.2) :
```bash
named
```

Sur le serveur DHCP (192.168.0.1) :
```bash
dhcpd
```

Sur le serveur mail (192.168.0.5) :
```bash
postfix start
dovecot
```

<img width="1147" height="681" alt="image" src="https://github.com/user-attachments/assets/18de449a-5a69-4f27-b19e-628930769090" /> Démarrage des services mail



**Résultat :** Tous les services démarrent correctement, pas d'erreur critique visible.

---

### Étape 2 : Test d'envoi depuis le client

**Configuration initiale de mutt :**
Création du fichier de configuration `~/.muttrc` sur le client directeur :
```bash
nano ~/.muttrc
```

Configuration :
```
set smtp_url = "smtp://192.168.0.5:25"
set from = "root@woodytoys.lab"
set realname = "Root Directeur"
```

**Tentative d'envoi :**
```bash
export EDITOR=nano
mutt
```

<img width="850" height="662" alt="image" src="https://github.com/user-attachments/assets/5bf8ba32-a82c-4fc2-96f0-280a2058692f" /> Erreur SMTP lors de l'envoi


**Observation :** L'erreur évolue d'une erreur 127 vers une erreur SMTP 502, ce qui indique que la connexion au serveur SMTP fonctionne, mais qu'une commande est rejetée.

---

### Étape 3 : Analyse des logs du serveur mail

**Commande d'analyse :**
```bash
tail -20 /var/log/postfix.log
```

**Logs observés :**
```
Jan 14 22:20:20 mail postfix/smtpd[885]: connect from unknown[192.168.0.10]
Jan 14 22:20:20 mail postfix/smtpd[885]: lost connection after STARTTLS from unknown[192.168.0.10]
Jan 14 22:20:20 mail postfix/smtpd[885]: disconnect from unknown[192.168.0.10] ehlo=1 starttls=0/1 commands=1/2
```

**Analyse :** Le client tente d'utiliser STARTTLS (chiffrement SSL/TLS), mais le serveur mail n'est pas configuré avec des certificats SSL, ce qui cause l'échec de la connexion.

---

### Étape 4 : Examen de la configuration Postfix

**Commande :**
```bash
nano /etc/postfix/main.cf
```

<img width="829" height="579" alt="image" src="https://github.com/user-attachments/assets/107a1f0d-8cdb-45e9-a582-0313ae13f15d" /> Configuration Postfix erronée



**ERREUR IDENTIFIÉE :**
```
mynetworks = 182.168.0.0/24 127.0.0.0/8 [::1]/128
```

Le réseau autorisé est configuré comme **182.168.0.0/24** au lieu de **192.168.0.0/24**.

**Explication :** Cette erreur de typo empêche les clients du réseau 192.168.0.0/24 de relayer leurs emails via le serveur SMTP, car Postfix n'autorise que les connexions depuis le réseau 182.168.0.0/24 (qui n'existe pas dans cette topologie).

---

## 3. Solution appliquée

### Correction 1 : Configuration Postfix sur le serveur mail

**Sur le serveur mail (192.168.0.5) :**

Édition du fichier de configuration :
```bash
nano /etc/postfix/main.cf
```

**Correction de la ligne mynetworks :**
```
AVANT (incorrect) :
mynetworks = 182.168.0.0/24 127.0.0.0/8 [::1]/128

APRÈS (correct) :
mynetworks = 192.168.0.0/24 127.0.0.0/8 [::1]/128
```

**Rechargement de la configuration :**
```bash
postfix reload
```

---

### Correction 2 : Configuration mutt sur le client

**Sur le client directeur :**

Modification du fichier `~/.muttrc` pour désactiver SSL/TLS (car le serveur n'a pas de certificats) :
```bash
nano ~/.muttrc
```

**Configuration finale :**
```
set smtp_url = "smtp://192.168.0.5:25"
set from = "root@woodytoys.lab"
set realname = "Root Directeur"
set ssl_starttls = no
set ssl_force_tls = no
```

Les paramètres `ssl_starttls = no` et `ssl_force_tls = no` forcent mutt à utiliser SMTP sans chiffrement, évitant ainsi l'erreur STARTTLS.

---

## 4. Vérification et validation

### Test d'envoi d'email

**Commande :**
```bash
mutt
```

<img width="838" height="616" alt="image" src="https://github.com/user-attachments/assets/9d91ee12-660d-4565-8bac-fb3c531108ac" /> Envoi réussi

*Capture montrant "Mail sent." - succès de l'envoi*

**Résultat : "Mail sent." - L'email a été envoyé avec succès !

---

### Capture réseau Wireshark

**Méthode :** Capture du trafic SMTP via GNS3 (clic droit sur le lien réseau → Start capture)

**Filtre appliqué :** `smtp` ou `tcp.port == 25`

<img width="1568" height="692" alt="image" src="https://github.com/user-attachments/assets/c107b59c-5667-4046-8187-d62de81e69d1" /> Capture Wireshark de la transaction SMTP



**Analyse de la conversation SMTP :**

1. **220** mail.woodytoys.lab ESMTP Postfix → Bannière d'accueil du serveur
2. **HELO directeur** → Le client se présente
3. **250** mail.woodytoys.lab → Le serveur accepte
4. **MAIL FROM:**<[root@woodytoys.lab](mailto:root@woodytoys.lab)> → Déclaration de l'expéditeur
5. **250 2.1.0 Ok** → Serveur accepte l'expéditeur
6. **RCPT TO:**<[toto@woodytoys.lab](mailto:toto@woodytoys.lab)> → Déclaration du destinataire
7. **250 2.1.5 Ok** → Serveur accepte le destinataire
8. **DATA** → Début de la transmission du contenu
9. **354** End data with <CR><LF>.<CR><LF> → Serveur attend le contenu
10. Transmission du message (headers + body)
11. **250 2.0.0 Ok: queued as 41671AB539** → Message accepté et mis en file d'attente
12. **QUIT** → Demande de fermeture
13. **221 2.0.0 Bye** → Fermeture de la connexion

**Observation :** La transaction SMTP s'est déroulée sans erreur, confirmant que le problème est résolu.

---

## 5. Conclusion

### Cause racine du problème

**Erreur de configuration dans Postfix** : Le paramètre `mynetworks` dans `/etc/postfix/main.cf` contenait une erreur de typo (182.168.0.0/24 au lieu de 192.168.0.0/24), empêchant les clients du réseau légitime (192.168.0.0/24) de relayer leurs emails via le serveur SMTP.

**Problème secondaire** : Tentative d'utilisation de STARTTLS par mutt alors que le serveur n'est pas configuré avec des certificats SSL.

### Solutions mises en œuvre

1. **Correction du paramètre `mynetworks`** dans `/etc/postfix/main.cf` pour autoriser le réseau 192.168.0.0/24
2. **Configuration de mutt** pour désactiver SSL/TLS (`ssl_starttls = no` et `ssl_force_tls = no`)
3. **Rechargement de Postfix** pour appliquer les modifications

### Résultat final

PROBLÈME RÉSOLU

- Les utilisateurs peuvent désormais envoyer et recevoir des emails sans erreur
- La transaction SMTP fonctionne correctement comme confirmé par la capture Wireshark
- Aucune régression observée sur la réception d'emails (Dovecot)

### Recommandations

Pour éviter ce type de problème à l'avenir :
1. **Vérifier systématiquement les adresses réseau** lors de la configuration de services sensibles comme Postfix
2. **Tester l'envoi et la réception** après chaque modification de configuration
3. **Consulter les logs** régulièrement pour détecter les anomalies (`/var/log/postfix.log`)
4. **Documenter les configurations** pour faciliter le troubleshooting

---

## 6. Outils et méthodologie utilisés

### Outils techniques
- **GNS3** : Virtualisation du réseau et simulation de l'infrastructure
- **Postfix** : Serveur SMTP pour l'envoi d'emails
- **Dovecot** : Serveur IMAP pour la réception d'emails
- **mutt** : Client email en ligne de commande
- **Wireshark** : Capture et analyse du trafic réseau SMTP
- **nano** : Éditeur de texte pour modifier les configurations
- **tail** : Analyse des logs système en temps réel

### Méthodologie de troubleshooting
1. **Identification du symptôme** : Constat de l'impossibilité d'envoyer des emails
2. **Tests de base** : Vérification du démarrage des services
3. **Reproduction du problème** : Tentative d'envoi contrôlée
4. **Analyse des logs** : Examen des traces système pour identifier la cause
5. **Inspection de la configuration** : Recherche d'erreurs dans les fichiers de config
6. **Application de la correction** : Modification de la configuration erronée
7. **Validation** : Test fonctionnel et capture réseau pour confirmer la résolution

### Utilisation de l'IA
- Assistance pour le débogage de commandes qui ne s'exécutaient pas correctement
- Aide à la compréhension de certains messages d'erreur

---

**Date du troubleshooting :** 14 janvier 2025  
