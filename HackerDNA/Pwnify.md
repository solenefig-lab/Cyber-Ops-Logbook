# Write-Up : Pwnify

**Plateforme :** HackerDNA https://hackerdna.com/labs/pwnify-web-app-penetration-testing

**Catégorie :** Web Application Security – Command Injection – Credential Attacks – Linux Privilege Escalation

**Difficulté :** Difficile

**Tags :** `Web Application Security` `Mass Assignment` `Command Injection` `SQLite` `Password Cracking` `SSH` `Linux Privilege Escalation` `SUID` `Linux Capabilities`

---

## Scénario

Le laboratoire simule la compromission d'une application web de gestion musicale, suivie d'un pivot vers le système Linux hébergeant le service.

L'intérêt du laboratoire réside dans l'enchaînement de vulnérabilités applicatives, de problèmes de gestion des secrets et de mauvaises configurations système.

---

## Chaîne d'Attaque

`[Reconnaissance & Énumération]` ➔ `[Mass Assignment]` ➔ `[Accès Studio]` ➔ `[Command Injection]` ➔ `[Extraction SQLite]` ➔ `[Cracking & Réutilisation d'identifiants]` ➔ `[Connexion SSH]` ➔ 🚩 ➔ `[Configuration de service exposée]` ➔ `[Pivot vers transcoder]` ➔ `[SUID & Capabilities]` ➔ `[Escalade root]` ➔ 🚩

---

## Étape 1 — Reconnaissance & Énumération

La reconnaissance initiale permet d'identifier les services exposés sur la machine.

```bash
nmap -sV -sC $IP
```

Deux services principaux sont accessibles :

| Port | Service | Information observée |
|---|---|---|
| 22 | SSH | OpenSSH 9.2p1 Debian |
| 80 | HTTP | nginx 1.22.1 |

L'énumération de l'application web avec `ffuf` permet ensuite d'identifier plusieurs routes applicatives, notamment :

- `/api/me`
- `/api/playlist`
- `/api/profile`

Ces routes constituent des points d'entrée potentiels pour analyser les mécanismes d'authentification et de gestion des profils.

**Réflexe audit :** ne pas limiter l'analyse à la page d'accueil. L'énumération des routes API permet de découvrir des fonctionnalités qui ne sont pas nécessairement visibles dans l'interface utilisateur.

---

## Étape 2 — Mass Assignment & Contrôle d'accès

L'analyse de la gestion des profils révèle une vulnérabilité de type **Mass Assignment**.

L'application accepte une propriété supplémentaire dans les données envoyées lors de la mise à jour du profil : `is_artist`.

Contrairement au champ `role`, qui n'a pas produit le résultat attendu lors des tests, la modification de `is_artist` est effectivement prise en compte.

Cette manipulation permet d'obtenir l'accès à l'espace `/studio`.

La vulnérabilité résulte d'un contrôle insuffisant des propriétés modifiables par l'utilisateur : une donnée qui devrait relever d'une décision applicative côté serveur peut être modifiée directement depuis une requête client.

**Réflexe audit :** vérifier que les champs sensibles d'un objet métier ne peuvent pas être modifiés librement par l'utilisateur. Les autorisations doivent être contrôlées côté serveur, indépendamment des données transmises par le navigateur.

---

## Étape 3 — Injection de commandes dans le traitement audio

L'analyse de la fonctionnalité de traitement des fichiers audio conduit à examiner le code du service applicatif.

Le gestionnaire d'upload construit une commande système à partir de paramètres fournis par l'utilisateur, notamment le titre du fichier.

L'analyse du code met en évidence deux éléments déterminants :

- La construction d'une chaîne de commande intégrant directement une donnée utilisateur.
- L'exécution de cette commande avec `subprocess.run(..., shell=True)`.

Le champ `title` est interpolé dans une commande shell sans échappement adapté des caractères spéciaux.

Il devient alors possible de sortir du contexte prévu pour la valeur du titre et d'injecter une commande supplémentaire.

L'exploitation permet de faire exécuter des commandes système par le processus applicatif. La présence de résultats issus de ces commandes dans le journal de traitement confirme l'exécution côté serveur.

**Réflexe audit :** toute donnée utilisateur intégrée dans une commande système constitue un point de vigilance majeur. Il faut privilégier les API qui exécutent directement un programme avec une liste d'arguments, sans passer par un shell, et éviter toute concaténation de commandes à partir d'entrées non fiables.

---

## Étape 4 — Extraction des identifiants & Compromission SSH

L'exploitation de l'injection de commandes permet d'accéder à la base SQLite utilisée par l'application.

L'analyse de la base révèle notamment la présence de la table des utilisateurs et de leurs empreintes de mots de passe.

Le compte `djcarter` dispose d'un hash MD5 non salé.

L'analyse de ce hash permet de constater qu'il est récupérable rapidement à l'aide d'un outil de cracking et d'une wordlist adaptée.

Le mot de passe retrouvé est ensuite testé sur le service SSH. La réutilisation du même mot de passe entre l'application et le compte système permet d'obtenir une session SSH avec l'utilisateur `djcarter`.

Une fois connecté, le premier flag est accessible dans le répertoire personnel.

🚩 **Flag User**

Cette étape illustre l'effet cumulatif de plusieurs faiblesses : une injection de commandes permet d'accéder à la base, un stockage cryptographique insuffisant facilite la récupération du mot de passe, et sa réutilisation permet de compromettre un compte système.

**Réflexe audit :** contrôler les mécanismes de stockage des mots de passe, mais aussi leur réutilisation entre les environnements applicatifs et les comptes système.

---

## Étape 5 — Fichier de configuration & Pivot vers le compte de service

