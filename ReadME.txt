PRE-REQUISITI:
docker 
docker-compose


Opzione 1: Con Docker Compose
Questa modalità gestisce automaticamente compilazione, rete e dipendenze.

    Avvio dei container:

    docker-compose up --build

    Spegnimento e pulizia:

    docker-compose down

Opzione 2: Senza Docker-compose

    Compilazione del Server:
    
    sudo docker build -t gioco-tris .
    sudo docker run -it --rm --network tris-net --name server-tris 
    -p 8080:8080 gioco-tris

    Compilazione del Client:
    
    sudo docker run -it --rm --network tris-net -e 
    SERVER_HOST=server-tris -e SERVER_PORT=8080 gioco-tris /app/client/client