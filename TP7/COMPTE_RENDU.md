# Compte rendu · TP7 : intégration continue, surveillance et déploiement

**Groupe :** 1 ·  **Membres :**Aya Najim ·  **Date :**16/12/2026

> Remplissez chaque partie dans ce fichier, puis rendez-le avec la pull request du TP7.
> Collez les sorties du terminal entre les lignes ``` (trois accents graves).

---

## 1. Mise en place (dans `TP7`)

Où se trouve votre fichier `ci.yml` dans le dépôt (chemin complet depuis la racine) ?

`.github/workflows/ci.yml` (à la racine du dépôt, en dehors de `TP7/`).

Dernière ligne de `python -m pytest` après la mise en place :

```
================== 7 failed, 43 passed, 4 warnings in 59.02s ==================
```

## 2. Sprint 1 : le fichier ci.yml

Votre fichier `ci.yml` (les deux jobs) :

```yaml
name: ci

on:
  push:
    branches: [main]
    tags: ["v*"]
  pull_request:

defaults:
  run:
    working-directory: TP7

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-python@v6
        with:
          python-version: "3.11"
          cache: pip
          cache-dependency-path: TP7/requirements.txt
      - run: python -m pip install -r requirements.txt
      - run: python -m pip install -e .
      - run: ruff check maintai tests ui
      - run: python -m maintai.dataset
      - run: python -m maintai.train
      - run: pytest
      - uses: actions/upload-artifact@v6
        with:
          name: maintai-modele
          path: |
            TP7/models/
            TP7/data/sensors.csv

  image:
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v5
      - run: docker build -t maintai:ci .
      - name: Publier l'image (tags v* seulement)
        if: startsWith(github.ref, 'refs/tags/v')
        run: |
          IMAGE=ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/maintai:${GITHUB_REF_NAME}
          echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin
          docker tag maintai:ci "$IMAGE"
          docker push "$IMAGE"
          echo "Image publiée : $IMAGE"
```

Le run fourni (déclenché par un push sur `main`, pas par une pull request) :

| Question | Réponse |
|---|---|
| lien du run (onglet Actions) | [Run 49846274449](https://github.com/Aya-Najim/TP/actions/runs/49846274449) |
| durée | 1 min 27 s |
| étape en échec | `pytest` (job `test`) |
| étapes et job « skipped » | étape `upload-artifact` et job `image` (il dépend de la réussite du job `test`) |
| tests en échec (journal de l'étape rouge) | 5 tests de `test_monitoring.py` : `test_each_request_is_logged_with_its_status_and_duration` (aucun log trouvé), `test_stats_count_requests_and_server_errors` (compteur à 0), `test_each_prediction_is_written_to_the_log` (fichier `predictions.jsonl` absent), `test_hotter_machines_drift_on_temperature_only` (dérive non détectée), `test_drift_command_exit_code` (code 0 au lieu de 1). Résultat : 5 échecs, 45 réussites. |

**Piège.** Avec `ci.yml` resté dans `TP/TP7/.github/workflows/`, que montre l'onglet Actions ? Pourquoi ?

Le workflow n'apparaît pas et ne se déclenche pas : GitHub Actions ne détecte que les fichiers placés dans `.github/workflows/` à la racine du dépôt, pas dans un sous-dossier du projet.

Pourquoi ne faut-il pas fusionner une pull request rouge ?

Une CI rouge signifie qu'au moins une vérification a échoué. Il faut comprendre et corriger les échecs avant la fusion pour ne pas intégrer une régression ou un comportement qui ne passe pas les tests.

## 3. Sprint 2 : surveiller

Trois lignes de `docker compose logs api` :

```
api-1 | 2026-12-16 17:24:39,190 INFO POST /v1/predict 200 56.8 ms
api-1 | 2026-12-16 17:24:39,251 INFO POST /v1/predict 200 57.1 ms
api-1 | 2026-12-16 17:24:39,307 INFO POST /v1/predict 200 51.6 ms
```

Réponse de `GET /stats` après vos essais :

```
{"requests":102,"errors":0,"mean_latency_ms":58.6,"by_status":{"200":102}}
```

| Relevés envoyés | Commande | Sortie de `python -m maintai.drift` (variable, écart) | Code de sortie |
|---|---|---|---|
| normaux (50) | `python -m maintai.simulate --key <clé>` : 10 alertes | température 0.02, vibration 0.06, charge 0.02, runtime 0.12 ; pas de dérive | 0 |
| puis plus chauds (50, cumul de 100) | `python -m maintai.simulate --key <clé> --hotter 15 --seed 2` : 19 alertes | température 0.76 (DÉRIVE), vibration 0.03, charge 0.04, runtime 0.13 | 1 |

Le dépôt n'a pas de pull request. Le run après les changements de surveillance est un push sur `main` : [run 49856492365](https://github.com/Aya-Najim/TP/actions/runs/49856492365), durée 2 min 35 s, résultat vert. Les tests (50 réussis en local) et la construction Docker ont réussi; la publication a été ignorée car aucun tag `v*` n'a été poussé.

## 4. Sprint 3 : publier et déployer

Le nom complet de l'image publiée (dernière ligne de l'étape « Publier l'image ») :

```
Non publiée : aucun tag `v*` n'a été poussé. Le run CI a construit l'image temporaire `maintai:ci`, sans la publier sur GHCR.
```

Sur le PC de déploiement (prénom du membre : Aya), sortie de `docker compose ps` :

```
Déploiement sur un autre PC non réalisé. Sur le PC local de test, les deux services étaient démarrés :
tp7-api-1   maintai:0.5.0   Up   0.0.0.0:8000->8000/tcp
tp7-ui-1    maintai:0.5.0   Up   0.0.0.0:8501->8501/tcp
```

| Essai, depuis un **autre** PC | Adresse utilisée | Réponse |
|---|---|---|
| `GET /health` | `http://<IP>:8000/health` | Non testé depuis un autre PC |
| l'interface Streamlit | `http://<IP>:8501` | Non testée depuis un autre PC |
| `simulate --url ... --hotter 15` | URL du serveur distant | Non testé : aucun déploiement distant |

