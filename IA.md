Déploiement de l’application Web sur Payara
Problème rencontré

Au lancement du projet, la console IntelliJ affichait Connected to server, puis Error during artifact deployment. Payara démarrait, mais je ne pouvais pas ouvrir le chat pour tester le rôle Traducteur.

Raison de l’utilisation de l’IA

Je voulais comprendre comment le serveur pouvait être connecté alors que le déploiement échouait, et savoir quel fichier vérifier dans mon projet Maven.

Prompt utilisé

J’ai envoyé le journal d’IntelliJ directement, sans ajouter de question. Voici les lignes pertinentes de mon message :
Connected to server
[2026-12-01 05:48:09,967] Artifact TP-2-web:war exploded: Artifact is being deployed, please wait…
[2026-12-01 05:48:10,164] Artifact TP-2-web:war exploded: Error during artifact deployment. See server log for details.
[2026-12-01 05:48:10,165] Artifact TP-2-web:war exploded: java.io.IOException: com.sun.enterprise.admin.remote.RemoteFailureException: File not found : C:\Users\genti\IdeaProjects\TP 2 web\target\TP-2-web-1.0-SNAPSHOT
Réponse de l’IA — extrait
Payara a démarré. Le déploiement bloque parce qu’IntelliJ cherche un dossier nommé TP-2-web-1.0-SNAPSHOT. Or ton pom.xml utilise tp2-web, sans tiret entre tp et 2.

Regarde dans target. Avec le pom.xml qu’on a préparé, tu devrais y trouver tp2-web-1.0-SNAPSHOT.war.

Ce que j’ai appris

J’ai compris que Connected to server signifie qu’IntelliJ a réussi à joindre Payara. Le déploiement de mon application vient ensuite et peut encore échouer. En relisant la ligne File not found, je sais maintenant où chercher : dans target, pour comparer le nom produit par Maven avec celui qu’IntelliJ essaie de déployer. J’ai ensuite pu vérifier le fonctionnement de l’application dans le navigateur en envoyant bonjour avec le rôle Traducteur et en obtenant Hello.