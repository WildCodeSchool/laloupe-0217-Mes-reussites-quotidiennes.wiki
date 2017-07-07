Le projet Safaro profite de l'architecture MVC : 

![](https://raw.githubusercontent.com/WildCodeSchool/laloupe-0217-Mes-reussites-quotidiennes/a0e20beab07d4a94778c2412f56174001a031e3c/app/img/architecture.png)

Toutes les pages HTML concernant les utilisateurs non connectés se situent dans app/templates/anon.
Toutes les pages HTML concernant les utilisateurs connectés se situent dans app/templates/user.

Les controlleurs relatifs à ces pages se situent dans app/js/controllers. Attention, le contrôleur de la page "Home" s'appelle mainController.js.