# Workshop: Libérez-vous de la dette technique grâce à l'IA et au refactoring automatisé

## Prérequis

Cette étape est destinée à vous aider à préparer votre environnement pour le workshop. 

Vous aurez besoin de :
- Un IDE Java (IntelliJ IDEA ou VS Code)
- Java 17 
- Plugin Sonarlint
- GitHub Copilot

## Récupérer le code source de l'atelier

Le code source de l'atelier est déposé sur GitHub à cet emplacement [https://github.com/gologic-ca/Workshop-dette-technique].

Récupérez de l'une de ces 2 manières :

```shell
gh repo clone gologic-ca/Workshop-dette-technique
git clone https://github.com/gologic-ca/Workshop-dette-technique.git

cd Workshop-dette-technique
```

## Configurer le bon JDK

Il est nécessaire de remplacer de mettre dans la variable d'environnement JAVA_HOME le chemin vers le JDK 17.

* Pour mac, Linux ou gitbash:
```shell
export JAVA_HOME=/path/to/jdk17
```

* Pour cmd sur Windows:
```shell
set JAVA_HOME=C:\path\to\jdk17
```

Valider la bonne exécution de Gradle Wrapper ou Maven, ainsi que la version de Gradle ou Maven et du JDK utilisé par le projet en exécutant l'une des commandes suivantes :

```shell
./gradlew -v
```
ou 

```shell
mvn version
```

## Valider la compilation du projet

Par la suite, vous devez exécuter la commande : 

```shell
./gradlew clean build
```

ou 

```shell
mvn install
```

## Félicitation !

Vous voila ainsi prêt pour le workshop en passant à la prochaine étape: [Analyse SonarQube initiale](INITAL_SAST.md)