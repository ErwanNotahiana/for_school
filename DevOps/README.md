\###############################

# ETAPE 1

\###############################

1. VM-K8s joue le role de Master. C'est lui le control panel qui ne va pas executer les applications mais servira à gérer et manager les workers qui eux, feront tourner les services/l'application.
    VM-K8s est aussi le point d'entree de notre cluster

2. Pour des raisons de sécurité (en cas de panne ou d'attaque), mais aussi le registry sera notre historique/base de donnée et le control panel gère les workers, et il pourra aussi se servir dans un autre registry si il en a besoin.

3. Etapes d'installation du master
    1- desactive le swap (pour que les pods n'y aillent pas)
    2- configure le reseau entre les pods
    3- installe containerd qui gère les conteneur des pods dans kubernetes (pas docker)
    4- Installe kubernetes
    5- initialise le cluster (cré le CP, définit les plages d'adresse 192.168.0.0/16)
    6- configure kubectl pour controler le cluster
    7- genere la commande pour que les workers puissent rejoindre le cluster

\###############################

# ETAPE 2

\###############################

1. Un déployment décrit un état désiré dans kubernetes, et ce qu'il doit éxecuter.
Un pod peu disparaitre comme ca.

2. Une image docker est un modèle figé à parir duquel on peut lancer un service. 
Un pods est une unité de déploiement ù se lance notre conteneur avec son service
Un déploiement dit combien de pods doit etre actif et le répare en cas de panne.

3. Apres le deployment, le cluster adopte l'état décrit dans ce dernier. Le Control Manager vérifie l'état régulièrement et si on se trouve dans un état différent (pods manquant par exemple) le scheduler crée un autre pod actif

\###############################

# ETAPE 3

\###############################

1. L'IP du pod n'est pas stable, il peut etre changé à tout momane

2. Dans le service, on a le selector qui reconnait les pods appartenant au même service par le nom de l'app

3. Le port exposé est celui du service, le target port est celui du conteneur et le NodePort est celui avec lequel on appel depuis l'extérieur.

\###############################

# ETAPE 4

\###############################

1. On utilise un clusterIP car les services n'ont pas besoin dêtre accessible depuis l'extérieur

2. Grace au service kubernetes, le nom de l'application est suffisant pour avoir son adresse IP actuelle

3. Un pod est éphémère et son adresse IP change toujours, on rique de la perdre.