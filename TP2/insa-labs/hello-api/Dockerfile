# 1. Choix de l'image de base
FROM python:3.12-slim

#Definition du repertoire de travail
WORKDIR /app

#Copie des fichiers
COPY . .

#Installation des dépendances
RUN pip install --no-cache-dir -r requirements.txt

#Port exposé via laquelle l'app ecoute
EXPOSE 5000 #Est ce le meme port que celui de app.py?
 
#Commande a executer lors du demarage
CMD["python", "app.py"]


