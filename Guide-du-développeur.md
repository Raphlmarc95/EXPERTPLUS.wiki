Bienvenue sur le Wiki de Biblioplus, une plateforme web pour favoriser la promotion des auteurs, des oeuvres et des évènements.
Le guide du développeur s'adresse à n'importe quel nouveau membre de l'équipe afin qu'il y trouve toute l'information utile pour devenir rapidement autonome à faire évoluer l'application BiblioPlus. Ce guide comprend les sections suivantes:
1. [Environnement de développement](https://github.com/Raphlmarc95/EXPERTPLUS/wiki/Environnement-de-developpement)
1. [Procédure pour obtenir une copie du code](https://github.com/Raphlmarc95/EXPERTPLUS/wiki/Obtenir-le-code)
1. [Procédure pour compiler l’exécutable](https://github.com/Raphlmarc95/EXPERTPLUS/wiki/Comment-compiler)
1. [Environnements de déploiement](https://github.com/Raphlmarc95/EXPERTPLUS/wiki/Lieu-de-deploiment)
1. [Procédure pour déployer l’exécutable](https://github.com/Raphlmarc95/EXPERTPLUS/wiki/Deploiement-executable)
1. [L’architecture de l’application](https://github.com/Raphlmarc95/EXPERTPLUS/wiki/Architecture-application)


## Procédure de test de l'application web
Le test en termes simples a pour mission de vérifier la présence de bogues potentiels dans l'application Web avant qu'elle soit exécutée en direct ou avant que le code ne soit déplacé dans l'environnement de production.
Ainsi, pour s'assurer de la bonne marche de l'application web, ces principaux tests s'effectuent.

- Test de fonctionnalité: Testez tous les liens dans BiblioPlus pour voir s'ils fonctionnent correctement.
- Liens sortants ou externes.
- Liens internes.
- Liens MailTo.

Verifier si les formulaires de test fonctionnent comme prévu. Cela comprendra ...
- Les contrôles de script sur le formulaire fonctionnent comme prévu. Par exemple, si un utilisateur ne remplit pas un champ obligatoire où un exemple de message de notification lui spécifiera "Le champs <nom> est requis" si l'utilisateur ne remplit pas le champ nom, ainsi que pour les autres, des messages de notifications de BiblioPlus lors des principaux transactions sur le site.
- Les valeurs par défaut sont renseignées
- Une fois soumises, les données contenues dans les formulaires sont soumises à une base de données en ligne ou sont liées à une adresse e-mail active.
- Les formulaires sont formatés de manière optimale pour une meilleure lisibilité.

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
