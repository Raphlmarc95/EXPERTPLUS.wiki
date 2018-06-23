# Procédure pour obtenir une copie du code
Cette section est dédiée à toute personne destinée à participer(contribuer) à l'évolution de l'application web Biblioplus.

* Attendre que l'administrateur lui envoie un mail d'invitaion à collaborer sur le projet.
* Une fois recue, accepter l'invitation où la déclinée.(Si toutefois la personne n'a pas de compte, il n'a qu'à suivre ces étapes mises en places par Biblioplus pour se faire aider créer un compte dans l'environnement de développement [Environnement de Developpement](https://github.com/Raphlmarc95/EXPERTPLUS/wiki/Environnement-de-developpement) dans la section **Procédure et paramètres d'installation**.
* Maintenant, se rendre sur ce placement [Github code](https://github.com/Raphlmarc95/EXPERTPLUS).
* Prendre le lien dans **clone or download** pour le cloner dans le consol github. (D'abord, il faut commencer par telecharger le consol [github](https://desktop.github.com).

## Une fois le projet cloner
1- Créer une base de donnée appeller biblioplus.
2- Dans phpmyadmin importer le fichier biblioplus.sql dans la base de donnée biblioplus.
3- Allez dans le dossier app/config puis editer le fichier database.php
	- Modifier le password, le username et le database.

4- Dans votre navigateur tapez http://localhost/gitbiblioplus/public_html/ 


| Manipulations | Explications | 
|:-----------|:------:|
| GitHub | s/o | Gestionnaire de source et dépôts de la documentation | [GitHub](https://github.com/Raphlmarc95/EXPERTPLUS) | Procédure ... | [Documentation sur Github](https://guides.github.com/activities/hello-world/) | |
 
Apres avoir apporté une modification quelconque  dans le projet 
Aller dans le terminal git sur le projet tapez :

  # pour ajouter les modification dans le depot local 
  	git add *

  # pour valide les modification dans le depot local
  	git commit -m"message de mise a jour"

  # pour partage le projet avec les autres developpeurs
  # poussez le projet sur le web
  	git push origin master

  # Pour obtenir les modifications des autres developpeurs
  	git pull

  ## Note :
  Il faut toujours tenir compte des mise a jour des collaborateurs avant de travailler sur le projet en local
  c'est a dire faire un "git pull" avant de commencer.


