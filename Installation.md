**Note :** Instructions pour le développement, pas pour le déploiement en production.

## Pré-requis

Versions des logiciels utilisés pour le développement :

- PHP 8.1.9
- Symfony cli 5.4.13
- MySQL 8.0.28
- composer 2.4.1
- ~~npm 8.15.0~~ (remplacé par yarn)
- node 16.17.0
- git 2.37.2
- yarn 1.22.15

## Installation

Récupérer le projet (`git clone https://github.com/axel37/handichiens-v2.git`).
S'assurer d'être sur la branche `main` : `git checkout main`.

Installer les dépendances :
```
composer install
yarn install
```

Configurer l'accès à la base de données dans `.env.local`, par exemple :
`DATABASE_URL="mysql://user:password@localhost:3306/handichiens?serverVersion=8@charset=utf8mb4"`

Créer la base et jouer les migrations :
```
symfony console d:d:c
symfony console d:m:m
```

Avant de pouvoir utiliser l'application, il faut créer des utilisateurs. Pour le moment, l'application ne permet pas leur création, il faut donc les ajouter manuellement dans la base de données.

Utiliser la commande `symfony console security:hash-password` pour créer un mot de passe.

Lors de l'ajout d'utilisateurs à la base de données, pour chaque utilisateur, dans le champ `type`, renseigner `utilisateur` ou `famille`. Lors de l'ajout d'une famille, créer une entrée dans la table `famille` avec le même `id` que l'utilisateur correspondant (une famille est aussi un utilisateur).

## Lancement

Une fois l'application prête, la lancer avec :

```
symfony serve
yarn watch
```

Si l'utilisation des services d'email est désirée, les lancer avec :
```
symfony console messenger:consume async
maildev
```
Accéder à l'interface web de maildev à l'adresse `localhost:1080`


