# Levantar n8n en local con docker
 ![n8n](images/docker-local-final.jpeg)

## Arquitectura

![arquitectura](images/arquitectura.png)

Para temas de desarrollo, es suficiente utilizar una arquitectura simple, donde únicamente se levante la aplicación n8n y su base de datos, en este caso postgres.

## Pasos:
1. Clonar el repo
2. Realizar una copia del archivo .env-example a .env

```
cp .env-example .env
```

3. Generar una cadena para N8N_ENCRYPTION_KEY. Puedes usar la página  [randomkeygenerator](https://randomkeygen.com/) y copiar cualquier valor, por ejemplo de la sección CodeIgniter Encryption Keys

4. Para los valores N8N_HOST y WEBHOOK_TUNNEL_URL usar [ngrok](https://ngrok.com/). Registrarse y ejecuar los comandos.
```
ngrok config add-authtoken TU-TOKEN-NGROK

ngrok http localhost:5678

```

5. Levantar la aplicación

``` 
docker compose up
``` 

## Posibles errores:
Si al ejecutar el comando anterior, se presenta el siguiente error en la consola, ejecutar

Error: EACCES: permission denied, open '/home/node/.n8n/config'
```
sudo chown -R 1000:1000 n8n-data/
chmod 600 ./n8n-data/config
```

De igual manera, si se presenta algún error similar al siguiente, ejecutar el comando

Permissions 0644 for n8n settings file /home/node/.n8n/config are too wide.

```
chmod 600 ./n8n-data/config
```

## Más información

Para mayor detalle sobre como levantar n8n en local con docker, consular el [siguiente link](https://juliosarango.substack.com/p/levantando-n8n-con-docker-en-local) donde detallo cada uno de los pasos a seguir. 

## Autor
Julio Sarango - <jsarangoq@gmail.com>
