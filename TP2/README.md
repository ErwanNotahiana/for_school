\###############################

# ETAPE 1

\###############################

1. Un réseau pricé permet aux différentes machines virtuelles de communiquer entre elles. Un routeur externe permet de communiquer avec l'extérieur

2. Un fournisseur propose autant de catégories de ressourcess différentes pour pouvoir gérer différents clients et ainsi leur donner plus de flexibilité pour la gestion des VM et l'allocation des espaces

3. Il passe par le routeur default puis sera retransmit à la passerelle 192.168.10.1 par le routeur, ensuite retransmit à l'adresse privé de la machine.



\###############################

# ETAPE 2

\###############################

1. Pour se connecter en SSH a une nouvelle machine virtuelle, il faut auttoriser les communications sur le port 22 en TCP, vérifier que la clé est bien associé à l'adresse IP publique 

2. l'adresse IP privé permet d'identifier la VM dans le cloud. L'adresse IP flottante permet de communiquer avec l'extérieur, et le groupe de sécurité défini les règles de communication des machines qui appartiennent à ce groupe

3. Cela couterai trop cher d'avoir plusieurs adresses ip publique (ressource limité) alors que ce ne sont pas tout les services d'une application qui auront besoin d'être exposé



\###############################

# ETAPE 3

\###############################

1. Les security group sont indispensable pour controller les paquets qui circulent, empêcher les attaques ou les personnes de faire n'importe quoi sur notre machine virtuelle

2. HTTP va tirer sur l'@publique flottante, retransféré vers le port 5000 à l'@privé
curl http://<IP_FLOTTANTE>:5000
  ↓ TCP, port destination 5000
Internet / réseau externe
  ↓
routerdefault : NAT, IP flottante → IP privée (192.168.10.x)
  ↓ interface 192.168.10.1
net-discovery
  ↓
groupe de sécurité : la règle TCP 5000 autorise le paquet
  ↓
VM : Flask écoute sur 0.0.0.0:5000

\###############################

# ETAPE 4

\###############################

1. Une image officielle est publiée et accessible à tous mais un snapshot est spécifique à l'utilisateur

2. Le redimensionnement permet d'allouer l'espace nécessaire à un instant pour une machine et éviter une sur/sous-utilisation de ressources

3. Un administrateur préferera un snapshot quand il voudra reproduire une application