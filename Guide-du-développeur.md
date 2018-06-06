Bienvenue sur le Wiki de Biblioplus, une plateforme web pour favoriser la promotion des auteurs, des oeuvres et des évènements.

[Outils requis](https://github.com/Raphlmarc95/EXPERTPLUS/wiki/outils-requis): Les outils mentionnés dans cette page doivent tous être installés et/ou configurés afin qu'un nouveau membre de l'équipe puissent faire évoluer BiblioPlus.

Procédure de test de l'application web?
Le test en termes simples a pour mission de vérifier la présence de bogues potentiels dans l'application Web avant qu'elle soit exécutée en direct ou avant que le code ne soit déplacé dans l'environnement de production.
Ainsi, pour s'assurer de la bonne marche de l'application web, ces principaux tests s'effectuent.

*  Test de fonctionnalité:

Testez tous les liens dans Biblioplus pour voir s'ils fonctionnent correctement.
1. Liens sortants ou externes.
2. Liens internes.
3. Liens MailTo.

Verifier si les formulaires de test fonctionnent comme prévu. Cela comprendra ...
1. Les contrôles de script sur le formulaire fonctionnent comme prévu. Par exemple, si un utilisateur ne remplit pas un champ obligatoire où un exemple de message de notification lui specifiera "Le champs nom est requis" si l'utilisateur ne remplit pas le champ nom, ainsi que pour les autres, des messages de notifications de Biblioplus lors des principaux transactions sur le site.
2. Les valeurs par défaut sont renseignées
3. Une fois soumises, les données contenues dans les formulaires sont soumises à une base de données en ligne ou sont liées à une adresse e-mail active.
4. Les formulaires sont formatés de manière optimale pour une meilleure lisibilité.

Testez HTML et CSS pour s'assurer que les moteurs de recherche peuvent facilement explorer le site. Cela inclura
1. Vérification des erreurs de syntaxe.
2. Schémas de couleurs lisibles.
3. Conformité standard. S'assurer que les normes telles que W3C, OASIS, IETF, ISO, ECMA ou WS-I test. sont respectées.

* Test d'utilisabilité :

Comme partie essentielle de tout projet basé sur le Web. 

Testez le site Navigation revient a verifier

* Menus, boutons ou liens vers différentes pages de Biblioplus doivent être facilement visibles et cohérents sur toutes les pages Web.

Testez le contenu :
 
1. Le contenu doit être lisible sans fautes d'orthographe ou de grammaire.
2. Les images si présentes doivent contenir un texte "alt".

* Test d'interface :

* Test de base de données:
La base de données est un composant essentiel de l'application web.
1. Teste si des erreurs sont affichées lors de l'exécution de requêtes.
2. L'intégrité des données est maintenue lors de la création, de la mise à jour ou de la suppression des données dans la base de données.
3. Vérifiez le temps de réponse des requêtes et affinez-les si nécessaire.**Analyse en cours**
4. Les données de test extraites de votre base de données sont affichées avec précision dans votre application Web.**Analyse en cours**

* Tests de compatibilité.

Les tests de compatibilités garantissent que votre application Web s'affiche correctement sur différents périphériques avec le test de compatibilité du navigateur. C'est à dire comment le site Web Biblioplus est interprété dans les différents navigateurs, comment il s'affichera et voir si l'authentification fonctionne correctement et vérifier également la compatibilité du navigateur sur mobile(responsive).

Procédure de test pour la compilation de l'application web?
