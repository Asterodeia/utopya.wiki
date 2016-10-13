1. Disposer d'une ligne de commande. Si vous êtes sous Windows, avoir git bash d'installé.

1. Installer homestead comme indiqué [ici](https://laravel.com/docs/5.3/homestead)

1. Cloner le repository dans la machine virtuelle ainsi créée

1. En ssh dans la VM, exécutez à la racine : `cat .env.example > .env`

1. Lancer les commandes suivantes dans la VM :

* `composer install`
* `php artisan key:generate`
* `php artisan config:clear`
* `php artisan migrate:refresh --seed`
