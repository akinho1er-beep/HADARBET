# HADAR SUR ORACLE CLOUD — GRATUIT À VIE
### Guide pas à pas, langage simple — 28 octobre 2026

---

## CE QUE TU OBTIENS

Un **vrai serveur à toi**, allumé 24 h/24, sans limite de durée, sans facture.

| | Oracle Cloud Always Free | Render gratuit | Fly.io |
|---|---|---|---|
| Coût | **0, pour toujours** | 0 | 2,10 $/mois |
| Disque qui garde les données | ✅ **200 Go** | ❌ aucun | ✅ 1 Go |
| Mise en veille | ❌ jamais | ✅ tous les 15 min | non |
| Carte bancaire | vérification seulement, **aucun débit** | non demandée | refusée chez toi |
| Adresse | une IP publique à toi | sous-domaine Render | sous-domaine Fly |

**Le seul vrai prérequis :** une carte pour **vérifier ton identité**. Oracle prélève parfois 1 $ puis le rembourse. Tant que tu restes dans les limites gratuites, tu n'es jamais débité.

---

## ⚠️ TROIS CHOSES À SAVOIR AVANT DE COMMENCER

1. **La région se choisit une fois pour toutes** et ne change plus. Choisis **France (Marseille)** ou **Allemagne (Francfort)**.
2. **« Out of host capacity »** : il arrive qu'Oracle n'ait plus de place sur les serveurs ARM gratuits. Ce n'est pas grave — l'étape 3 te donne la solution de repli.
3. **1xBet et les adresses de datacenter** : les résultats (Telegram) fonctionneront toujours. Les **Rencontres à venir** (1xBet) sont à vérifier après installation — l'étape 8 le teste en une commande.

---

## ÉTAPE 0 — Préparer ton PC (5 min)

Tu dois d'abord mettre les deux fichiers du programme sur GitHub, sinon le serveur installera une version incomplète.

1. Télécharge **`hadar-oracle.zip`** et extrais-le **dans** `C:\Users\HP\Desktop\HADAR_E`
   (tu dois voir apparaître `github-persist.js`, `server.js`, `install-oracle.sh`, `CONNEXION-ORACLE.ps1`)
2. Dans PowerShell :

```powershell
cd "$env:USERPROFILE\Desktop\HADAR_E"
New-Item -ItemType Directory -Force -Path scripts | Out-Null
Move-Item install-oracle.sh   scripts\ -Force
Move-Item CONNEXION-ORACLE.ps1 scripts\ -Force
git add server.js github-persist.js scripts\install-oracle.sh scripts\CONNEXION-ORACLE.ps1
git commit -m "Oracle Cloud : installation automatique + disque GitHub"
git push
```

**Résultat attendu :** `4 files changed` puis `main -> main`.
Si tu vois `nothing to commit` : c'est que les fichiers y étaient déjà, continue.

> Pourquoi ces fichiers ?
> - `github-persist.js` + le nouveau `server.js` : sauvegarde et restauration automatiques (utile sur Render, et filet de sécurité sur Oracle)
> - `install-oracle.sh` : le script d'installation que le serveur va exécuter
> - `CONNEXION-ORACLE.ps1` : l'outil qui se connecte au serveur depuis ton PC

---

## ÉTAPE 1 — Créer le compte (15 min)

1. Va sur **https://cloud.oracle.com/free** → **Start for free**
2. Renseigne :
   - **Pays** : Bénin
   - **Email** : le tien (utilise une adresse sérieuse, Gmail suffit)
   - **Nom** : ton vrai nom, identique à celui de la carte
3. **Home Region** : choisis **France (Marseille)** ou **Allemagne (Francfort)** — ⚠️ définitif
4. Vérification par carte : ta MasterCard peut être refusée ici aussi. **Si c'est le cas, dis-le-moi** : on passera par une autre carte ou une carte virtuelle. Oracle accepte en général les cartes de débit.
5. Validation par SMS.

**Résultat attendu :** tu arrives sur la console Oracle, en français si tu choisis la langue.

