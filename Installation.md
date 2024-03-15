## Prérequis

- Laravel
- Composer (Laravel)
- Node (facultatif)

## Installation

1. Importez les dépendances Composer du projet avec la commande : 
```bash
composer install
```
2. (Optionnel) Pour pouvoir modifier les styles du projet, installez les dépendances de Node avec la commande : 
```bash
npm install
```
3. (Optionnel) Pour lancer le compilateur de Sass, tapez la commande : 
```bash
npm run watch
```
4. Copiez le fichier ```.env.example``` et renommez le ```.env```.
5. Modifiez les données de celui-ci par celles qui correspondent à votre environnement.
6. Lancez le serveur avec artisan : 
```bash
php artisan serve
```