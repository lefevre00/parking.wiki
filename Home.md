Branches:
* master : développement future version
* stable/main: Production actuelle ; pas de commit autorisé, uniquement merge-request.
* stable/fix: Fix pour production actuelle. Recoit le commit de fix, et sera MReq vers stable/main.
* standalone: évolution pour fonctionner dans tomcat.
* standaloneVersion: Cette version avait été créee pour tester la faisabilité de générer un war qdeployable sur un serveur tomcat. Son développement est stoppé et elle pourrait même être supprimée.

Pour tout ajout de branches, merci de décrire ici la fonction de la branche.
A des fin d'expérimentation, mieux vaut cloner le projet dans votre Github personnel et faire joujou. Une merge request permettra de reporter le contenu.