**Si la vérification carte échoue :**
- réessaie avec une autre carte (une carte de débit simple marche souvent mieux qu'une carte de crédit)
- écris à Oracle : ils débloquent parfois à la main
- en dernier recours, on reviendra sur **Render + disque GitHub** (guide `NE-PLUS-PERDRE-SES-DONNEES.md`), qui fonctionne déjà

---

## ÉTAPE 2 — Créer le serveur (10 min)

Dans le menu ☰ → **Compute** → **Instances** → **Create instance**

Renseigne exactement ceci :

| Champ | Valeur |
|---|---|
| **Name** | `hadar` |
| **Compartment** | celui proposé (ton nom) |
| **Image** | **Ubuntu** → version **22.04** ou **24.04** |
| **Shape** | voir ci-dessous ⬇ |
| **Primary VNIC → Assign a public IPv4 address** | **Oui** (coché) |

### Le choix de la forme (shape)

**Essaie d'abord l'ARM :**
- Clique **Change shape** → onglet **Ampere** → **VM.Standard.A1.Flex**
- Mets **2 OCPU** et **12 Go** de mémoire (ou 4 / 24 si Oracle te le propose : les deux sont gratuits selon les périodes)
- Les deux suffisent largement : HADAR utilise 95 Mo et un dixième de processeur

**Si Oracle répond « Out of host capacity » :**
- Change l'**Availability Domain** (il y en a trois) et réessaie
- Ou prends **AMD → VM.Standard.E2.1.Micro** (1 Go de mémoire). C'est plus petit, mais **HADAR y tourne très bien**.

### La clé SSH — IMPORTANT

Dans la section **Add SSH keys** :
- Choisis **Generate a key pair for me**
- Oracle te fait télécharger une **clé privée** (`.key`) — **c'est ta seule façon d'entrer dans le serveur**
- **Télécharge-la et garde-la.** Si tu la perds, tu perds l'accès au serveur.

Puis clique **Create**.

**Résultat attendu :** après 1 à 3 minutes, l'instance passe au vert avec l'état **Running**.

Note deux informations dans **Instance details** :
- **Public IP address** (exemple `130.61.12.34`)
- le nom du fichier de clé téléchargé (exemple `ssh-key-2026-10-28T10-12-33.key`)

---

## ÉTAPE 3 — Ouvrir le port 80 dans la console (3 min) — À NE PAS OUBLIER

Sans cette étape, ton navigateur affichera « impossible de se connecter », même si tout marche sur le serveur.

1. Sur la page de l'instance, clique sur le lien de ton **Subnet** (sous « Primary VNIC »)
2. Clique sur la **Security List** (celle nommée « Default Security List… »)
3. **Add Ingress Rules** → ajoute **une règle** :

| Champ | Valeur |
|---|---|
| **Stateless** | laisser décoché |
| **Source Type** | CIDR |
| **Source CIDR** | `0.0.0.0/0` |
| **IP Protocol** | TCP |
| **Destination Port Range** | `80,443` |
| **Description** | `HTTP/HTTPS HADAR` |

4. **Add Ingress Rules**

**Résultat attendu :** deux nouvelles lignes dans la liste (port 80 et 443).

---

## ÉTAPE 4 — Se connecter au serveur depuis ton PC (5 min)

Ouvre **PowerShell** et place-toi là où se trouve ta clé (souvent `Téléchargements`) :

```powershell
cd $env:USERPROFILE\Downloads
```

Ouvre un éditeur pour lire la clé (Oracle la livre parfois sans extension) :
```powershell
notepad ssh-key-2026-10-28T10-12-33.key
```
> Remplace le nom par le tien. Si Windows te dit qu'il ne trouve pas le fichier, tape `dir ssh-key*` pour voir le nom exact.

**Copie tout le contenu**, ferme le bloc-notes, puis crée un fichier propre :
```powershell
notepad cle_ssh.txt
```
Colle le contenu, **Ctrl+S**, ferme. (Ne pas ajouter d'espace ni de ligne vide au début.)

### Connexion

```powershell
ssh -i .\cle_ssh.txt ubuntu@"130.61.12.34"
```
> Remplace l'IP par la tienne.

**Première fois :** il demande `Are you sure you want to continue connecting?` → tape **yes** puis Entrée.

**Résultat attendu :** ton invite devient
```
ubuntu@hadar:~$
```

**Erreurs possibles :**

| Message | Remède |
|---|---|
| `Permission denied (publickey)` | Les droits du fichier sont trop ouverts → utilise le script de l'étape 5 qui corrige ça |
| `WARNING: UNPROTECTED PRIVATE KEY FILE` | Même cause : même solution |
| `Connection timed out` | L'instance n'est pas encore `Running`, ou l'IP est fausse |
| `No such file or directory` | `dir ssh-key*` pour trouver le vrai nom du fichier |

---

## ÉTAPE 5 — Installation automatique (une seule commande, 5 min)

Ferme la session SSH (tape `exit`), puis dans PowerShell :

```powershell
cd "$env:USERPROFILE\Desktop\HADAR_E"
.\scripts\CONNEXION-ORACLE.ps1 -Ip "130.61.12.34" -Cle "$env:USERPROFILE\Downloads\cle_ssh.txt" -Installer
```

> Remplace l'IP par la tienne. Si tu n'as pas ce script, copie-le depuis `hadar-disque-github.zip` ou demande-le-moi.

**Ce qu'il fait, dans l'ordre :**
1. corrige les droits de la clé (le problème n°1 sous Windows)
2. vérifie que le serveur répond
3. installe **Node.js 20**, récupère ton code depuis GitHub, installe les dépendances
4. crée un **service automatique** qui relance l'application si elle s'arrête
5. installe **Nginx** (le portail d'entrée) et ouvre les ports
6. **affiche ton mot de passe administrateur**

**Résultat attendu à la fin :**
```
============================================================
 TERMINÉ
============================================================
 Adresse        : http://130.61.12.34
 Utilisateur    : HADAR_ADMIN
 Mot de passe   : Xy7Qm2LpR9vT4kZn8WbC

 ⚠ NOTE CE MOT DE PASSE MAINTENANT.
```

📝 **Note ce mot de passe tout de suite.** Pour le revoir plus tard :
```powershell
ssh -i .\cle_ssh.txt ubuntu@130.61.12.34 "sudo grep ADMIN_PASS /etc/hadar.env"
```

---

## ÉTAPE 6 — Vérifier

Dans PowerShell, sur ton PC :

```powershell
$IP = "130.61.12.34"
Invoke-RestMethod "http://$IP/health"  | ConvertTo-Json
Invoke-RestMethod "http://$IP/status"  | ConvertTo-Json
```

**Résultat attendu :**
```
status : ok
derniereCollecte : 2026-...
counts : baccara 4187 · penalty18 3412 · penalty22 3490
         jeu21 4206 · fifa4x4 2765 · fifa3x3 1785     (≈ 19 845)
```

Puis ouvre dans ton navigateur :
```
http://130.61.12.34
```
Connecte-toi avec `HADAR_ADMIN` et le mot de passe, puis **Ctrl+Maj+R**.

**Si la page ne s'ouvre pas mais que `/health` répond en local sur le serveur :** c'est la règle de l'étape 3 qui manque (port 80 dans la console Oracle).

**Si `/health` ne répond pas du tout :**
```powershell
ssh -i .\cle_ssh.txt ubuntu@130.61.12.34 "sudo systemctl status hadar --no-pager; sudo journalctl -u hadar -n 40 --no-pager"
```
Envoie-moi le résultat.

---

## ÉTAPE 7 — Le service redémarre tout seul

Rien à faire : c'est déjà configuré.
- Si l'application plante → elle redémarre dans les 5 secondes
- Si le serveur redémarre → l'application repart au démarrage
- **Pas besoin de la commande de redémarrage quotidien** que je t'avais préparée : ça n'existe plus, c'est le rôle du service

Les commandes de surveillance, depuis ton PC :

```powershell
# État
ssh -i .\cle_ssh.txt ubuntu@130.61.12.34 "sudo systemctl status hadar --no-pager"

# Voir ce qui se passe en direct (Ctrl+C pour sortir)
ssh -i .\cle_ssh.txt ubuntu@130.61.12.34 "sudo journalctl -u hadar -f"

# Redémarrer
ssh -i .\cle_ssh.txt ubuntu@130.61.12.34 "sudo systemctl restart hadar"

# Mettre à jour avec ta dernière version GitHub
ssh -i .\cle_ssh.txt ubuntu@130.61.12.34 "cd /opt/hadar && sudo git pull && sudo npm install --omit=dev --omit=optional && sudo systemctl restart hadar"
```

---

## ÉTAPE 8 — LE TEST CRITIQUE : 1xBet

```powershell
$IP = "130.61.12.34"
Invoke-RestMethod "http://$IP/upcoming/fifa3x3" -TimeoutSec 40 | ConvertTo-Json -Depth 3
```

- **`blocked: false` avec des matchs** → ✅ parfait, ton serveur est complet
- **`blocked: true`** → 1xBet refuse l'adresse Oracle. Les **résultats** et tout le reste continuent de fonctionner ; seules les **Rencontres à venir** manquent. On peut alors mettre un proxy (variable `PROXY_URL`, déjà prévue dans le code) — dis-le-moi.
- **`fixtures: []`** → normal s'il n'y a pas de match à cette heure. Reteste l'après-midi avant de conclure.

---

## ÉTAPE 9 — Sauvegarder tes données (2 min par semaine)

Ton disque est persistant, mais une sauvegarde ne coûte rien. Depuis ton PC :

```powershell
$IP = "130.61.12.34"
ssh -i .\cle_ssh.txt ubuntu@$IP "sudo cp -r /opt/hadar/data /tmp/hadar-data && sudo tar czf /tmp/hadar-data.tar.gz -C /tmp hadar-data && sudo chmod 644 /tmp/hadar-data.tar.gz"
scp -i .\cle_ssh.txt ubuntu@${IP}:/tmp/hadar-data.tar.gz "$env:USERPROFILE\Desktop\hadar-sauvegarde-$(Get-Date -Format yyyy-MM-dd).tar.gz"
```

**Résultat attendu :** un fichier `.tar.gz` sur ton Bureau. C'est ta copie complète des 19 845 résultats.

---

## ÉTAPE 10 — Ton domaine, plus tard (facultatif)

Quand tu auras `tondomaine.com` :

1. Chez ton fournisseur de domaine, crée un enregistrement **A** : nom `@`, valeur = l'IP de ton serveur. Puis un **CNAME** : nom `www`, valeur `tondomaine.com`
2. Sur le serveur, installe le certificat HTTPS gratuit :
```powershell
ssh -i .\cle_ssh.txt ubuntu@130.61.12.34 "sudo apt-get install -y certbot python3-certbot-nginx && sudo certbot --nginx -d tondomaine.com -d www.tondomaine.com --agree-tos -m ton@email.com --non-interactive"
```
Certbot réécrit la configuration Nginx et renouvelle le certificat automatiquement.

**Résultat attendu :** `https://tondomaine.com` fonctionne.

---

## PROTÉGER TON SERVEUR GRATUIT (2 min, recommandé)

Oracle peut récupérer une machine gratuite jugée **inactive** (très peu de processeur utilisé pendant 7 jours). HADAR consomme peu : ajoute une petite activité quotidienne pour être tranquille.

```powershell
ssh -i .\cle_ssh.txt ubuntu@130.61.12.34 "echo '0 3 * * * timeout 120 yes > /dev/null' | sudo tee /etc/cron.d/hadar-activite && sudo chmod 644 /etc/cron.d/hadar-activite"
```

Et crée une **alerte budgétaire** dans la console Oracle : ☰ → **Billing & Cost Management** → **Budgets** → montant **1 $** → alerte par email. Tu seras prévenu bien avant toute facture.

---

## CE QUE TU VAS PAYER

Rien, si tu respectes les limites : **1 machine gratuite**, 200 Go de disque (tu en utiliseras 3,5), 10 To de trafic (tu en utiliseras moins de 5 Go).

**Si Oracle te facture un jour :** c'est que tu as créé une ressource hors « Always Free » (une deuxième machine ARM, par exemple). L'alerte budgétaire de la section précédente t'en prévient immédiatement.

---

## EN CAS DE PROBLÈME — TABLE DES REMÈDES

| Ce que tu vois | Cause | Remède |
|---|---|---|
| `Out of host capacity` | Plus de place sur les serveurs ARM | Change l'Availability Domain, ou prends **AMD Micro** |
| `Permission denied (publickey)` | Droits de la clé sous Windows | `.\scripts\CONNEXION-ORACLE.ps1 -Ip ... -Cle ...` (corrige seul) |
| Page blanche / « site inaccessible » | Port 80 fermé dans la console | Refais l'**étape 3** |
| `/health` répond en local mais pas de l'extérieur | Pare-feu interne | La commande d'installation ouvre `iptables` et `ufw` ; sinon : `sudo iptables -I INPUT 1 -p tcp --dport 80 -j ACCEPT` |
| `502 Bad Gateway` | L'application n'a pas démarré | `sudo journalctl -u hadar -n 40 --no-pager` |
| Compteurs à 2 ou 20 | Le code n'est pas la dernière version | Relance l'étape 5 (le script remet le code à jour) |
| Instance gratuite récupérée par Oracle | Machine jugée inactive | Recrée une instance (étape 2) et relance l'étape 5 ; tes données restent dans GitHub |
| Carte refusée à l'inscription | Vérification bancaire | Autre carte, carte virtuelle, ou retour à Render + disque GitHub |

---

## RÉCAPITULATIF

| Étape | Quoi | Durée |
|---|---|---|
| 1 | Créer le compte Oracle | 15 min |
| 2 | Créer le serveur (garder la clé SSH !) | 10 min |
| 3 | Ouvrir le port 80 dans la console | 3 min |
| 4 | Se connecter depuis PowerShell | 5 min |
| 5 | Lancer l'installation (1 commande) | 5 min |
| 6 | Vérifier `/health` et ouvrir le site | 3 min |
| 8 | Tester 1xBet | 2 min |

**Environ 45 minutes, une seule fois.** Après, tu as un serveur à toi, gratuit, qui ne s'endort jamais et qui ne perd jamais tes données.

> **Important :** ne supprime **pas** Render tout de suite. Garde-le en secours jusqu'à ce que `/status` sur Oracle affiche bien ~19 845 résultats et que les Rencontres s'affichent. Ensuite, tu pourras arrêter Render.
