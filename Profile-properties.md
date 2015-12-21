C'est un fichier texte (profile.properties)
Il définit les différents groupes d'utilisateurs et leurs droits d'accés.
Un fichier se trouvant dans le CLASS_PATH, nommé "profile.properties" contient la définition de tous les profiles. Un profile est déterminé par un  ensemble de clef/valeur: ou les clefs définissent une action et les valeurs definissent un ou des groupes qui sont autorisés pour faire l'action.
La localisation du fichier "profile.properties" peut etre changée en positionnant la properties system "com.agf.profile.file"  
System.setProperty("com.agf.profile.file", "/preferences/profileAlis.properties")
Cette property doit être positionnée avant le premier appel a getUserFor(). 
* Exemple de fichier : 
_SEE_ADMIN_MENU = Maintenance
DELETE_QUOTATION = Maintenance, Reporting_
* Exemple d'utilisation : 
(au démarrage de l'application> user = User.getUserFor(con);
{noformat}
 if (user.isAllowedTo("SEE_ADMIN_MENU"))
 buildAdminMenu(); 

{noformat}
