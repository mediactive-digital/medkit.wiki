Welcome to the medkit wiki!


### Générer un Model à partir d'une table existante, dans le respect des normes laravel
```
php artisan medkit:model NomClasse --fromTable
php artisan medkit:model NomClasse --fromTable --tableName NomTable
```


### Ajouter un fichier js avec MDAsset
Le MDAsset génère un fichier json d'autoload à partir de l'arbo présente dans `ressources/assets/js`<br/>
/!\ Penser à faire tourner un npm run watch<br/>
Dans le blade, utilisez la clé automatiquement généré en fonction du chemin : 
```blade
{!! MDAsset::addJs('dossier.my-script') !!}
```
Dans ce cas, le fichier inclus et compilé sera `ressources/assets/js/dossier/my-script.js`

