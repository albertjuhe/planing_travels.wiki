# Install Symfony 4.*

## Install Symfony:
> php composer.phar create-project symfony/skeleton travel

Test: http://localhost/Travel/public

## Install packets

Annotations
> php composer.phar require annotations

Templates in wig

> php composer.phar require twig

Security

> php composer.phar require security

config/packages/secutiry.yaml

Database doctrine

> php composer.phar require doctrine maker

Validator entities

> php composer.phar require validator

Translations

> php composer.phar require translator

config/packages/translation.yaml
http://symfony.com/doc/current/translation.html

Forms

> php composer.phar require form

Assets
> php composer.phar require symfony/asset

Apache
> php composer.phar require apache-pack

Serializable
>php composer.phar require jms/serializer-bundle

Slug and other utilities
>php composer.phar require gedmo/doctrine-extensions


## Create database connection

Edit .env
Add DATABASE_URL=mysql://db_user:db_password@127.0.0.1:3306/travel
https://symfony.com/doc/current/doctrine.html

Create database

> php bin/console doctrine:database:create

## Profiler

> php composer.phar require profiler

