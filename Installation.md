`TODO: Pré-requis, procédure d'installation`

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
