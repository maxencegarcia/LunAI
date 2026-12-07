# LunAI

LunAI (jeu de mots entre le prénom *Luna* et *AI*) est un assistant conversationnel en Python qui fonctionne **entièrement en local** : aucun modèle de langage pré-entraîné, aucune API externe, aucune donnée envoyée sur Internet.

Il répond dans le terminal avec une personnalité sarcastique. Le projet est un prototype à vocation pédagogique : l'objectif est de comprendre et de maîtriser chaque brique plutôt que d'utiliser un modèle existant.

## Fonctionnement

1. **Reconnaissance d'intentions** : le message de l'utilisateur est classé parmi 9 intentions (salutation, au revoir, remerciement, affirmation, dénégation, demande d'aide, incompréhension, question, correction). Le classifieur combine un vectoriseur TF-IDF (n-grammes de caractères) et une régression logistique (scikit-learn). Sous un seuil de confiance, l'intention est « inconnue » et LunAI l'avoue plutôt que d'inventer une réponse.
2. **Base de connaissances** : des documents Markdown (réseaux, Linux, C, Java, Python, cybersécurité, etc.) sont découpés en passages et stockés dans SQLite. Pour une question, LunAI retrouve le passage le plus proche par similarité cosinus.
3. **Personnalité** : la tonalité sarcastique est isolée dans son propre module, indépendant de la logique de compréhension.

## Structure du projet

```
LunAI/
├── src/
│   ├── main.py               # boucle de conversation dans le terminal
│   ├── chatbot.py            # orchestration : intention -> réponse
│   ├── intent_classifier.py  # classifieur d'intentions (TF-IDF + régression logistique)
│   ├── knowledge.py          # base de connaissances SQLite + recherche par similarité
│   ├── personality.py        # réponses et ton sarcastique
│   ├── dataloader.py         # chargement des exemples d'entraînement (JSON)
│   ├── entrainer_model.py    # entraînement et sauvegarde du modèle
│   ├── evaluer.py            # évaluation (expérimental)
│   └── testknowledge.py      # script de test de la base de connaissances
├── data/
│   ├── intentions.json       # exemples d'entraînement par intention
│   ├── *.json                # jeux de test (simples, difficiles, mixtes)
│   ├── documents/            # documents Markdown de la base de connaissances
│   └── chatbot.db            # base SQLite
├── models/                   # modèle entraîné (.joblib)
└── requirements.txt
```

## Installation et lancement

Prérequis : Python 3.13 (version utilisée pendant le développement).

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

cd src
python entrainer_model.py   # (re)entraîne le modèle d'intentions
python main.py              # lance la conversation
```

Commandes disponibles dans le chat : `/help` et `/quit`.

## Limites actuelles

- Prototype : 9 intentions et environ 370 exemples d'entraînement, donc une compréhension volontairement limitée.
- Les réponses aux questions reposent sur des passages existants ; LunAI ne génère pas de texte nouveau.
- Les scripts d'évaluation et de test sont en cours de réorganisation (tests automatisés avec `pytest` prévus).

## Pistes d'évolution

- Apprentissage semi-automatique : stocker les corrections de l'utilisateur, les valider manuellement, puis réentraîner le modèle.
- Enrichissement du jeu de données et des documents.
- Tests automatisés et métriques d'évaluation reproductibles.
- Interface graphique éventuelle.

## Technologies

Python · scikit-learn · SQLite · joblib · NumPy