Sortie de `docker compose exec api python -m maintai.drift` sur le PC de déploiement :

```
Commande vérifiée dans le conteneur local (pas sur un PC distant) :
100 relevés reçus, comparés à 5000 relevés d'entraînement
  temperature_c    écart  0.76   DÉRIVE
  vibration_mm_s   écart  0.03   ok
  load_pct         écart  0.04   ok
  runtime_hours    écart  0.13   ok
Dérive sur : temperature_c. Vérifiez les capteurs, puis réentraînez si besoin.
Code de sortie : 1
```

Pourquoi l'écart de `temperature_c` est-il plus grand ici qu'au sprint 2, pour des relevés aussi chauds ?

Le score est la différence entre les moyennes, divisée par l'écart-type de la référence d'entraînement; il dépend donc aussi du jeu de référence et des relevés déjà accumulés dans `predictions.jsonl`, pas seulement du +15 °C. Le déploiement distant n'ayant pas été réalisé, nous ne pouvons pas comparer deux mesures distantes; dans notre essai local, le fichier cumulait 50 relevés normaux et 50 plus chauds et donnait un écart de 0.76.

Mise à jour puis retour arrière :

| Étape | Valeur de `MAINTAI_IMAGE` | Version affichée dans `/docs` | Durée |
|---|---|---|---|
| version 1 | Non réalisé : pas d'image publiée | — | — |
| version 2 | Non réalisé : pas de second tag | — | — |
| retour arrière | Non réalisé : pas de version précédente à restaurer | — | — |

Que faut-il sur le PC de déploiement ? Qu'est-ce qui n'y est **pas** ?

Il faut Docker avec Compose, `deploy/compose.yaml`, un `.env` local contenant un tag d'image GHCR valide et la clé API, ainsi que `models/` et `data/sensors.csv` montés dans les conteneurs; les ports 8000 et 8501 doivent être accessibles. Le code Python et les dépendances sont dans l'image, mais ni le modèle, ni les données, ni la clé API ne le sont; il n'est donc pas nécessaire d'installer Python sur le PC.

## 5. Comparaison : MLflow + Docker + GitHub Actions, Kubeflow, Azure ML

Une page au plus. Complétez le tableau avec la démonstration et vos lectures.

| Critère | Notre chaîne (MLflow, DVC, Docker, Actions) | Kubeflow | Azure ML |
|---|---|---|---|
| Où ça tourne | PC local, runner GitHub Actions et hôte Docker pour le déploiement | Sur un cluster Kubernetes existant ou géré | Service cloud Azure, avec calcul managé ou attaché |
| Ce qu'il faut installer ou payer | Dépendances Python, Docker; stockage DVC et quotas Actions selon l'usage | Open source, mais cluster Kubernetes, stockage, calcul et exploitation à maintenir/payer | Abonnement Azure; calcul, stockage et réseau facturés selon l'usage |
| Suivi des expériences | MLflow (runs, paramètres, métriques, modèle); DVC pour versionner les données | KFP suit pipelines, expériences, exécutions et artefacts | Jobs et artefacts dans le workspace; suivi MLflow disponible |
| Pipeline d'entraînement planifié | CI à chaque push/PR/tag; pas de planification périodique configurée | Pipelines composables en DAG et exécutions récurrentes | Jobs/pipelines et planifications gérés dans Azure ML |
| Mise en service du modèle | API FastAPI dans Docker Compose; modèle monté séparément | Serving à assembler, par exemple avec KServe | Endpoints en ligne ou batch managés |
| Surveillance | Logs, `/stats` et dérive via `maintai.drift`, lancée manuellement | À composer avec les outils de la plateforme et des intégrations | Collecte et surveillance de dérive/qualité configurables; alertes possibles |
| Quand ça vaut la complexité | Petite application et équipe réduite : suffisant et maîtrisable | Équipes déjà sur Kubernetes, pipelines nombreux et besoin de mise à l'échelle | Organisation Azure qui veut une plateforme managée, gouvernée et des endpoints gérés |

