# Analyse de l'installation de Nexus

## Introduction
Cette page décrit l'installation de Nexus. Les objectifs sont : 
* Définir les fichiers de paramétrage de Nexus
* Lister le paramètre lié à la l'environnement
* Définir la partie variante et la partie invariante de Nexus

## Analyse

### Références
1. http://books.sonatype.com/nexus-book/reference/prerequisites.html
1. https://fr.wikipedia.org/wiki/Filesystem_Hierarchy_Standard
1. http://books.sonatype.com/nexus-book/reference/installing.html
1. http://wrapper.tanukisoftware.org/doc/english/properties.html

### Prérequis
Nexus a besoin d'un JDK pour s'exécuter. [1]

### Package Nexus livré par Sonatype
Nexus s'exécute dans Jetty embarqué.
Le tar contient de répertoire : 
* nexus-<version> contenant l'arborescence Jetty.
* sonatype-work contiendra les données

### installation
Par défaut, l'installation devra respecter de la norme FHS. [2]
Dans la documentation de Sonatype, il propose d'installer dans le répertoire local `/usr/local` [3].
Le moteur est un jetty embarqué.

#### répertoire `nexus\conf`
Ce répertoire contient des fichiers au format XML correspondant :
* à la configuration de Jetty.
* à la configuration des logs
* à la configuration de nexus

### répertoire `nexus\bin\nexus`
Ce fichier est le script de démarrage au format _init.d_.

### répertoire `nexus\bin\jws\conf\wrapper.conf` [4]
Ce fichier contient la configuration de moteur Jetty.
Ce fichier permet de : 
* configurer les options de la JVM
* configurer les chemins des fichiers de conf
* configurer le fichier de log de wrapper.

La racine du répertoire est déterminer au lancement du wrapper ; il correspond au répertoire d'exécution.
 
Le fichier `nexus.properties` permet en autre de configurer :
* le numéro de port
* le chemin des data

Le fichier `logwork-access.xml` permet en autre de configurer :
* les chemins des logs

### Conclusion (draft)

#### moteur
Pour l'installation du moteur, je propose de mettre dans le répertoire `/opt`.
De faire le lien _nexus_avec le répertoire _nexus-\<version\>_.
Exemple :<BR>
`/opt/nexus-2.11.4-01`<BR>
`/opt/nexus --> nexus-2.11.4-01`<BR>

#### Parametrage
Pour le parametrage de Nexus, je propose de le laisser dans le répertoire de 
Les fichiers suivant :


#### log
Pour l'installation des logs, je propose de mettre dans le répertoire `/var/log/nexus`.

#### data
Pour l'installation des data, je propose de mettre dans le répertoire `/var/sonatype-work`.