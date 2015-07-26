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
1. http://wrapper.tanukisoftware.com/doc/english/product-overview.html

### Prérequis
Nexus a besoin d'un JDK pour s'exécuter. [1]

### Package Nexus livré par Sonatype
Nexus s'exécute dans Jetty embarqué, géré par Java Service Wrapper.
Le tar contient de répertoire : 
* nexus-<version> contenant l'arborescence Jetty.
* sonatype-work contiendra les données

### Installation
Dans la documentation de Sonatype, il propose d'installer dans le répertoire local `/usr/local` [3].
Le moteur est un jetty embarqué, géré par Java Service Wrapper.

#### répertoire `nexus\conf`
Ce répertoire contient des fichiers au format XML correspondant :
* à la configuration de Jetty.
* à la configuration des logs
* à la configuration de nexus

### répertoire `nexus\bin\nexus`
Ce fichier est le script de démarrage au format _init.d_.
Ce fichier construit la ligne de commande java à exécuter.
Ce fichier contient des variables d'environnement :
* NEXUS_HOME qui permet de déterminer le répertoire de _data_
* RUN_AS_USER
* PIDDIR répertoire où stocker le fichier pid
* WRAPPER_CONF contient le chemin et le fichier de parametrage
* WRAPPER_CMD contient le chemin et le binaire à exécuter pour lancer Nexus

### répertoire `nexus\bin\jws\conf\wrapper.conf` [4]
Ce fichier contient la configuration de Java Service Wrapper.
Ce fichier permet de : 
* configurer les options de la JVM pour Jetty
* configurer les chemins des fichiers de conf
* configurer le fichier de log de wrapper.

La racine du répertoire est déterminer au lancement du wrapper en fonction du répertoire d'où il est exécuté.

### fichier `nexus.properties` 
Ce fichier permet en autre de configurer :
* le numéro de port
* l'adresse IP
* le chemin des data de Nexus

### fichier `logwork-access.xml`
Ce fichier permet en autre de configurer :
* les chemins des logs de Nexus