Pour MaintAI aujourd'hui, nous recommandons la chaîne actuelle : elle couvre tests, entraînement, image et surveillance sans administrer une plateforme Kubernetes ou une souscription cloud dédiée. Nous réévaluerions Kubeflow si l'équipe exploitait déjà Kubernetes avec plusieurs pipelines/équipes; Azure ML serait pertinent si l'organisation avait besoin de calcul et d'endpoints managés, de gouvernance centralisée et acceptait les coûts associés.

Sources : [Kubeflow Pipelines](https://www.kubeflow.org/docs/components/pipelines/overview/), [installation Kubeflow](https://www.kubeflow.org/docs/started/installing-kubeflow/), [présentation Azure Machine Learning](https://learn.microsoft.com/en-us/azure/machine-learning/overview-what-is-azure-machine-learning?view=azureml-api-2), [endpoints en ligne Azure ML](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-deploy-online-endpoints?view=azureml-api-2), [surveillance des modèles Azure ML](https://learn.microsoft.com/en-us/azure/machine-learning/concept-model-monitoring?view=azureml-api-2).

## 6. Décision : l'ADR 006

Dans `docs/adr/006-deploiement.md` : comment l'image et le modèle arrivent sur le PC de déploiement, et comment revenir en arrière. Résumez en deux phrases :

Le fichier `docs/adr/006-deploiement.md` n'existe pas encore dans le dépôt; d'après le workflow et `deploy/compose.yaml`, le CI publie l'image sur GHCR uniquement pour un tag `v*` et fournit séparément l'artefact `maintai-modele` (modèle et données), à copier avec le `.env` sur le PC Docker. Pour revenir en arrière, on remet l'ancien tag dans `MAINTAI_IMAGE` puis on relance `docker compose up -d`; l'image ne contient ni modèle, ni données, ni clé API.

## 7. Questions de compréhension

1. Intégration continue : que vérifie-t-elle, et que ne vérifie-t-elle pas ?
   Elle vérifie le lint, l'installation des dépendances, la génération des données, l'entraînement, les tests et la construction de l'image Docker. Elle ne garantit pas la qualité du modèle sur des données de production, le bon fonctionnement sur un autre PC ni la pertinence métier des seuils.
2. Pourquoi l'image n'est-elle publiée que pour un tag `v*`, et pas à chaque push ?
   Un tag versionné identifie une version reproductible et publiable; les pushes ordinaires vérifient le code et construisent l'image sans polluer le registre avec des versions instables.
3. Le mot de passe de ghcr.io n'apparaît nulle part dans `ci.yml`. D'où vient-il ?
   GitHub Actions fournit le secret temporaire `GITHUB_TOKEN`, autorisé par `packages: write`; aucun mot de passe personnel n'est enregistré dans le workflow.
4. `/health` répond `ok` mais les prédictions sont fausses. Lequel des trois niveaux de surveillance peut le voir ?
   Le troisième niveau, la surveillance du modèle : `maintai.drift` compare la distribution des entrées observées à celle de l'entraînement. `/health` confirme seulement que l'API répond et indique si le modèle est chargé.

## 8. Le rendu Git

- Lien de la pull request : aucune pull request n'a été créée; les changements ont été poussés directement sur `main`.
- La CI est verte sur la pull request : sans objet (pas de pull request); le run qui a validé le commit de code `46a67c2` est [vert](https://github.com/Aya-Najim/TP/actions/runs/49856492365). Le run déclenché par ce compte rendu est en cours.
- Le tag `tp7` existe sur GitHub : non (aucun tag n'est publié).
- `git status` avant le commit : `.env`, `models/`, `logs/` ou `data/*.csv` apparaissaient-ils ? non; ces chemins sont ignorés par `.gitignore`.

## 9. Ce qui reste flou

Le déploiement sur un second PC, l'ouverture des ports depuis un réseau externe, la publication d'un tag `v*` et le test réel du retour arrière restent à faire. Le dépôt ne contient pas encore l'ADR 006; il faudra aussi créer une pull request si le rendu doit être remis sous cette forme.
