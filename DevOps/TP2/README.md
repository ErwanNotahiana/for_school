\###############################

# ETAPE 1

\###############################

1. Il doit acceder aux 2 pour vérifier le bon fonctionnement de l'app et récupérer/envoyer les images pour les mis à jour.

2. Il automatise la chaine: crée l'image, publie et déploie. Il vérifie aussi si il y a eu un changement et opère aux test.

\###############################

# ETAPE 2

\###############################

1. Récupère le code dans le git e fait le build (produit les images docker)

2. Il s'arrete et notifie le développeir

3.  Rendre Jenkins accessible depuis Internet : IP flottante sur VM-Jenkins (ou un proxy), et une règle du groupe de sécurité pour le port de Jenkins (8080 par défaut). Idéalement en HTTPS.
    Créer le webhook dans GitHub (paramètres du dépôt), avec l'URL de Jenkins, du type http://<IP>:8080/github-webhook/.
    Configurer le job Jenkins pour être déclenché par ce hook, avec le plugin GitHub (au lieu du polling).
    Sécuriser : secret partagé, authentification, limitation des adresses autorisées

\###############################

# ETAPE 3

\###############################

1. Jenkins ne fait pas partie du cluster (tout comme Registry) mais il a besoin d'y avoir acces pour deployer

2.  CI: recupere le depot, construit les images
    CD: publie les images, deploie sur kuber,etes