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
     "node_modules/@sncf/bootstrap-sncf.metier/dist/bootstrap-sncf.min.js"
   ]
```


