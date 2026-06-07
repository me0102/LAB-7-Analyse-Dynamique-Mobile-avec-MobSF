# LAB-7-Analyse-Dynamique-Mobile-avec-MobSF

> Examen du comportement en exécution de l'application Android intentionnellement vulnérable **DIVA** (Damn Insecure and Vulnerable App) à l'aide du **Mobile Security Framework (MobSF)** déployé via Docker.

---

## Objectifs pédagogiques

- Mettre en place un environnement d'analyse dynamique Android opérationnel avec MobSF
- Observer et interpréter le comportement d'une application au moment de son exécution
- Intercepter le trafic réseau et les journaux système en temps réel
- Évaluer la robustesse des configurations TLS/SSL
- Accéder aux composants exportés et identifier les failles d'authentification
- Produire un rapport structuré à l'issue de l'analyse dynamique

---

## Environnement requis

| Composant | Version | Fonction |
|---|---|---|
| Docker Desktop | Dernière stable | Hébergement du conteneur MobSF |
| Android Studio | Dernière stable | Création et gestion des émulateurs |
| ADB (Android Debug Bridge) | Dernière stable | Interface avec l'émulateur Android |
| MobSF | v4.5.0 | Plateforme centrale d'analyse |
| DIVA APK | 1.0 | Application cible délibérément vulnérable |

---

## Architecture de l'environnement de test

```
┌─────────────────────────────────────┐
│           Machine Windows           │
│                                     │
│  ┌─────────────┐  ADB TCP :5555    │
│  │  Émulateur  │◄──────────────┐   │
│  │ Android API │               │   │
│  │     27      │               │   │
│  └─────────────┘               │   │
│                                 │   │
│  ┌──────────────────────────┐   │   │
│  │   Conteneur Docker       │   │   │
│  │                          │   │   │
│  │  MobSF v4.5.0 :8000     │───┘   │
│  │  host.docker.internal    │       │
│  └──────────────────────────┘       │
└─────────────────────────────────────┘
```

Le conteneur Docker hébergeant MobSF communique avec l'émulateur Android via ADB en mode TCP sur le port 5555. L'interface web de MobSF est exposée sur le port 8000 de la machine hôte.

---

## Étape 1 — Récupération du dépôt MobSF

```powershell
git clone https://github.com/MobSF/Mobile-Security-Framework-MobSF.git
cd Mobile-Security-Framework-MobSF
```

> Résultat attendu : environ 22 000 objets clonés, soit approximativement 1,45 Go téléchargés.

---

## Étape 2 — Configuration et démarrage de l'émulateur AVD

### Création d'un AVD compatible

Dans **Android Studio → Device Manager → Create Virtual Device**, renseigner les paramètres suivants :

- Modèle matériel : `Pixel 4`
- Image système : `API 27, Google APIs, x86` — **impérativement sans Google Play Store**
- Nom de l'AVD : `Pixel_4_API_27`

### Lancement via le script fourni

```powershell
.\scripts\start_avd.ps1 -AVD_NAME Pixel_6_Pro -START_PORT 5554
```

> **Contrainte importante :** MobSF n'est compatible qu'avec des émulateurs fonctionnant sous API 30 ou inférieure, sans Google Play Store intégré. Les images API 31 et supérieures ne sont pas prises en charge pour l'analyse dynamique.

---

## Étape 3 — Déploiement de MobSF via Docker

### Téléchargement de l'image

```powershell
docker pull opensecurity/mobile-security-framework-mobsf:latest
```

### Démarrage du conteneur avec liaison à l'émulateur

```powershell
docker run -it --rm `
  -p 8000:8000 `
  -e MOBSF_ANALYZER_IDENTIFIER="host.docker.internal:5555" `
  --add-host=host.docker.internal:host-gateway `
  opensecurity/mobile-security-framework-mobsf:latest
```

La variable d'environnement `MOBSF_ANALYZER_IDENTIFIER` indique à MobSF l'adresse ADB de l'émulateur. L'option `--add-host` permet la résolution de `host.docker.internal` depuis l'intérieur du conteneur.

### Établissement de la connexion ADB

```powershell
# Basculer l'émulateur en mode TCP
& "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe" -s emulator-5554 tcpip 5555

# Identifier l'identifiant du conteneur en cours d'exécution
docker ps

# Initier la connexion ADB depuis le conteneur
docker exec -it <CONTAINER_ID> adb connect host.docker.internal:5555

# Confirmer la connexion
docker exec -it <CONTAINER_ID> adb devices
```

**Sortie attendue :**
```
List of devices attached
host.docker.internal:5555    device
```

