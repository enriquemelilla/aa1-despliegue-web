# AA1 - Despliegue de Aplicaciones Web

**Alumno:** Enrique Reyes  
**Ciclo:** Desarrollo de Aplicaciones Web (2º DAW)  
**Asignatura:** Despliegue de Aplicaciones Web  
**Profesor:** Santos Pardos  
**Curso:** 2026-2027  
**Centro:** Centro San Valero - SEAS

**Repositorio GitHub:**  
https://github.com/enriquemelilla/aa1-despliegue-web

---

## Índice

- [Introducción](#introducción)
- [Preparación del entorno](#preparación-del-entorno)
- [Fase 1. Despliegue tradicional de una aplicación MERN](#fase-1-despliegue-tradicional-de-una-aplicación-mern)
- [Fase 2. Despliegue con Docker Compose](#fase-2-despliegue-con-docker-compose)
- [Fase 3. Publicación de una web con dominio y HTTPS](#fase-3-publicación-de-una-web-con-dominio-y-https)
- [Fase 4. Despliegue de Odoo en dos regiones con Route 53](#fase-4-despliegue-de-odoo-en-dos-regiones-con-route-53)
- [Conclusiones](#conclusiones)
- [Referencias](#referencias)

## Introducción

En esta actividad voy a realizar cuatro despliegues de aplicaciones
web utilizando el laboratorio de AWS Academy.

En las dos primeras fases utilizaré la misma aplicación MERN.
Primero instalaré todos sus componentes directamente en una
instancia EC2 y después realizaré el despliegue utilizando
contenedores Docker. De esta forma podré comparar las dos
formas de instalación y comprobar las ventajas e inconvenientes
de cada una.

En la tercera fase publicaré una página web utilizando Nginx,
un dominio y un certificado digital para permitir el acceso
mediante HTTPS.

Por último, desplegaré Odoo en dos regiones diferentes de AWS
y utilizaré Route 53 para acceder a las dos instalaciones
mediante un único nombre de dominio interno.

A lo largo de la memoria iré documentando los pasos realizados,
las configuraciones utilizadas, las pruebas de funcionamiento
y los problemas que me vaya encontrando.

## Preparación del entorno

### Repositorio GitHub

Para realizar la actividad he creado un repositorio público
en GitHub donde guardaré la documentación, los archivos de
configuración y las capturas de las pruebas realizadas.

He organizado el repositorio en diferentes carpetas para
separar el contenido de cada fase y facilitar su consulta.

| Carpeta | Contenido |
|---|---|
| fase1-mern-ec2 | Configuración de la aplicación MERN y Nginx |
| fase2-docker-compose | Dockerfiles y docker-compose.yml |
| fase3-dominio-https | Configuración del sitio web |
| fase4-odoo-multiregion | Scripts y configuración de Odoo |
| evidencias | Capturas de pantalla de cada fase |
| diagramas | Esquemas de la infraestructura |

Para trabajar en local utilizaré Visual Studio Code y Git Bash,
tanto para gestionar el repositorio como para conectarme
por SSH a las instancias de AWS.

También he previsto utilizar un fichero `.gitignore` para
evitar subir al repositorio las claves privadas de AWS,
los ficheros con variables de entorno y las dependencias
de las aplicaciones.

### Planificación de la infraestructura

Para realizar el trabajo dispongo de un laboratorio de
AWS Academy con un crédito inicial de 50 dólares.

Teniendo en cuenta que debo mantener los despliegues hasta
la prueba de autoría, he decidido utilizar cuatro instancias
EC2 distribuidas entre las dos regiones indicadas en el
enunciado.

| Instancia | Región | Uso |
|---|---|---|
| AA1-F1-F3-WEB | us-east-1 | Aplicación MERN y página web con HTTPS |
| AA1-F2-DOCKER | us-east-1 | Aplicación MERN con Docker Compose |
| AA1-F4-ODOO-EAST | us-east-1 | Odoo en Norte de Virginia |
| AA1-F4-ODOO-WEST | us-west-2 | Odoo en Oregón |

Como el enunciado permite utilizar la misma instancia en
las fases 1 y 3, aprovecharé el servidor Nginx de la primera
fase para publicar también la página web de la tercera.

La idea es acceder a la aplicación MERN mediante la IP
elástica y a la página web mediante su dominio, configurando
dos sitios virtuales en Nginx. Así puedo ahorrar una instancia
EC2 y una dirección IP elástica.

Para las tres primeras fases utilizaré Ubuntu Server y
para las dos instalaciones de Odoo utilizaré Amazon Linux 2023,
ya que el script facilitado por el profesor está preparado
para este sistema operativo.

## Fase 1. Despliegue tradicional de una aplicación MERN

### 1.1. Elección de la aplicación

De las aplicaciones propuestas por el profesor he elegido la
número 10, MERN-Todo.

[Repositorio original de MERN-Todo](https://github.com/santos-pardos/MERN-Stack-Guide/tree/main/10-MERN-Todo)

Se trata de una aplicación de gestión de tareas que permite
añadir tareas, consultarlas, marcarlas como completadas y
eliminarlas.

He elegido esta aplicación porque permite realizar las cuatro
operaciones CRUD y comprobar fácilmente si los datos se
mantienen después de reiniciar el servidor.

La aplicación utiliza las siguientes tecnologías:

- MongoDB para almacenar las tareas.
- Express para gestionar las peticiones de la API.
- React para la interfaz de usuario.
- Node.js para ejecutar el backend.

Aunque el enunciado permite utilizar MongoDB Atlas, he decidido
instalar MongoDB en la propia instancia EC2 para realizar
todo el despliegue en el mismo servidor.

### 1.2. Creación de la instancia EC2

Desde AWS Academy he creado una instancia EC2 en la región
de Norte de Virginia con la siguiente configuración:

| Parámetro | Configuración |
|---|---|
| Nombre | AA1-F1-F3-WEB |
| Región | us-east-1 |
| Zona de disponibilidad | us-east-1a |
| Sistema operativo | Ubuntu Server 24.04 LTS |
| Tipo de instancia | t3.small |
| Procesadores virtuales | 2 vCPU |
| Memoria RAM | 2 GiB |
| Grupo de seguridad | SG-AA1-WEB |
| Par de claves | vockey |

He elegido una instancia t3.small porque en ella se ejecutarán
MongoDB, Node.js y Nginx. Además, necesitaré memoria durante
la instalación de las dependencias y la compilación del
frontend.

He utilizado la VPC predeterminada de AWS y una de sus
subredes públicas.

Esta misma instancia se utilizará posteriormente en la fase 3
para alojar la página web con dominio y certificado HTTPS.

### 1.3. Configuración del grupo de seguridad

He creado un grupo de seguridad denominado SG-AA1-WEB
con las siguientes reglas de entrada:

| Servicio | Puerto | Protocolo | Origen |
|---|---|---|---|
| SSH | 22 | TCP | Mi IP pública /32 |
| HTTP | 80 | TCP | 0.0.0.0/0 |

He restringido el acceso SSH a mi dirección IP pública para
administrar el servidor y he permitido el acceso HTTP desde
cualquier dirección para poder acceder a la aplicación desde
el navegador.

No he abierto los puertos 5000 y 27017, correspondientes al
backend y a MongoDB, ya que las comunicaciones entre estos
servicios se realizarán dentro de la propia instancia.

He mantenido la regla de salida predeterminada para permitir
la descarga de paquetes y dependencias desde Internet.

**Configuración del grupo de seguridad**

![Grupo de seguridad](evidencias/fase1/F1_01_grupo_seguridad.jpg)

### 1.4. Asignación de una IP elástica

Una vez creada la instancia he reservado una IP elástica
desde el apartado de red y seguridad de EC2 y la he asociado
a la instancia AA1-F1-F3-WEB.

Al finalizar cada sesión del laboratorio de AWS Academy las
instancias se detienen y su dirección IP pública automática
puede cambiar cuando se vuelven a iniciar.

Con la IP elástica consigo mantener la misma dirección de
acceso al servidor. Esto también me resultará útil en la
fase 3, ya que evitará tener que modificar el registro DNS
del dominio cada vez que inicie el laboratorio.

**Asignación de la IP elástica**

![IP elástica](evidencias/fase1/F1_01_ip_elastica.jpg)

### 1.5. Conexión SSH y comprobaciones iniciales

Para conectarme al servidor he utilizado Git Bash desde
Windows y la clave privada proporcionada por AWS Academy,
correspondiente al par de claves vockey.

He guardado la clave privada en una carpeta independiente
del repositorio para evitar subirla accidentalmente a GitHub.

La conexión se realiza mediante el siguiente comando:

```bash
ssh -i archivo-clave.pem ubuntu@IP_ELASTICA
```

Una vez conectado al servidor he realizado una serie de
comprobaciones antes de comenzar la instalación del software.

```bash
whoami
cat /etc/os-release
nproc
df -h /
cloud-init status --wait
curl -I https://github.com
```

Estos comandos permiten comprobar el usuario con el que
he iniciado sesión, la versión del sistema operativo,
el número de procesadores, el espacio disponible en disco
y el estado de inicialización de la instancia.

También he comprobado la conexión con GitHub, desde donde
descargaré posteriormente el código de la aplicación.

**Comprobaciones iniciales del servidor**

![Comprobaciones del servidor](evidencias/fase1/F1_01_comprobaciones_servidor.jpg)

### 1.6. Instalación del software

Una vez conectado a la instancia mediante SSH, he comenzado
actualizando los paquetes de Ubuntu e instalando las herramientas
necesarias para realizar el despliegue.

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y git curl wget gnupg ca-certificates
```

#### 1.6.1. Instalación de Node.js y npm

Antes de instalar Node.js he revisado el fichero `package.json`
del backend de la aplicación para comprobar las dependencias
que utiliza.

Como la aplicación utiliza Mongoose 9, que requiere una versión
de Node.js igual o superior a la 20.19.0, he decidido instalar
Node.js 24 LTS utilizando el repositorio de NodeSource.

En primer lugar, he creado el directorio donde se almacenará
la clave pública del repositorio y he descargado dicha clave.

```bash
sudo mkdir -p /etc/apt/keyrings

curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key \
| sudo gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg
```

A continuación, he añadido el repositorio de NodeSource para
la versión 24 de Node.js.

```bash
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_24.x nodistro main" \
| sudo tee /etc/apt/sources.list.d/nodesource.list
```

He actualizado nuevamente los repositorios e instalado Node.js.

```bash
sudo apt update
sudo apt install -y nodejs
```

Para comprobar la instalación he utilizado los siguientes
comandos:

```bash
node -v
npm -v
which node
```

Con este método de instalación npm ya viene incluido, por lo
que no ha sido necesario instalarlo por separado.

#### 1.6.2. Instalación de MongoDB

Para la base de datos he instalado MongoDB Community 8.0
siguiendo las instrucciones de su documentación oficial.

Primero he comprobado el nombre de la distribución de Ubuntu
instalada en la instancia.

```bash
lsb_release -cs
```

En mi caso el resultado es `noble`, correspondiente a
Ubuntu 24.04 LTS.

He importado la clave pública de MongoDB y añadido el
repositorio correspondiente a esta distribución.

```bash
curl -fsSL https://pgp.mongodb.com/server-8.0.asc \
| sudo gpg --dearmor -o /usr/share/keyrings/mongodb-server-8.0.gpg
```

```bash
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg] https://repo.mongodb.org/apt/ubuntu noble/mongodb-org/8.0 multiverse" \
| sudo tee /etc/apt/sources.list.d/mongodb-org-8.0.list
```

Una vez añadido el repositorio, he instalado MongoDB.

```bash
sudo apt update
sudo apt install -y mongodb-org
```

Para iniciar el servicio y configurar su arranque automático
he utilizado el siguiente comando:

```bash
sudo systemctl enable --now mongod
```

Posteriormente he comprobado el estado del servicio y las
versiones instaladas del servidor y del cliente de MongoDB.

```bash
sudo systemctl status mongod --no-pager
mongod --version
mongosh --version
```

También he realizado una prueba de conexión a la base de datos
mediante el cliente `mongosh`.

```bash
mongosh --quiet --eval 'db.runCommand({ping:1})'
```

Obteniendo como respuesta:

```text
{ ok: 1 }
```

Por último, he comprobado la dirección y el puerto en los que
está escuchando MongoDB.

```bash
sudo ss -lntp | grep 27017
```

MongoDB escucha en `127.0.0.1:27017`, por lo que solamente
acepta conexiones locales. Como el backend estará instalado
en la misma instancia, no necesito habilitar el acceso a la
base de datos desde el exterior.

#### 1.6.3. Instalación de Nginx

Para el servidor web he utilizado Nginx, que posteriormente
configuraré para servir los archivos del frontend y actuar
como proxy inverso hacia el backend.

La instalación la he realizado directamente desde los
repositorios de Ubuntu.

```bash
sudo apt install -y nginx
```

Al igual que con MongoDB, he configurado el servicio para
que se inicie automáticamente al arrancar la instancia.

```bash
sudo systemctl enable --now nginx
```

He comprobado el estado del servicio, la versión instalada
y la sintaxis de su configuración.

```bash
sudo systemctl status nginx --no-pager
nginx -v
sudo nginx -t
```

Para comprobar que el servidor web responde correctamente
he realizado una petición HTTP desde la propia instancia.

```bash
curl -I http://localhost
```

También he accedido desde el navegador utilizando la IP
elástica de la instancia, comprobando que se muestra la
página de bienvenida predeterminada de Nginx.

#### 1.6.4. Comprobación del software instalado

Una vez finalizadas las instalaciones, he realizado una
comprobación conjunta de las versiones instaladas, el estado
de los servicios y los puertos utilizados.

```bash
lsb_release -ds
git --version
node -v
npm -v
mongod --version | head -1
mongosh --version
nginx -v
systemctl is-active mongod
systemctl is-enabled mongod
systemctl is-active nginx
systemctl is-enabled nginx
mongosh --quiet --eval 'db.runCommand({ping:1})'
sudo ss -lntp | grep -E ':(80|27017)\b'
```

Con `is-active` he comprobado que los servicios se encuentran
en ejecución y con `is-enabled` que están configurados para
iniciarse automáticamente cuando arranque el servidor.

Esta última comprobación es importante porque al finalizar
la sesión de AWS Academy las instancias se detienen y necesito
que los servicios vuelvan a funcionar cuando inicie una
nueva sesión del laboratorio.

**Comprobación del software instalado y estado de los servicios**

![Software instalado](evidencias/fase1/F1_02_software_instalado.jpg)

### 1.7. Descarga y análisis de la aplicación MERN-Todo

Una vez instalado el software necesario, he creado un
directorio dentro de `/opt` para almacenar el código de
la aplicación.

```bash
cd /opt
sudo mkdir -p /opt/mern-todo
sudo chown ubuntu:ubuntu /opt/mern-todo
cd /opt/mern-todo
```

He cambiado el propietario del directorio al usuario ubuntu
para poder descargar el código e instalar las dependencias
sin necesidad de utilizar permisos de administrador.

Como el repositorio del profesor contiene 20 aplicaciones
y solamente necesito una de ellas, he utilizado la opción
Sparse Checkout de Git para descargar únicamente el contenido
de la aplicación seleccionada y los archivos de la raíz
del repositorio.

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/santos-pardos/MERN-Stack-Guide.git .
```

```bash
git sparse-checkout set 10-MERN-Todo
```

He comprobado el contenido descargado y la versión del
repositorio utilizada.

```bash
ls -la
ls -la 10-MERN-Todo/
git log -1 --oneline
```

El commit del repositorio original utilizado para este
despliegue es `bdb83d3`.

[Consultar versión del código original](https://github.com/santos-pardos/MERN-Stack-Guide/tree/bdb83d3/10-MERN-Todo)

Antes de comenzar la configuración he revisado las
instrucciones del README y los principales archivos de
la aplicación.

```bash
cd /opt/mern-todo/10-MERN-Todo
cat README.md

cd backend
cat package.json
cat index.js

cd ../frontend
cat package.json
head -30 src/App.jsx
```

La aplicación está dividida en dos directorios:

- `backend`, donde se encuentra el servidor Node.js,
  las rutas de la API y el modelo de datos de MongoDB.
- `frontend`, donde se encuentra la interfaz desarrollada
  con React y la configuración de Vite.

Al revisar el código he comprobado que el backend utiliza
el puerto 5000 y que la base de datos se llama `mern_todo`.

También he observado que el frontend está configurado
inicialmente para realizar las peticiones a
`http://localhost:5000/api/todos`.

Esta configuración funciona cuando se ejecuta la aplicación
en local, pero al acceder desde otro ordenador el navegador
intentaría conectarse a su propio localhost. Por este motivo,
más adelante modificaré esta dirección para realizar las
peticiones a través de Nginx.

### 1.8. Configuración del backend como servicio

#### 1.8.1. Instalación de las dependencias

He accedido al directorio del backend para instalar las
dependencias necesarias.

```bash
cd /opt/mern-todo/10-MERN-Todo/backend
ls -la
npm ci --omit=dev
```

He utilizado `npm ci` porque el proyecto ya dispone de un
fichero `package-lock.json`. De esta forma se instalan las
versiones de las dependencias registradas en dicho fichero.

Con la opción `--omit=dev` se excluyen las dependencias
destinadas exclusivamente al desarrollo.

Para comprobar las dependencias instaladas he ejecutado:

```bash
npm list --depth=0
```

| Dependencia | Versión | Función |
|---|---|---|
| cors | 2.8.6 | Gestión de peticiones entre distintos orígenes |
| dotenv | 17.4.2 | Carga de variables de entorno |
| express | 5.2.1 | Gestión de las peticiones HTTP |
| mongoose | 9.9.1 | Conexión y operaciones con MongoDB |

#### 1.8.2. Configuración de las variables de entorno

Uno de los requisitos de la actividad es mantener la
configuración del backend fuera del código de la aplicación.

Para ello he creado un directorio dentro de `/etc` y un
fichero denominado `backend.env`.

```bash
sudo mkdir -p /etc/mern-todo
sudo nano /etc/mern-todo/backend.env
```

El contenido del fichero es el siguiente:

```dotenv
NODE_ENV=production
PORT=5000
HOST=127.0.0.1
MONGO_URI=mongodb://127.0.0.1:27017/mern_todo
```

| Variable | Función |
|---|---|
| NODE_ENV | Establece el entorno de producción |
| PORT | Puerto utilizado por el backend |
| HOST | Dirección de escucha del backend |
| MONGO_URI | Cadena de conexión a MongoDB |

Al encontrarse MongoDB instalado en la misma instancia
he utilizado la dirección 127.0.0.1 para establecer la
conexión.

Posteriormente he asignado el fichero al usuario root y
he restringido sus permisos de lectura y escritura.

```bash
sudo chown root:root /etc/mern-todo/backend.env
sudo chmod 600 /etc/mern-todo/backend.env
sudo ls -l /etc/mern-todo/
```

De esta forma puedo modificar la configuración del servidor
sin tener que editar el código de la aplicación.



#### 1.8.3. Modificación del fichero index.js

Al revisar el código original he observado que el backend
permite configurar el puerto mediante una variable de
entorno, pero no especifica la interfaz de red en la que
debe escuchar.

Antes de modificar el fichero he realizado una copia de
seguridad.

```bash
cp index.js index.js.original
nano index.js
```

El código original era el siguiente:

```javascript
app.listen(PORT, () => {
    console.log(`Backend running on http://localhost:${PORT}`);
});
```

Lo he sustituido por:

```javascript
const HOST = process.env.HOST || '127.0.0.1';

app.listen(PORT, HOST, () => {
    console.log(`Backend running on http://${HOST}:${PORT}`);
});
```

Con este cambio puedo configurar la dirección de escucha
mediante la variable HOST y limitar el acceso al backend
a las conexiones locales.

Aunque el grupo de seguridad de AWS ya impide el acceso
externo al puerto 5000, he preferido restringir también
la dirección de escucha desde la propia aplicación.

Además, esta modificación me permitirá reutilizar el código
en la fase de Docker cambiando el valor de la variable HOST.

Para comprobar que no había errores de sintaxis y revisar
los cambios realizados he utilizado los siguientes comandos:

```bash
node --check index.js
git diff index.js
```



#### 1.8.4. Creación del servicio systemd

Si inicio el backend directamente con `node index.js`,
su ejecución queda vinculada a la sesión de terminal y
tendría que iniciarlo nuevamente al reiniciar la instancia.

Para solucionar esto he creado un servicio de systemd que
se encargará de iniciar y gestionar el backend.

```bash
sudo nano /etc/systemd/system/mern-todo.service
```

El contenido del servicio es el siguiente:

```ini
[Unit]
Description=Backend MERN Todo - AA1 Despliegue Web
After=network.target mongod.service
Wants=mongod.service

[Service]
Type=simple
User=ubuntu
Group=ubuntu
WorkingDirectory=/opt/mern-todo/10-MERN-Todo/backend
EnvironmentFile=/etc/mern-todo/backend.env
ExecStart=/usr/bin/node index.js
Restart=on-failure
RestartSec=5
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

Las principales opciones que he configurado son:

| Directiva | Finalidad |
|---|---|
| After | Establecer el orden de arranque respecto a MongoDB y la red |
| Wants | Solicitar el inicio de MongoDB |
| User y Group | Ejecutar la aplicación con el usuario ubuntu |
| WorkingDirectory | Indicar el directorio del backend |
| EnvironmentFile | Cargar las variables de entorno externas |
| ExecStart | Ejecutar el servidor Node.js |
| Restart | Reiniciar el proceso en caso de fallo |
| RestartSec | Esperar cinco segundos antes de reiniciarlo |
| NoNewPrivileges | Impedir que el proceso adquiera nuevos privilegios |
| PrivateTmp | Utilizar un directorio temporal privado |
| WantedBy | Asociar el servicio al arranque normal del sistema |



#### 1.8.5. Activación y comprobación del servicio

Una vez creado el fichero he comprobado su configuración
y recargado las definiciones de systemd.

```bash
sudo systemd-analyze verify /etc/systemd/system/mern-todo.service
sudo systemctl daemon-reload
```

Posteriormente he habilitado e iniciado el servicio.

```bash
sudo systemctl enable --now mern-todo
```

Para comprobar su funcionamiento y consultar los registros
he utilizado los siguientes comandos:

```bash
sudo systemctl status mern-todo --no-pager
systemctl is-enabled mern-todo
systemctl is-active mern-todo
sudo journalctl -u mern-todo -n 15 --no-pager
```

También he comprobado que el backend escucha únicamente
en la dirección local y en el puerto configurado.

```bash
sudo ss -lntp | grep 5000
```

Por último, he realizado una petición directamente a la
API para comprobar la comunicación entre Node.js y MongoDB.

```bash
curl -i http://127.0.0.1:5000/api/todos
```

La API devuelve una respuesta HTTP 200 y un array vacío
`[]`, ya que todavía no he creado ninguna tarea.

Con esta prueba he comprobado el funcionamiento del backend
antes de configurar el frontend y el proxy inverso de Nginx.

**Backend funcionando como servicio y comprobación de la API**

![Backend como servicio](evidencias/fase1/F1_03_backend_servicio.jpg)

## Fase 2. Despliegue con Docker Compose

Pendiente de realizar.

## Fase 3. Publicación de una web con dominio y HTTPS

Pendiente de realizar.

## Fase 4. Despliegue de Odoo en dos regiones con Route 53

Pendiente de realizar.

## Conclusiones

Pendiente de completar una vez realizadas las cuatro fases.

## Referencias

- [Repositorio MERN-Stack-Guide](https://github.com/santos-pardos/MERN-Stack-Guide)
- [Repositorio Website Templates](https://github.com/santos-pardos/website-templates)
- [Repositorio Odoo-Aws](https://github.com/santos-pardos/Odoo-Aws)
- [Documentación de AWS](https://docs.aws.amazon.com/)
