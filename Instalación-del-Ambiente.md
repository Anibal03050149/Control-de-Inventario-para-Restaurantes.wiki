## Instalación del Ambiente

#### 1. Clonar el repositorio
git clone https://github.com/usuario/proyecto-tradicion-poblana.git
cd proyecto-tradicion-poblana

#### 2. Configurar ambiente de desarrollo

Requisitos previos:
* Instalar Java 17
* Instalar SQLSERVER
* Crear la base de datos:

CREATE DATABASE tradicion_poblana;

#### 3. Configurar archivo application.properties

spring.datasource.url=jdbc:mysql://localhost:3306/tradicion_poblana
spring.datasource.username=root
spring.datasource.password=TU_PASSWORD

security.jwt.secret=CAMBIAR_SECRET

#### 4. Ejecutar el proyecto

mvn spring-boot:run

#### 5. Ejecutar pruebas manualmente

mvn test

#### 6. Implementación en producción

Local
Generar JAR:

mvn clean package
java -jar target/inventario-ventas.jar

Heroku / Railway / Render:
* Crear aplicación
* Subir JAR o conectar repositorio
* Configurar variables de entorno
* Conectar base de datos
