# **Implementación de WordPress con MySQL y phpMyAdmin en Contenedores Docker**

## **1. Título**

**Implementación de contenedores WordPress, MySQL y phpMyAdmin mediante Docker Compose**

## **2. Tiempo de duración**

**Tiempo estimado:** 2 horas (120 minutos)

## **3. Fundamentos**

### **Docker Compose**

Docker Compose es una herramienta para definir y ejecutar aplicaciones de múltiples contenedores. Es la clave para lograr una experiencia de desarrollo e implementación optimizada y eficiente.

Compose simplifica el control de toda la pila de aplicaciones, facilitando la gestión de servicios, redes y volúmenes en un único archivo de configuración YAML. Luego, con un solo comando, se crean e inician todos los servicios desde dicho archivo.

### **¿Qué es WordPress?**

WordPress es un sistema de gestión de contenidos (CMS) de código abierto que permite crear y administrar sitios web y blogs de manera sencilla. Está desarrollado en PHP y utiliza una base de datos MySQL para almacenar la información del sitio. Gracias a su flexibilidad y enorme ecosistema de plugins y temas, WordPress se utiliza tanto en proyectos personales como en sitios empresariales y de comercio electrónico.

### **¿Qué es MySQL?**

MySQL es un sistema de gestión de bases de datos relacional (RDBMS) ampliamente utilizado en entornos web. Almacena la información estructurada que WordPress utiliza, como publicaciones, usuarios, configuraciones y comentarios. Es rápido, confiable y compatible con la mayoría de los lenguajes de programación y sistemas operativos.

### **¿Qué es phpMyAdmin?**

phpMyAdmin es una herramienta de administración de bases de datos MySQL a través de una interfaz web. Permite realizar operaciones como crear tablas, ejecutar consultas SQL, importar o exportar datos y administrar usuarios sin necesidad de usar la línea de comandos.

<div style="display: flex; justify-content: space-between;">
  <img src="images/docker.jpg" alt="Figura 1-1." width="48%">
  <img src="images/docker.webp" alt="Figura 1-2." width="48%">
</div>

## **4. Conocimientos previos**

Para realizar esta práctica, el estudiante necesita tener claros los siguientes temas:

- Comandos esenciales de **Linux/Docker**
- Conceptos de **redes en Docker**
- Fundamentos de bases de **datos relacionales**
- Conocimientos básicos sobre **WordPress**
- Manejo del **navegador web** y herramientas como phpMyAdmin

## **5. Objetivos a alcanzar**

- Implementar un entorno WordPress funcional mediante Docker Compose.
- Ejecutar una base de datos MySQL en contenedor y conectarla a WordPress.
- Administrar la base de datos a través de phpMyAdmin.
- Configurar una red personalizada para la comunicación entre contenedores.
- Comprender la estructura de un archivo `docker-compose.yml`.

## **6. Equipo necesario**

- Computador con sistema operativo **Windows, Linux o macOS**
- **Docker Desktop** instalado (versión 24.x o superior)
- Acceso a **terminal o línea de comandos**
- Navegador web (Google Chrome, Firefox o Edge)
- Conexión a internet estable

## **7. Material de apoyo**

- Documentación oficial de Docker
- Documentación oficial de PostgreSQL
- Manual de phpMyAdmin
- Conceptos de redes en Docker

## **8. Procedimiento**

### **Paso 1: Crear el archivo `docker-compose.yml`**

En una carpeta del proyecto, se crea el archivo docker-compose.yml con el siguiente contenido:

```bash
services:
  mysql:
    image: mysql:latest
    container_name: mysql_db
    environment:
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: mysql_db
      MYSQL_USER: user
      MYSQL_PASSWORD: secret
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - wp_network
    ports:
      - "3306:3306"

  wordpress:
    image: wordpress:latest
    container_name: wordpress_app
    depends_on:
      - mysql
    environment:
      WORDPRESS_DB_HOST: mysql
      WORDPRESS_DB_NAME: mysql_db
      WORDPRESS_DB_USER: user
      WORDPRESS_DB_PASSWORD: secret
    volumes:
      - wordpress_data:/var/www/html
    networks:
      - wp_network
    ports:
      - "8080:80"

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: phpmyadmin
    depends_on:
      - mysql
    environment:
      PMA_HOST: mysql
      PMA_PORT: 3306
      MYSQL_ROOT_PASSWORD: secret
    networks:
      - wp_network
    ports:
      - "8081:80"

volumes:
  mysql_data:
  wordpress_data:

networks:
  wp_network:
```

