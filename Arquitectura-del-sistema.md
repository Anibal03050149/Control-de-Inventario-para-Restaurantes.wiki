```mermaid
requirementDiagram

    requirement test_req {
    id: 1
    text: the test text.
    risk: high
    verifymethod: test
    }

    element test_entity {
    type:Frontend 
    }

   Frontend (HTML - CSS - JS - Bootstrap - Tablet UI)   -  satisfies -> Backend API (Java 17 – Spring Boot – Maven              
     Control de inventario, ventas y reportes ) - satisfies -> Base de Datos (SQL Server, tablas: Insumos, Platillos, Entradas, Salidas, 
 Historial, Usuarios, Roles )


* Servidor de aplicación: Spring Boot / Tomcat
* BD: MySQL local o en la nube (Railway, AWS RDS, ClearDB)
* CI/CD: TravisCI / GitHub Actions