L'énumération des groupes et des permissions du compte `djcarter` révèle son appartenance au groupe `pwteam`.

Cette appartenance permet d'accéder à un fichier de configuration situé dans :

```text
/opt/pwnify/transcoder/config.ini
```

Le fichier contient notamment les paramètres de connexion du service `transcoder`, dont un mot de passe stocké en clair.

L'utilisation de ces identifiants permet de basculer vers le compte système `transcoder`.

```bash
su - transcoder
```

Le pivot est ainsi réalisé depuis un compte utilisateur compromis vers un compte technique associé au service de traitement audio.

**Réflexe audit :** les fichiers de configuration doivent être intégrés au périmètre de protection des secrets. Les droits de lecture doivent être limités aux seuls comptes et processus qui en ont besoin. Les mots de passe ne doivent pas être stockés en clair dans des fichiers accessibles à des utilisateurs non autorisés.

---

## Étape 6 — Escalade de privilèges Linux

L'énumération des permissions et des capacités Linux sous le compte `transcoder` permet d'identifier un binaire particulier :

```text
/usr/local/bin/pwnify-enc
```

Deux éléments sont importants :

- Le binaire dispose du bit SUID et appartient à `root`.
- Il possède également la capability `cap_setuid=ep`.

L'analyse des chaînes de caractères du binaire (`strings`) révèle une option permettant de spécifier un UID lors de l'exécution d'une commande.

_Note : La présence du SUID et de CAP_SETUID ne constitue pas, à elle seule, une preuve de vulnérabilité. Le risque provient ici de la fonctionnalité exposée par le binaire, qui permet à un utilisateur non privilégié de choisir l'UID utilisé pour lancer un processus._

Le fonctionnement du programme repose notamment sur l'utilisation de `setuid` puis `execvp`.

L'exploitation de cette fonctionnalité permet de lancer un shell avec l'UID 0.

```bash
/usr/local/bin/pwnify-enc --uid 0 /bin/sh
```

La vérification de l'identité confirme l'obtention de l'UID root :

```bash
id
```

Le GID reste celui du compte `transcoder` : l'obtention de l'UID 0 ne signifie donc pas que tous les attributs d'identité du processus sont devenus ceux de root.

Le dernier flag est alors accessible dans :

```text
/root/flag-root.txt
```

🚩 **Flag Root**

**Réflexe audit :** les binaires SUID et les capabilities Linux doivent faire l'objet d'un inventaire et d'une revue régulière. Leur combinaison peut créer des chemins d'escalade de privilèges particulièrement dangereux, notamment lorsque le programme expose une fonctionnalité permettant de modifier l'UID du processus.

---

## Analyse GRC — Recommandations

| Risque | CWE | Impact | Recommandation |
|---|---|---|---|
| Mass Assignment sur la gestion des profils | CWE-915 | Modification non autorisée de propriétés métier et accès à des fonctionnalités réservées | Définir explicitement les champs modifiables, appliquer les contrôles d'autorisation côté serveur et tester les API |
| Injection de commandes dans le traitement audio | CWE-78 | Exécution de commandes arbitraires avec les privilèges du processus applicatif | Supprimer l'utilisation de `shell=True` lorsque possible, utiliser des arguments séparés et valider strictement les entrées |
| Stockage des mots de passe avec MD5 non salé | CWE-916 | Récupération facilitée des mots de passe après extraction de la base | Utiliser un algorithme dédié au stockage des mots de passe, avec sel et paramètres de coût adaptés, comme Argon2id |
| Stockage d'un mot de passe de service en clair | CWE-256 | Compromission d'un compte technique en cas d'accès au fichier de configuration | Centraliser les secrets, restreindre les permissions et prévoir leur rotation |
| Réutilisation d'un mot de passe entre application et compte SSH | — | Pivot de la compromission applicative vers le système | Imposer des secrets distincts par service et par compte, et privilégier une authentification SSH par clé |
| Privilèges excessifs sur un binaire SUID et doté de capabilities | CWE-250 / CWE-269 | Élévation de privilèges jusqu'à root | Réduire les privilèges au strict nécessaire, supprimer les attributs SUID/capabilities inutiles et contrôler le code du binaire |

**Lecture GRC :** le risque ne provient pas d'une vulnérabilité isolée. Il résulte de la combinaison de faiblesses applicatives, de pratiques insuffisantes de gestion des secrets et de privilèges système trop étendus.

---

## Leçons Apprises

- **Une propriété métier peut devenir un vecteur d'élévation de privilèges :** le Mass Assignment rappelle que les données transmises par le client ne doivent jamais déterminer seules les droits accordés par l'application.

- **Une fonctionnalité métier peut devenir un point d'entrée système :** le traitement d'un fichier audio a permis de passer de l'application web à l'exécution de commandes sur le serveur.

- **La protection des mots de passe ne s'arrête pas à leur stockage :** un hash MD5 non salé et la réutilisation du mot de passe entre plusieurs services facilitent le pivot vers l'infrastructure.

- **Les secrets applicatifs doivent être protégés comme des actifs sensibles :** un fichier de configuration accessible à un compte non autorisé peut compromettre un compte technique.

- **Les privilèges Linux doivent être analysés dans leur ensemble :** le bit SUID, les capabilities et le comportement réel d'un binaire doivent être étudiés conjointement pour comprendre les possibilités d'escalade.

- **La sécurité doit être pensée en profondeur :** la compromission résulte ici de plusieurs contrôles insuffisants qui, combinés, permettent de progresser de l'application web jusqu'à root.

---

## License

Original analysis © Solène Figueiredo.

Licensed under **CC BY 4.0**.

Challenge names and any third-party intellectual property remain the property of their respective owners.