### En la siguiente wiki se demostrara el paso a paso de instalacion de CouchDB y levantarlo desde CMD o terminal
### Despues de la instilacion de COUCHDB y haber colocado las credenciales a usar abrimos el siguiente link dentro de nuestro navegador  
```java
http://127.0.0.1:5984/_utils/#login
``` 
## Dentro de este link deberiamos ver un login y anotaremos las credenciales que colocamos en la instalacion  
<img width="849" height="653" alt="Screenshot 2026-05-04 191453" src="https://github.com/user-attachments/assets/3143d82d-6d6b-40f9-97aa-6efba7a975cd" />\
  
---
## Dentro de COUCHDB
### Una vez ingresados dentro de CouchDB levantaremos CouchDB con Docker desde el CMD
### Abrimos el CMD  
_(Ojo: Usaremos el puerto 5985 en tu máquina para que no choque con la instalación tradicional que ya está usando el 5984)._  
y correremos este comando dentro del CMD
```java
docker run -d --name couchdb-tarea -e COUCHDB_USER=admin -e COUCHDB_PASSWORD=admin123 -p 5985:5984 couchdb
```

