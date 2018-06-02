Bienvenue sur le Wiki de Biblioplus, une plateforme web pour favoriser la promotion des auteurs, des oeuvres et des évènements.

# Outils requis pour développer Biblioplus
**Codeigniter(Framework PHP)**
      CodeIgniter est installé en quatre étapes
1. Décompressez le paquet.
2. Téléchargez les dossiers et fichiers CodeIgniter sur votre serveur. Normalement, le fichier index.php sera à votre racine.
3. Ouvrez le fichier application / config / config.php avec un éditeur de texte et définissez votre URL de base. Si vous avez l'intention d'utiliser le cryptage ou les sessions, définissez votre clé de cryptage.
4. Si vous avez l'intention d'utiliser une base de données, ouvrez le fichier application / config / database.php avec un éditeur de texte et définissez les paramètres de votre base de données.

**Foundation CSS + Node**

L'interface de ligne de commande de Foundation Node peut installer les mêmes projets de modèle.
Il y a plusieurs façons d'installer Foundation, celle que nous avons choisie est:
Installation avec FOUNDATION CLI
Après avoir sélectionné "Foundation for Sites", Foundation CLI vous demandera quel modèle vous souhaitez utiliser. 
Nous avons fait choix de:
* Modèle de base
 Recommandé pour les débutants.
 Il comprend:
* Foundation for Sites préconfiguré.
* Compilation de Sass.
* Un outil pour convertir vos fichiers SASS / SCSS en CSS.
* Fichier HTML de démarrage.
* Un fichier de base pour vous aider à utiliser le composant Foundation de base (y compris la nouvelle grille XY!).
* Installer la base de données CLI:
 npm install --global foundation-cli # or sudo npm install --global foundation-cli.
* Ensuite, utilisez pour créer un nouveau projet Foundation.
  foundation new Biblioplus.

**Sublime Text 3 (éditeur de texte)**
1. Double-clique sur le fichier d'installation pour lancer Sublime Text.
2. Clique sur **Suivant** pour passer à l'étape suivante de l'installation. À l'étape suivante, on pouvait choisir le répertoire dans lequel on veut installer le texte sublime. Le répertoire par défaut pour le texte sublime est le lecteur local C dont le choix a été fait. Toutefois, si on voulais que le texte sublime soit installé dans un répertoire différent, on pouvait spécifier le chemin du fichier dans le champ de saisie ou cliquer sur le navigateur de fichiers pour sélectionner le dossier.
3. Après avoir spécifié le répertoire d'installation, on clique sur le bouton **Suivant** pour passer à l'étape suivante de l'installation.
4. On laisse la case décochée, là où est mentionné **Select the additional tasks you would like setup to perform while installing Sublime Text3, then click Next.** et on clique sur **Suivant** pour passer à l'étape suivante du processus d'installation de Sublime Text.
5. Sublime Texte  maintenant prêt à installer. On clique sur **Installer** pour commencer à installer Sublime Text 3 localement sur notre ordinateur.
6. Selon la puissance de traitement et la mémoire de notre ordinateur, Sublime Text prend que quelques secondes à quelques minutes à installer. Une fois l'installation terminée, on clique sur le bouton **Terminer** pour fermer la fenêtre du programme d'installation.
7. Sublime Text installé.

**Ms-Word**

Il est à noter que MS-Word est un logiciel de MS-Office qui est un logiciel de suite bureautique que l'on doit installer pour trouver MS-Word. Pour installer MS-Office.
1. Double clique sur le setup MS-Office.
2. Clique sur **Continue** pour passer à l'étape suivante de l'installation.
3. Clique sur **Continue** pour l'amorçage à l'étape suivante de l'installation.
4. MS-Office installé.

**Le Robert Correcteur(Plug-in Ms office)**
1. Ouvrez le dossier **LRC_Win**.
2. Double-clique sur **LeRobertCorrecteur.exe** pour démarrer l’installation.
3. Cliquer sur **Suivant** pour passer à l'étape suivante de l'installation.
4. Cocher la case « J’accepte les termes du contrat de licence » et clique sur **Suivant** .
5. Cliquer sur **Installer**.
6. Cliquer sur **installer**.
7. Cliquer sur **Terminer** .
8. Cliquer sur **OK**. Le Robert Correcteur est maintenant installé sur votre ordinateur, mais vous devez vous enregistrer pour pouvoir utiliser votre logiciel (même pour la version de démonstration).

**Antidote9**
1. Double clique sur le setup d'installation du fichier(patienter pendant l extraction des fichiers). Le logiciel peut toutefois demander de quitter tous les programmes en cours sur votre ordinateur .
2. Cliquer sur **Suivant**.
3. Lire la convention de licence régissant l'utilisation du logiciel, puis cochez la case **j'accepte cette convention de licence**. Cliquer sur **Suivant**. 
4. Cliquer sur **Installer** pour lancer l'installation (patienter pendant que l'amorçage s'effectue).
5. Lorsque l'installation des connecteurs est terminée, cliquez sur **Quitter**.

**Waffle et GitHub**

Waffle est une solution de gestion de projet légère pour les dépôts GitHub. La source d'enregistrement de Waffle est GitHub. GitHub Problèmes et relations publiques se transforment en cartes sur un tableau, ce qui facilite la planification, l'organisation et le suivi du travail que l'on a à effectuer dans un ou plusieurs référentiels. Dans ce cas, nous n'auront pas a faire de l'installation. Nous aurons juste à créer des comptes pour que nous puissions collaborer sur le projet.
* Étape 1: Créer un compte GitHub.

1. Allez sur GitHub.com et cliquez sur s'inscrire pour commencer. 

* [Étape 2: Connectez-vous à Waffle.io ].
1. Accédez à Waffle.io et cliquez sur "S'inscrire" ou "Commencer".

* Choix pour d'un référentiel public.
Ainsi, on peut créer un nouveau projet.
* On clique sur "Créer un projet" pour créer un nouveau tableau gaufré ou ajouter un nouveau dépôt dans GitHub.
* Ensuite, on sélectionne le compte pour lequel on souhaite créer un tableau à l'aide du menu déroulant à gauche.
* Une fois que le référentiel apparait, et que l'on veut transformer en une gaufre, on clique sur le** titre** puis sur **Continuer**.
. Le projet sera créé et tous les problèmes(issues) ouverts et les demandes d'extraction seront importés.

    
    N.B: Comme il avait été mentionné dans le plan de projet à cet endroit ci **Tableau 6 – Liste des outils et leur usage**, où l'équipe avait mentionné qu'il opte pour l'utilisation de **TRELLO**. Au final, nous avons eu a faire choix pour **Waffle et Github** qui selon nos aspirations peut nous faciliter dans le graphique de **Sunset**.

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
*************************************3. Vérifiez le temps de réponse des requêtes et affinez-les si nécessaire.
4. Les données de test extraites de votre base de données sont affichées avec précision dans votre application Web.*************************************************

* Tests de compatibilité.

Les tests de compatibilités garantissent que votre application Web s'affiche correctement sur différents périphériques avec le test de compatibilité du navigateur. C'est à dire comment le site Web Biblioplus est interprété dans les différents navigateurs, comment il s'affichera et voir si l'authentification fonctionne correctement et vérifier également la compatibilité du navigateur sur mobile(responsive).

Procédure de test pour la compilation de l'application web?