---

## Étape 4 — Accès à l'interface MobSF

Ouvrir un navigateur et accéder à :
```
http://localhost:8000
```

**Identifiants par défaut :**
```
Identifiant : mobsf
Mot de passe : mobsf
```

> MobSF v4.5.0 démarre avec 2 cœurs CPU, 4 threads de traitement et 7,68 Go de RAM alloués.

---

## Étape 5 — Obtention et chargement de l'APK DIVA

### Téléchargement de l'APK

```powershell
Invoke-WebRequest `
  -Uri "https://github.com/0xArab/diva-apk-file/raw/main/DivaApplication.apk" `
  -OutFile "$env:USERPROFILE\Downloads\DivaApplication.apk"
```

### Caractéristiques de l'application cible

| Attribut | Valeur |
|---|---|
| Nom du fichier | DivaApplication.apk |
| Taille | 1,43 Mo |
| Identifiant de paquet | `jakhar.aseem.diva` |
| SDK cible | 23 |
| SDK minimum | 15 |
| Version | 1.0 |

### Chargement dans MobSF

Glisser-déposer le fichier `DivaApplication.apk` dans la zone d'accueil de l'interface, ou utiliser le bouton **Upload & Analyze**.

---

## Étape 6 — Analyse Statique puis Dynamique

### Résultats de l'analyse statique préliminaire

| Indicateur | Résultat | Évaluation |
|---|---|---|
| Score de sécurité | 36/100 | Critique |
| Traceurs détectés | 0/432 | Satisfaisant |
| Activities exportées | 2/17 | Modéré |
| Services exportés | 0/0 | Satisfaisant |
| Receivers exportés | 0/0 | Satisfaisant |
| Content Providers exportés | 1/1 | Critique |

### Déclenchement de l'analyse dynamique

Dans MobSF, depuis le scan DIVA, cliquer sur **Start Dynamic Analysis**.

MobSF procède automatiquement à l'initialisation suivante :
```
Setting up MobSF Dynamic Analysis environment...
Running HTTP(S) interception proxy.
Invoking MobSF agents.
Environment is ready for Dynamic Analysis.
```

L'environnement est opérationnel dès que ce message s'affiche. Le proxy d'interception est actif et les agents Frida sont injectés dans l'application cible.

---

## Étape 7 — Exploration et tests avancés

### Tableau de bord de l'analyseur dynamique

Une fois l'environnement initialisé, le tableau de bord expose les fonctionnalités suivantes :

| Fonction | Description | Usage |
|---|---|---|
| **Show Screen** | Miroir temps réel de l'écran de l'émulateur | Observation du comportement visuel de l'app |
| **Remove Root CA** | Suppression du certificat racine MobSF | Nettoyage de l'environnement en fin d'analyse |
| **Unset HTTP(S) Proxy** | Désactivation du proxy d'interception | Arrêt de la capture du trafic réseau |
| **TLS/SSL Security Tester** | Évaluation des configurations TLS/SSL | Détection de mauvaises pratiques de chiffrement |
| **Exported Activity Tester** | Test d'invocation des activités exportées | Vérification des accès non authentifiés |
| **Activity Tester** | Déclenchement manuel des activités | Observation du comportement de chaque écran |
| **Get Dependencies** | Inventaire des bibliothèques chargées | Identification des dépendances tierces |
| **Take a Screenshot** | Capture de l'écran courant | Documentation visuelle des vulnérabilités |
| **Logcat Stream** | Flux de journaux Android en direct | Détection des fuites de données en temps réel |
| **Generate Report** | Génération du rapport de synthèse | Consolidation de tous les résultats d'analyse |

### Scripts Frida actifs par défaut

MobSF injecte automatiquement plusieurs scripts Frida dès le démarrage de l'analyse dynamique :

```javascript
Java.perform(function() {
  // Utiliser send() pour les traces de journalisation
});
```

Les modules activés par défaut sont :
- Surveillance des appels d'API système
- Contournement du SSL Pinning
- Neutralisation de la détection de root
- Désactivation des vérifications de débogueur
- Interception du presse-papiers

---

### Résultats des tests TLS/SSL

MobSF exécute quatre catégories de tests TLS/SSL (durée totale approximative : 75 secondes) :

| Test | Objectif | Résultat DIVA |
|---|---|---|
| Détection de mauvaise configuration TLS | Repérage des connexions HTTPS contournant les erreurs de certificat | Passé |
| Vérification du certificate pinning | Contrôle de l'implémentation du pinning ou du Certificate Transparency | Passé |
| Tentative de bypass du pinning | Neutralisation du pinning via Frida | Passé |
| Détection du trafic non chiffré | Identification du trafic HTTP en clair | Passé |

