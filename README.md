# Kraken one-line notebook

Notebook de démonstration utilisant l'image de base Kraken. Le `Dockerfile` ne contient qu'une instruction `FROM`.

La PR exécute le notebook et construit l'image enfant avec le workflow partagé. Le déploiement après fusion nécessite le secret `KRAKEN_DEPLOY_KEY`.
