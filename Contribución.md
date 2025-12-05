## FLUJO DE TRABAJO GITFLOW

#### Ramas principales:

* master → versión estable
* develop → integración de nuevas funcionalidades

#### Proceso para contribuir

1. Clonar repositorio:

git clone https://github.com/usuario/proyecto.git


2. Crear un branch:

git checkout -b feature/nueva-funcionalidad


3. Hacer commits:

git commit -m "Descripción del cambio"


4. Subir branch:

git push origin feature/nueva-funcionalidad


5. Crear Pull Request hacia develop

6. Esperar revisión

7. Merge → Beta

8. Versiones aprobadas pasan a GA (General Availability)