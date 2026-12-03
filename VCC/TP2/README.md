\###############################

# ETAPE 1

\###############################

1. Un réseau privé permet aux différentes machines virtuelles de communiquer entre elles uniquement (isolé). Un routeur externe permet aux réseau privé de communiquer entre eux et avec l'extérieur

2. Un fournisseur propose autant de catégories de ressourcess différentes pour pouvoir gérer différents clients et ainsi leur donner plus de flexibilité pour la gestion des VM et l'allocation des espaces

3. Un paquet externe se dirige vers l'IP flottante, passe par le routeur default puis sera retransmit au réseau privé (passerelle 192.168.10.1), le groupe de sécurité filtre vers quele machine il ira.



\###############################

# ETAPE 2

\###############################

1. Pour se connecter en SSH a une nouvelle machine virtuelle, il faut auttoriser les communications sur le port 22 en TCP, créer une clé relié à la VM, l'assocer à l'adresse IP publique.

2. l'adresse IP privé permet d'identifier la VM dans le cloud. L'adresse IP flottante permet de communiquer avec l'extérieur, et le groupe de sécurité défini les règles de communication des machines qui appartiennent à ce groupe (quel traffic peut circuler)

3. Cela couterai trop cher d'avoir plusieurs adresses ip publique (ressource limité) alors que ce ne sont pas tout les services d'une application qui auront besoin d'être exposé



\###############################

# ETAPE 3

\###############################

1. Les security group sont indispensable pour controller les paquets qui circulent, empêcher les attaques ou les personnes de faire n'importe quoi sur notre machine virtuelle

2. HTTP va etre envoyé sur l'@publique flottante, puis vers le routeur qui va l'associer à l'@ privé, puis dans le groupe de sécurité vers le port 5000.


\###############################

# ETAPE 4

\###############################

1. Une image officielle est publiée et accessible à tous mais un snapshot est spécifique à l'utilisateur (sauvegarde)

2. Le redimensionnement permet d'allouer l'espace nécessaire à un instant pour une machine et éviter une sur/sous-utilisation de ressources

3. Un administrateur préferera un snapshot quand il voudra reproduire une application