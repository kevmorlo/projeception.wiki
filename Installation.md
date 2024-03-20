## Prérequis

- Laravel
- Composer (Laravel)
- Node

## Installation

1. Importez les dépendances Composer du projet avec la commande : 
```bash
composer install
```
2. Installez les dépendances de Node avec la commande : 
```bash
npm install
```
3. Copiez le fichier ```.env.example``` et renommez le ```.env```.
4. Modifiez les données de celui-ci par celles qui correspondent à votre environnement.
5. Lancez le serveur avec artisan et node, pensez à lancer votre environnement web (WAMP, LAMP etc.) : 
```bash
php artisan serve
```
```bash
npm run dev
```
6. Créez un lien symbolique pour héberger les fichiers des utilisateurs : 
```bash
php artisan storage:link
```