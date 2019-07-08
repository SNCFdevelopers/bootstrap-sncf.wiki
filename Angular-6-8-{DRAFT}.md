`DRAFT`
### Angular
Utiliser le package bootstrap dans un projet angular. 
Après avoir initialisé votre projet Angular avec angular/Cli, installez le package bootstrap-metier :  
```shell
npm install @sncf/bootstrap-sncf.metier
```

Editez le fichier `angular.json`  et dans la section architect/build de votre application ajoutez dans la section styles et la section script l'intégration du bootstrap métier :
```js
   "styles": [
     "node_modules/@sncf/bootstrap-sncf.metier/dist/bootstrap-sncf.min.css",
     "src/styles.css"
   ],
   "scripts": [
     //"node_modules/@sncf/bootstrap-sncf.metier/dist/bootstrap-sncf.min.js"
   ]
```

Vous pouvez vérifier que le bootstrap est bien chargé en observant la police de caractère appliquée à votre projet ou en ajoutant un simple bouton dans `app.component.html` généré lors de la création de votre projet angular
```html 
 <button class="btn btn-primary">BootStrap</button>
``` 
Autres [exemple](https://codeburst.io/getting-started-with-angular-7-and-bootstrap-4-styling-6011b206080)