> DIVA ne réalisant pas de connexions réseau complexes, elle passe l'ensemble des tests TLS. Ses faiblesses sont concentrées sur les couches locales : gestion du stockage, journalisation non sécurisée et injections SQL.

---

### Logcat Stream — Données exposées en temps réel

Le flux Logcat révèle les interactions sensibles de l'application au moment de son exécution :

```
ActivityManager: START jakhar.aseem.diva/.APICreds Activity
ActivityManager: START jakhar.aseem.diva/.APICreds2Activity
PackageManager: Running dexopt on jakhar.aseem.diva
```

Parmi les informations observables via le flux de journaux :
- Identifiants de connexion transmis en clair dans les logs
- Requêtes SQL exposées en texte brut
- Jetons d'API codés en dur, visibles à l'exécution

---

### Contenu du rapport dynamique final

Le rapport généré via **Generate Report** consolide l'ensemble des données collectées :

- **HTTP(S) Traffic** — Inventaire du trafic réseau intercepté pendant l'analyse
- **Logcat Logs** — Journal complet des événements Android
- **Dumpsys Logs** — Instantané de l'état du système au moment de l'analyse
- **Application Data** — Données persistées par l'application sur l'appareil
- **TLS/SSL Security Tester** — Résultats détaillés des tests de sécurité réseau
- **Exported Activity Tester** — Activités accessibles depuis l'extérieur sans permission
- **Activity Tester** — Comportement observé pour chaque activité de l'application
- **Screenshots** — Captures réalisées tout au long de l'analyse
- **Runtime Dependencies** — Bibliothèques chargées dynamiquement
- **File Analysis** — Fichiers créés ou modifiés par l'application au cours de l'exécution

---

## Synthèse des vulnérabilités identifiées dans DIVA

| # | Vulnérabilité | Catégorie | Criticité |
|---|---|---|---|
| 1 | Identifiants codés en dur dans le code source | Analyse de code | Critique |
| 2 | Content Provider exporté sans contrôle d'accès | Manifeste | Critique |
| 3 | Données persistées sans chiffrement (SharedPreferences) | Stockage | Critique |
| 4 | Journaux exposant des informations confidentielles | Logcat | Élevée |
| 5 | Injection SQL dans les champs de saisie | Validation des entrées | Élevée |
| 6 | Activities exportées sans mécanisme d'authentification | Manifeste | Moyenne |
| 7 | Absence de certificate pinning | Réseau | Moyenne |

---

## Organisation des fichiers du projet

```
Mobile-Security-Framework-MobSF/
├── scripts/
│   ├── start_avd.ps1          # Lancement de l'émulateur Android
│   └── setup_docker.ps1       # Configuration de l'environnement Docker
├── DivaApplication.apk        # APK de l'application cible
└── README.md                  # Documentation du laboratoire
```

---

## Résolution des problèmes courants

| Erreur rencontrée | Cause probable | Solution |
|---|---|---|
| `Dynamic Analysis Failed` | Émulateur non détecté par MobSF | Vérifier `adb devices` et relancer avec `MOBSF_ANALYZER_IDENTIFIER` correctement défini |
| `API Level not supported` | Version d'API supérieure à 30 | Recréer un AVD avec API ≤ 30 sans Google Play Store |
| `Connection refused` | Isolation réseau du conteneur Docker | Ajouter `--add-host=host.docker.internal:host-gateway` à la commande `docker run` |
| `Not enough disk space` | Espace disque insuffisant sur l'hôte | Exécuter `docker system prune -a` pour libérer l'espace occupé par les images inutilisées |
| `more than one device` | Plusieurs périphériques ADB connectés simultanément | Préciser le périphérique cible avec `-s emulator-5554` |

---

## Références documentaires

- [Documentation officielle MobSF](https://mobsf.github.io/Mobile-Security-Framework-MobSF/)
- [Dépôt GitHub DIVA Android](https://github.com/payatu/diva-android)
- [Documentation Frida](https://frida.re/docs/)
- [OWASP Mobile Top 10](https://owasp.org/www-project-mobile-top-10/)

---

> **Avertissement :** Ce laboratoire est conduit dans un environnement isolé et contrôlé, à des fins strictement pédagogiques. L'application DIVA est une application délibérément vulnérable, conçue exclusivement pour l'apprentissage de la sécurité mobile. Son utilisation en dehors de ce cadre est déconseillée.
