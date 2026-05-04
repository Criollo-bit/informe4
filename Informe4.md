# Informe de Práctica: Interconexión de Servicios y Gestión de Redes en Docker
## 1. Titulo

Despliegue de un entorno de gestión de bases de datos mediante la interconexión de contenedores MySQL y phpMyAdmin en redes personalizadas.

## 2. Tiempo de duración

20 minutos 

## 3. Fundamentos:

En el desarrollo de aplicaciones modernas, la arquitectura de microservicios exige que los componentes (como una base de datos y su interfaz de gestión) operen de forma aislada pero comunicada. Docker resuelve esto mediante el sistema de Docker Networking. Por defecto, los contenedores pueden comunicarse si están en la misma red, utilizando el nombre del contenedor como un alias de red (DNS interno), lo que evita la dependencia de direcciones IP dinámicas que cambian cada vez que un servicio se reinicia.

![Comunicacion por DNS interno](img/docker.jpg)

El uso de MySQL como motor de base de datos dentro de un contenedor requiere la configuración de variables de entorno para la inicialización de credenciales. Por otro lado, phpMyAdmin actúa como un cliente web que requiere visibilidad completa sobre el puerto del servidor de base de datos. La correcta implementación de una red tipo bridge personalizada garantiza que el tráfico de datos sea privado y eficiente entre ambos servicios.

En esta práctica, se aplicó la segmentación de red para conectar un servidor MySQL con una interfaz phpMyAdmin. Además, se utilizó el mapeo de puertos hacia el host para permitir el acceso a la herramienta de administración desde el navegador local, demostrando cómo Docker permite abstraer la complejidad de la infraestructura de red.

![MySQL con phpMyAdmin](img/Mysql.png)

## 4. Conocimientos previos.
   
Para realizar esta práctica el estudiante necesitó:

- Conceptos de redes virtuales y direccionamiento IP.

- Manejo de variables de entorno para configuración de software.

- Comandos de Docker CLI para gestión de imágenes, contenedores y redes.

- Administración básica de bases de datos relacionales.

## 5. Objetivos a alcanzar
   
- Implementar una red personalizada en Docker para facilitar la comunicación entre servicios.

- Desplegar y configurar un servidor de base de datos MySQL funcional.

- Establecer un puente de comunicación entre un cliente administrativo (phpMyAdmin) y el servidor de base de datos.
  
## 6. Equipo necesario:
  
- Computador con Windows / Docker Desktop (WSL2).

- Navegador Web (Chrome / Edge).

- Terminal de comandos (CMD o PowerShell).

## 7. Material de apoyo.
   
- Documentación de Docker: Network concepts.

- Guía oficial de la imagen MySQL en Docker Hub.

- Documentación oficial de phpMyAdmin para Docker.
  
## 8. Procedimiento

Paso 1: Creación del entorno de red - Se generó una red personalizada denominada red-datos utilizando el driver bridge. Esto permite que los contenedores se descubran entre sí por sus nombres asignados.

Paso 2: Despliegue del motor de base de datos - Se instanció un contenedor de MySQL llamado servidor-sql. Durante el despliegue, se definió la variable MYSQL_ROOT_PASSWORD para asegurar el acceso administrativo y se vinculó a la red creada anteriormente.

Paso 3: Configuración de la interfaz administrativa - Se ejecutó el contenedor de phpMyAdmin (interfaz-db), configurando la variable PMA_HOST para apuntar a servidor-sql. Se realizó el mapeo del puerto 8080 del host hacia el 80 del contenedor para habilitar el acceso web.

Paso 4: Verificación de conectividad - Se accedió a localhost:8080 y se procedió al inicio de sesión. La conexión exitosa validó que la resolución de nombres dentro de la red de Docker estaba operativa.

Paso 5: Gestión de datos - Desde la interfaz gráfica, se procedió a la creación de la base de datos db_practica_tendencias, confirmando la persistencia de comandos SQL ejecutados desde el cliente hacia el servidor.

Figura 1-1. Diagrama de la práctica.

<div align="center">
  <img src="img/diagrama.svg" alt="Figura 1-1" width="800"/>
  <p><b>Figura 1-1. Diagrama de la práctica.</b></p>
</div>

## 9. Resultados esperados:
    
Los resultados obtenidos al finalizar la práctica son los siguientes:

- Aislamiento y Comunicación: Se logró que dos servicios independientes operen de forma conjunta dentro de un segmento de red privado, limitando la exposición de la base de datos al exterior.

![Base de datos vacia](img/evidencia1.png)

- Gestión Visual de Datos: Se confirmó la correcta creación de esquemas de datos a través de la herramienta web, verificando que las peticiones se procesan en el contenedor de MySQL.

![Tabla de la BD](img/evidencia2.png)

- Mapeo de Servicios: Se validó el uso de puertos alternativos (8080) para evitar colisiones con servicios HTTP locales, permitiendo una administración fluida desde el host.

![Puerto 8080](img/evidencia3.png)

## 10. Bibliografía
    
- Docker Inc. (2026). Networking in Docker. Docker Documentation. https://docs.docker.com/network/

- Oracle Corporation. (2026). MySQL Official Image. Docker Hub. https://hub.docker.com/_/mysql

- phpMyAdmin Team. (2026). phpMyAdmin Docker image documentation. phpMyAdmin.net. https://www.phpmyadmin.net/docs/

- Stallings, W. (2026). Network Security Essentials: Applications and Standards. Pearson Education.