**Descripción:**

- **mysql:** Base de datos que almacena los datos del sitio WordPress.
- **wordpress:** Aplicación web principal que usa PHP y se conecta al servicio mysql.
- **phpmyadmin:** Interfaz gráfica para administrar la base de datos MySQL.
- **wp_network:** Red compartida por los tres servicios para comunicarse entre sí.

<p align="center"> <img src="images/figura1.png" alt="Figura 1. Arquitectura de contenedores WordPress-MySQL-phpMyAdmin" width="800px"> </p>

### **Paso 2: Levantar los servicios**

Desde la terminal, ubicándose en la carpeta del proyecto, ejecutar::

```bash
docker-compose up -d
```

Esto descarga las imágenes necesarias (si no existen localmente) y crea los tres contenedores interconectados.

Para verificar que estén activos:

```bash
docker ps
```

<p align="center"> <img src="images/figura2.png" alt="Figura 2. Contenedores en ejecución" width="800px"> </p>

### **Paso 3: Acceder a WordPress**

Abrir el navegador y entrar a:

http://localhost:8080

Allí se abrirá el asistente de instalación de WordPress, donde se configuran idioma, título del sitio, usuario y contraseña de administrador.

<p align="center"> <img src="images/figura3.png" alt="Figura 3. Instalador de WordPress" width="800px"> </p>

### **Paso 4: Acceder a phpMyAdmin**

En otra pestaña del navegador, ingresar a:

http://localhost:8081

<p align="center"> <img src="images/figura4.png" alt="Figura 4. phpMyAdmin conectado a MySQL" width="800px"> </p>

### ¿Por qué MySQL no tiene una interfaz gráfica propia? ###

MySQL está diseñado como un motor de bases de datos centrado en el rendimiento, la seguridad y la eficiencia. Por esta razón no incluye una interfaz gráfica integrada, ya que su propósito principal es funcionar como un servicio robusto y liviano que puede ejecutarse en diferentes sistemas operativos y entornos.

## **9. Resultados esperados**

Al finalizar la práctica, el estudiante obtiene:

- Un contenedor WordPress funcional y accesible desde el navegador.
- Un contenedor MySQL que almacene los datos del sitio web.
- Un contenedor phpMyAdmin conectado al mismo MySQL.
- Todos los servicios corriendo en la red `wp_network`.
- Un entorno completamente desplegable mediante un solo comando `docker-compose up -d`.

## **10. Bibliografía**

- Docker Inc. (2024). _Docker Compose Overview_. [https://docs.docker.com/compose/](https://docs.docker.com/compose/)
- WordPress Foundation. (2024). _Developer Resources – WordPress_. [https://developer.wordpress.org/](https://developer.wordpress.org/)
- Kinsta. (2024). _¿Qué es MySQL y Cómo Funciona?_.[https://kinsta.com/es/blog/que-es-mysql/](https://kinsta.com/es/blog/que-es-mysql/)
- Recursos Python. (2024). PyMySQL: Controlador de base de datos MySQL. [https://recursospython.com/guias-y-manuales/pymysql-controlador-base-de-datos-mysql/](https://recursospython.com/guias-y-manuales/pymysql-controlador-base-de-datos-mysql/)
- Sohail, Javerias. (11 de julio 2024). _What and Why of Docker Compose?_. DevOps.dev. [https://blog.devops.dev/what-and-why-of-docker-compose-dc95314c74b8](https://blog.devops.dev/what-and-why-of-docker-compose-dc95314c74b8)
- phpMyAdmin. (2025). _Documentation_. [https://aws.amazon.com/es/what-is/sql/](https://aws.amazon.com/es/what-is/sql/)
- Otro Profe Marco. (2025, Noviembre 9). _Docker Compose y YML_. YouTube. [https://youtu.be/RfMQYsqqsDs?si=IruMftNU15dOcXW8](https://youtu.be/RfMQYsqqsDs?si=IruMftNU15dOcXW8)