\###############################

# ETAPE 1

\###############################

![Architecture de la calculatrice](architecture.png)

\###############################

# ETAPE 2

\###############################

1. vm-front est la seule machine à posséder une IP flottante : elle sert donc de point d'entrée aux utilisateurs. Elle héberge aussi le frontend calc-service, qui reçoit les expressions et appelle les services de calcul sur le réseau privé. Enfin, elle joue le rôle de rebond SSH (proxy réseau) : c'est par elle qu'on accède aux VM privées pour les administrer.

2. Répartir les services sur plusieurs VM permet d'isoler les services internes, qui ne sont plus accessibles depuis Internet, ce qui réduit la surface d'attaque. Chaque service dispose de ses propres ressources, et la panne d'une VM n'arrête pas forcément toute l'application. On peut aussi redimensionner ou dupliquer un service sans toucher aux autres.

\###############################

# ETAPE 3

\###############################

1. Les utilisateurs envoient leurs requêtes depuis Internet vers vm-front en TCP sur le port 50000, et l'administrateur s'y connecte en SSH sur le port 22. Ensuite, vm-front contacte en HTTP les quatre services de calcul sur les ports 50001 à 50004 à l'intérieur du réseau privé. S'y ajoutent l'ICMP pour les tests de connectivité, et le SSH de vm-front vers les VM privées pour le rebond.

2. Chaque port ouvert est un point d'entrée pour un attaquant. on réduit la surface d'attaque. En cas de compromission d'une machine, cela limite aussi les mouvements possibles vers les autres. Pour les flux internes, on restreint la source au groupe de sécurité plutôt qu'à un CIDR, afin que seules les VM de l'application puissent communiquer entre elles.

3. Docker Compose pilote et crée le réseau interne sur une seule VM. Il faut donc déployer chaque conteneur sur sa propre VM, ici avec docker run, ou recourir à un orchestrateur comme Kubernetes.