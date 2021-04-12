## Requirements
* PHP 7.4 min (avec ext pdo_pgsql)
* Node 10

## Install deps PHP + Symfony

```
$ composer install
```

## Install front deps (node)

```
$ yarn install
$ yarn build
```

## Setup db

```
$ bin/console doctrine:database:create -n
$ bin/console doctrine:migrations:migrate -n
```