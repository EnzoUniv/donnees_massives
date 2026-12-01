[README.md](https://github.com/user-attachments/files/35656135/README.md)

# Rapport big data

URL de l'application déployée: https://monnouveauprojettinyinsta.ew.r.appspot.com/

## 1. Montage (projet, région, versions, dates, d’où tourne le client)

**Réponses aux questions du README.MD**

**open the URL address of the you application, create account, post, follow. Does it Works?? If something is wrong where to find the error ??**

J’ai réussi à créer un compte, à publier un post et à suivre un autre utilisateur. Tout a à peu près fonctionné correctement pendant mes tests.

**How many servers are working for this app?? How much are you paying for running this app ? What is the cloud model for this app (Iaas, Paas, Saas). What is the Platform in PaaS ??**

J’ai configuré un budget prévisionnel de 20 € par mois, avec des alertes à 50 %, 90 % et 100 %.

L'application utilise le modèle PaaS (Platform as a Service), car Google Cloud fournit une plateforme qui permet de déployer et d'exécuter l'application sans avoir à gérer directement les serveurs et le système d'exploitation.

**See the impact in the datastore: do you see your data ?**

Je peux voir les données que j'ai créées dans mon application directement dans Google Cloud Datastore.

**How much are you paying for hosting these data in this store ??**

Pour le moment, aucun coût de stockage n'apparaît dans mes rapports de facturation Google Cloud. 

**What is the consistency of this store ?**

Datastore garantit une cohérence forte, ce qui signifie que les données enregistrées sont immédiatement visibles. 

## 2. Résultats des parties 1 à 3
### 2.1. Résultat de la partie 1

**2.1.1. Hypothèse**

Pour le facteur U, les utilisateurs, le temps serveur devrait rester plus ou moins stable quand U augmente, car dans get_timeline() il n'y a pas de parcours de tous les utilisateurs, mais seuleument les abonnements de l'utilisateur connecté.

```python 
follow_key = client.key('User', user)
user_entity = client.get(follow_key)
```

Pour le facteur P, le temps va augmenter plus il y aura de publications car le code récupère les posts des comptes suivis, mais de façon limité, donc l'augmentation du temps ne devrait pas être infinie.

```python 
gql = client.gql("SELECT * FROM Post WHERE author IN @authors ORDER BY created DESC")
gql.bindings["authors"] = follows
timeline = list(gql.fetch(limit=limit))
```

Pour le facteur F, le temps devrait augmenter puisque la fonction récupère les comptes suivis par l'utilisateur.

```python
follow_key = client.key('User', user)
user_entity = client.get(follow_key)
follows = []
if user_entity:
    follows = user_entity.get('follows', [])
follows = list({*follows, user})
```

**2.1.2. Protocole imposé**

Toutes les commandes suivantes ont été exécutés.

```
TINY_PREFIX=u100 TINY_USERS=100 TINY_LOG=raw/run1.csv \
locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=base TINY_USERS=1000 TINY_LOG=raw/runU1000.csv \
locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=u10000 TINY_USERS=10000 TINY_LOG=raw/runU10000.csv \
locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=p10 TINY_USERS=100 TINY_LOG=raw/P10.csv \
locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=p100 TINY_USERS=100 TINY_LOG=raw/P100.csv \
locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=p1000 TINY_USERS=100 TINY_LOG=raw/P1000.csv \
locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=p1000 TINY_USERS=100 TINY_LOG=raw/P1000.csv \locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=f05 TINY_USERS=120 TINY_LOG=raw/F05.csv \locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=f10 TINY_USERS=120 TINY_LOG=raw/F10.csv \locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=f15 TINY_USERS=120 TINY_LOG=raw/F15.csv \locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=f20 TINY_USERS=120 TINY_LOG=raw/F20.csv \locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=f25 TINY_USERS=120 TINY_LOG=raw/F25.csv \locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=f30 TINY_USERS=120 TINY_LOG=raw/F30.csv \locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=f35 TINY_USERS=120 TINY_LOG=raw/F35.csv \locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=f40 TINY_USERS=120 TINY_LOG=raw/F40.csv \locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=f45 TINY_USERS=120 TINY_LOG=raw/F45.csv \locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=f50 TINY_USERS=120 TINY_LOG=raw/F50.csv \locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=f55 TINY_USERS=120 TINY_LOG=raw/F55.csv \locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=f60 TINY_USERS=120 TINY_LOG=raw/F60.csv \locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=f65 TINY_USERS=120 TINY_LOG=raw/F65.csv \locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=f70 TINY_USERS=120 TINY_LOG=raw/F70.csv \locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=f75 TINY_USERS=120 TINY_LOG=raw/F75.csv \locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=f80 TINY_USERS=120 TINY_LOG=raw/F80.csv \locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=f85 TINY_USERS=120 TINY_LOG=raw/F85.csv \locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=f90 TINY_USERS=120 TINY_LOG=raw/F90.csv \locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=f95 TINY_USERS=120 TINY_LOG=raw/F95.csv \locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL

TINY_PREFIX=f100 TINY_USERS=120 TINY_LOG=raw/F100.csv \locust -f bench/locustfile.py --headless -u 1 -r 1 -t 45s --only-summary --host $URL
```

J'ai ensuite calculé la médiane des mesures qui nous intéressent pour chaque fichier CSV avec le script suivant :

```python
python3 - <<'PY'
import pandas as pd
import glob

for fichier in sorted(glob.glob("raw/*.csv")):
    data = pd.read_csv(fichier)
    print("\n", fichier)
    print("Latence client :", round(data["LATENCY_MS"].median(), 2), "ms")
    print("Temps serveur :", round(data["SERVER_MS"].median(), 2), "ms")
PY
```

**2.1.3. Questions**

**2.1.3.1. Vos hypothèses sont-elles confirmées ? Sinon, qu’aviez-vous manqué ?**

Concernant U (le nombre d'utilisateurs), les temps restent presque identiques entre 100 et 10000 utilisateurs. Cela confirme que le nombre total d'utilisateurs n'a pas de grande influence.
Concernant P, le nombre de posts par utilisateur, reste globalement assez stable, sûrement grâce à la limite.
Concernant F, le nombre de comptes suivis, les  temps augmentent beaucoup quand F augmente.
Par exemple, à 5 abonnements, le serveur met environ 27 ms, contre environ 2356 ms à 100 abonnements.

**2.1.3.2. Quelle part de la latence client est due au réseau ?**

On peut faire une estimation en soustrayant le temps serveur de la latence client.
Par exemple, avec F = 5 et F = 100 on a 65,3 - 26,7 = 38,6 ms.
Globalement la différence reste autour de 30 à 40 ms.
