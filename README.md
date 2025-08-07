# Crear tu Primera Base de Datos en PostgreSQL usando Docker y DataGrip
## 🚀 Comando para ejecutar Docker con PostgreSQL

### Para iniciar un contenedor de PostgreSQL usando Docker, ejecuta el siguiente comando en tu terminal:
##### docker run --name postgres-db -e POSTGRES_PASSWORD=1726 -p 5432:5432 -d postgres
- Edita los datos como Postgres , que es el nombre del contenedor, asi mismo ma contraseña por una que te recuerdes en todo momento
- s guido ejecuta El siguiente comando que permite verificar si el contenedor esta activo
#### docker ps

### 🛠️ Explicación del comando:
#### Parte del comando y sus funciones                  
- docker run: Ejecuta un nuevo contenedor.
- --name postgres-db: Asigna el nombre postgres-db al contenedor.
- -e POSTGRES_PASSWORD=1726: Define la contraseña del usuario postgres.
- -p 5432:5432: Mapea el puerto 5432 del contenedor al puerto 5432 del host.
- -d: Ejecuta el contenedor en segundo plano (modo "detached").
- postgres :	Imagen oficial de PostgreSQL desde Docker Hub.
### ---------------------------------------------------------------------------------------------------------------
### 🛠️Pasos para configurar DataGrip
- Abre DataGrip.

- Haz clic en + (Add) en el panel izquierdo > Data Source > PostgreSQL.

- Completa los campos de conexión:

#### Host	--> localhost
#### Port	--> 5432
#### User	--> postgres
#### Password --> 	1726
#### Database--> postgres

Haz clic en Test Connection  para verificar la conexi{on Entre el contenedor de docker y Data.
Si es necesario, permite la descarga de los drivers.
Finalmente, haz clic en OK.

### 🛠️ Creación de la base de datos PostgreSQL desde DataGrip
#### Una vez conectado, despliega la conexión postgres en el panel izquierdo.

- Haz clic derecho sobre postgres (la base de datos predeterminada).

- Selecciona: New > Database.

- Escribe el nombre de la nueva base de datos (por ejemplo: mibase o BaseDatos).

- Haz clic en OK.
