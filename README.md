-->Documentation du pipeline Jenkins:

Le pipeline Jenkins mis en place permet d’automatiser le processus d’intégration continue du projet GestionBibliotheque. Il est composé des étapes suivantes :

1. La récupération du code source:
    Jenkins clone automatiquement le dépôt GitHub contenant mon projet Spring Boot.

2. La configuration de l’environnement

    Utilisation de JDK 17 (Amazon Corretto) compatible avec Spring Boot 3.

    Utilisation de Maven 3.9.11 pour la gestion des dépendances et la compilation.

3. Build du projet

    L'exécution de la commande : clean install
Cette étape permet de : Nettoyer les anciens builds, et compiler le code source...

Jenkins affiche les logs d’exécution permettant d’identifier rapidement les erreurs de compilation ou de configuration.