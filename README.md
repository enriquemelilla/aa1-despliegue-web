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

### 1.9. Configuración y compilación del frontend

Una vez comprobado el funcionamiento del backend he comenzado
con la configuración del frontend de la aplicación.

En primer lugar, he accedido a su directorio y revisado el
contenido del fichero `package.json`.

```bash
cd /opt/mern-todo/10-MERN-Todo/frontend
ls -la
cat package.json
```

La aplicación utiliza React y Vite. Dentro del fichero
`package.json` se encuentran definidos los siguientes scripts:

```json
"scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
}
```

En este caso utilizaré `npm run build` para generar los
archivos que posteriormente publicaré mediante Nginx.

De esta forma no necesito mantener en ejecución el servidor
de desarrollo de Vite ni abrir el puerto 5173 en el grupo
de seguridad de AWS.

#### 1.9.1. Instalación de las dependencias

Durante el proceso de compilación he encontrado el siguiente
error:

```text
sh: 1: vite: not found
```

Al revisar el fichero `package.json` he comprobado que Vite
se encuentra dentro de las dependencias de desarrollo
`devDependencies`.

Aunque el objetivo es desplegar la aplicación en producción,
estas dependencias son necesarias para realizar la compilación
del frontend.

Para solucionar el problema he realizado nuevamente la
instalación incluyendo expresamente las dependencias de
desarrollo.

```bash
npm ci --include=dev
```

Posteriormente he comprobado las versiones instaladas y la
disponibilidad de Vite.

```bash
npm list --depth=0
npx --no-install vite --version
```

Las versiones instaladas han sido las siguientes:

| Dependencia | Versión |
|---|---|
| React | 18.3.1 |
| React DOM | 18.3.1 |
| Vite | 5.4.21 |
| @vitejs/plugin-react | 4.7.0 |

Durante la instalación npm también ha informado de cuatro
vulnerabilidades en el conjunto de dependencias. He evitado
aplicar actualizaciones forzadas que pudieran modificar las
versiones originales del proyecto, quedando pendiente revisar
el alcance de estos avisos.

#### 1.9.2. Modificación de la dirección de la API

Al revisar el fichero `src/App.jsx` he comprobado que la
dirección utilizada para realizar las peticiones al backend
era la siguiente:

```javascript
const API_URL = 'http://localhost:5000/api/todos';
```

El problema de esta configuración es que, al acceder a la
aplicación desde otro equipo, el navegador interpreta
`localhost` como el propio ordenador del usuario.

Por tanto, intentaría realizar las peticiones al puerto 5000
del equipo desde el que se está accediendo a la aplicación.

Para solucionarlo he utilizado una ruta relativa, de forma
que las peticiones se realicen al mismo servidor desde el
que se ha descargado el frontend.

```javascript
const API_URL = '/api/todos';
```

Para localizar y modificar esta configuración he utilizado
los siguientes comandos:

```bash
grep -n "API_URL" src/App.jsx
cp src/App.jsx src/App.jsx.original
nano src/App.jsx
```

Durante las comprobaciones de la primera compilación he
detectado que la dirección original seguía apareciendo en
el fichero JavaScript generado.

```bash
grep -rlF 'http://localhost:5000' /var/www/mern-todo/assets/
```

El comando devolvió el siguiente fichero:

```text
/var/www/mern-todo/assets/index-SOBPOSed.js
```

He revisado nuevamente el código fuente, corregido la
dirección de la API y comprobado los cambios respecto al
código original del profesor.

```bash
head -10 src/App.jsx
git diff src/App.jsx
grep -rnF 'localhost:5000' src/
```

Con esta modificación será Nginx quien se encargue de
reenviar las peticiones de la API al servidor Node.js.

#### 1.9.3. Compilación del frontend

Una vez corregidos los problemas anteriores he vuelto a
compilar la aplicación.

```bash
npm run build
```

El resultado obtenido ha sido el siguiente:

```text
vite v5.4.21 building for production...

30 modules transformed.

dist/index.html                  0.32 kB
dist/assets/index-BmyKfkRD.js  144.61 kB

built in 1.19s
```

Vite ha generado un directorio denominado `dist` que contiene
los archivos necesarios para publicar la aplicación.

He comprobado su contenido mediante los siguientes comandos:

```bash
ls -la dist/
ls -lh dist/assets/
```

Antes de volver a publicar los archivos he comprobado que
la dirección anterior del backend ya no aparecía en la
nueva compilación.

```bash
grep -rlF 'http://localhost:5000' dist/assets/
```

En esta ocasión el comando no ha devuelto ningún resultado.

También he observado que Vite ha generado un fichero
JavaScript con un nombre diferente al de la primera
compilación.

| Compilación | Archivo generado |
|---|---|
| Primera | index-SOBPOSed.js |
| Definitiva | index-BmyKfkRD.js |

Esto se debe a que Vite incluye en el nombre del archivo
un identificador relacionado con su contenido, lo que
permite evitar que el navegador siga utilizando una versión
anterior almacenada en caché cuando se modifica la aplicación.

#### 1.9.4. Publicación de los archivos del frontend

Para publicar la aplicación he creado un directorio
independiente dentro de `/var/www`.

```bash
sudo mkdir -p /var/www/mern-todo
```

He copiado el contenido generado por Vite en dicho directorio.

```bash
sudo cp -r dist/. /var/www/mern-todo/
```

De esta forma solamente se publican los archivos necesarios
para ejecutar el frontend, manteniendo el código fuente y
las dependencias fuera del directorio público del servidor web.

Posteriormente he configurado el propietario y los permisos
de los archivos y directorios.

```bash
sudo chown -R root:www-data /var/www/mern-todo
sudo find /var/www/mern-todo -type d -exec chmod 755 {} \;
sudo find /var/www/mern-todo -type f -exec chmod 644 {} \;
```

| Elemento | Propietario | Grupo | Permisos |
|---|---|---|---|
| Directorios | root | www-data | 755 |
| Archivos | root | www-data | 644 |

Con estos permisos Nginx puede acceder a los directorios
y leer los archivos sin necesidad de disponer de permisos
de escritura sobre ellos.

He comprobado el contenido publicado y los permisos de
lectura del usuario utilizado por Nginx.

```bash
ls -la /var/www/mern-todo/
ls -lh /var/www/mern-todo/assets/

sudo -u www-data test -r /var/www/mern-todo/index.html && echo "Nginx puede leer index.html"
```

Finalmente he comprobado que el fichero `index.html` hace
referencia al JavaScript generado en la última compilación.

```bash
cat /var/www/mern-todo/index.html
```

También he comprobado la presencia de la nueva ruta de la API.

```bash
grep -roF '/api/todos' /var/www/mern-todo/assets/ | head
```

### 1.10. Configuración de Nginx como proxy inverso

Una vez publicados los archivos del frontend y comprobado
el funcionamiento del backend, he configurado Nginx para
que sea el único punto de entrada a la aplicación desde
Internet.

La finalidad es que el usuario pueda acceder tanto a la
interfaz de React como a las funcionalidades del backend
utilizando la misma dirección IP y el mismo puerto.

#### 1.10.1. Creación del sitio virtual

En primer lugar, he comprobado los sitios disponibles y
los sitios activos de Nginx.

```bash
ls -la /etc/nginx/sites-available/
ls -la /etc/nginx/sites-enabled/
```

Inicialmente se encontraba habilitado el sitio predeterminado
de Nginx, que mostraba su página de bienvenida.

He creado un nuevo fichero de configuración para la
aplicación MERN-Todo.

```bash
sudo nano /etc/nginx/sites-available/mern-todo
```

El contenido del fichero es el siguiente:

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name _;

    root /var/www/mern-todo;
    index index.html;

    access_log /var/log/nginx/mern-todo-access.log;
    error_log /var/log/nginx/mern-todo-error.log;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /api/ {
        proxy_pass http://127.0.0.1:5000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

He configurado MERN-Todo como sitio predeterminado mediante
la directiva `default_server`, ya que accederé a la aplicación
utilizando la IP elástica de la instancia.

Esto también me permitirá añadir posteriormente otro sitio
virtual en la fase 3, utilizando un nombre de dominio
diferente dentro del mismo servidor.

Las principales directivas utilizadas son las siguientes:

| Directiva | Función |
|---|---|
| listen 80 | Escuchar las peticiones HTTP |
| default_server | Establecer el sitio predeterminado |
| root | Indicar el directorio de publicación |
| index | Establecer el documento inicial |
| access_log | Registrar las peticiones recibidas |
| error_log | Registrar los errores del sitio |
| try_files | Comprobar la existencia de archivos y directorios |
| proxy_pass | Reenviar las peticiones al backend |
| proxy_set_header | Enviar información de la petición original al backend |

#### 1.10.2. Configuración del frontend

Para servir los archivos de React he utilizado el siguiente
bloque:

```nginx
location / {
    try_files $uri $uri/ /index.html;
}
```

Nginx comprueba si existe el archivo o directorio solicitado.
En caso contrario devuelve el fichero `index.html`.

Esta configuración permite que React pueda gestionar las
rutas de la aplicación y evita errores 404 al recargar
directamente una ruta gestionada por el frontend.

#### 1.10.3. Configuración del proxy inverso

Para las peticiones dirigidas a la API he utilizado la
directiva `proxy_pass`.

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:5000;
}
```

De esta forma, cuando el navegador realiza una petición
a `/api/todos`, Nginx la reenvía internamente al servidor
Node.js que está escuchando en el puerto 5000.

He dejado la dirección de `proxy_pass` sin una barra final
después del puerto para conservar la ruta completa
`/api/todos` que espera el backend.

El recorrido de las peticiones queda de la siguiente manera:

| Petición recibida | Destino |
|---|---|
| / | /var/www/mern-todo/index.html |
| /assets/ | Archivos estáticos generados por Vite |
| /api/todos | http://127.0.0.1:5000/api/todos |

Con esta configuración el navegador solamente necesita
comunicarse con Nginx mediante el puerto 80. Tanto Node.js
como MongoDB permanecen accesibles únicamente desde la
propia instancia.

#### 1.10.4. Activación del sitio virtual

He deshabilitado el sitio predeterminado de Nginx eliminando
su enlace simbólico.

```bash
sudo unlink /etc/nginx/sites-enabled/default
```

Posteriormente he creado un enlace simbólico hacia el nuevo
fichero de configuración.

```bash
sudo ln -s /etc/nginx/sites-available/mern-todo /etc/nginx/sites-enabled/mern-todo
```

He comprobado que el nuevo sitio se encontraba habilitado.

```bash
ls -la /etc/nginx/sites-enabled/
```

Antes de aplicar los cambios he comprobado que la
configuración de Nginx no contenía errores de sintaxis.

```bash
sudo nginx -t
```

Una vez validada la configuración, he recargado el servicio.

```bash
sudo systemctl reload nginx
```

He utilizado `reload` para aplicar la nueva configuración
sin tener que detener completamente el servidor web.

#### 1.10.5. Comprobación del funcionamiento

Para comprobar el funcionamiento del frontend he realizado
una petición HTTP al servidor web.

```bash
curl -I http://127.0.0.1/
```

Posteriormente he realizado una petición directamente
al backend.

```bash
curl -i http://127.0.0.1:5000/api/todos
```

Por último, he realizado la misma petición utilizando
Nginx como intermediario.

```bash
curl -i http://127.0.0.1/api/todos
```

Con estas pruebas he podido comprobar por separado el
funcionamiento del servidor web, del backend y del proxy
inverso.

| Prueba | Resultado obtenido |
|---|---|
| Acceso al frontend | HTTP 200 OK |
| Acceso directo al backend | HTTP 200 OK |
| Acceso al backend mediante Nginx | HTTP 200 OK |

**Configuración de Nginx y comprobación del proxy inverso**

![Configuración de Nginx](evidencias/fase1/F1_04_configuracion_nginx.jpg)

### 1.11. Pruebas de funcionamiento de la aplicación

Una vez configurado Nginx y comprobada la comunicación con
el backend, he accedido a la aplicación desde el navegador
utilizando la IP elástica de la instancia EC2.

Para comprobar el funcionamiento de la aplicación he realizado
las cuatro operaciones CRUD, utilizando también las herramientas
de desarrollador del navegador para consultar las peticiones
HTTP realizadas al servidor.

#### 1.11.1. Pruebas CRUD

**Creación de tareas (CREATE)**

He comenzado añadiendo varias tareas desde el formulario
de la aplicación mediante el botón Add.

Cada vez que se añade una tarea, el frontend realiza una
petición POST a la ruta `/api/todos`. Nginx reenvía la
petición al backend y este se encarga de guardar el nuevo
documento en MongoDB mediante Mongoose.

**Consulta de tareas (READ)**

Después de introducir las tareas he recargado la página
para comprobar que los datos almacenados se recuperaban
correctamente.

Al cargar la aplicación se realiza una petición GET a la
ruta `/api/todos` para obtener las tareas existentes en
la base de datos.

**Modificación de tareas (UPDATE)**

Para comprobar la modificación de los datos he pulsado
sobre el texto de una tarea para marcarla como completada
y posteriormente he vuelto a pulsar sobre ella para
devolverla a su estado inicial.

En las herramientas de desarrollador del navegador se
pueden observar las dos peticiones PUT realizadas sobre
el mismo identificador, ambas con respuesta HTTP 200.

Cada una de estas operaciones modifica el valor del campo
booleano `completed` del documento correspondiente en MongoDB.

De esta forma he comprobado que es posible modificar el
estado de las tareas en ambos sentidos.

**Eliminación de tareas (DELETE)**

Por último, he eliminado una de las tareas mediante el
botón Delete y he vuelto a recargar la página para
comprobar que la tarea eliminada no volvía a aparecer.

Las operaciones realizadas se corresponden con las
siguientes peticiones HTTP:

| Operación | Método HTTP | Ruta de la API |
|---|---|---|
| Crear una tarea | POST | /api/todos |
| Consultar las tareas | GET | /api/todos |
| Modificar el estado | PUT | /api/todos/:id |
| Eliminar una tarea | DELETE | /api/todos/:id |

Todas estas peticiones se realizan a través de Nginx,
sin necesidad de acceder directamente al puerto 5000
del backend desde el navegador.

**Aplicación MERN-Todo funcionando desde el navegador**

![Aplicación MERN-Todo](evidencias/fase1/F1_05_aplicacion_web.jpg)

#### 1.11.2. Comprobación de los datos en MongoDB

Además de realizar las pruebas desde el navegador, he
querido comprobar directamente en MongoDB que las tareas
se estaban almacenando correctamente y que las modificaciones
realizadas desde la aplicación quedaban reflejadas en la
base de datos.

Desde la terminal del servidor he accedido al cliente de
MongoDB.

```bash
mongosh
```

Una vez dentro he consultado las bases de datos existentes.

```javascript
show dbs
```

Entre ellas aparece la base de datos `mern_todo`, que es
la que había indicado anteriormente en el fichero de
variables de entorno del backend.

No ha sido necesario crear manualmente la base de datos
ni la colección, ya que se han generado al utilizar la
aplicación.

He seleccionado la base de datos y consultado sus colecciones.

```javascript
use mern_todo
show collections
```

Para consultar todos los documentos almacenados en la
colección `todos` he utilizado:

```javascript
db.todos.find()
```

Cada tarea se almacena como un documento que contiene,
entre otros, los siguientes campos:

| Campo | Descripción |
|---|---|
| _id | Identificador único del documento |
| text | Texto de la tarea |
| completed | Estado de la tarea |
| createdAt | Fecha de creación |
| updatedAt | Fecha de última modificación |
| __v | Campo de versión utilizado por Mongoose |

Para visualizar únicamente el texto de las tareas y su
estado he realizado la siguiente consulta:

```javascript
db.todos.find({}, { _id: 0, text: 1, completed: 1 })
```

También he utilizado las siguientes consultas para comprobar
el número de tareas almacenadas, diferenciando las que
están completadas de las que continúan pendientes.

```javascript
db.todos.countDocuments()
```

```javascript
db.todos.countDocuments({ completed: true })
```

```javascript
db.todos.countDocuments({ completed: false })
```

De esta forma he podido comparar los datos que aparecen
en el navegador con los documentos almacenados directamente
en MongoDB, comprobando el funcionamiento conjunto del
frontend, el backend y la base de datos.

Para finalizar la sesión de MongoDB he utilizado:

```javascript
exit
```

**Comprobación de las tareas almacenadas en MongoDB**

![Comprobación de la base de datos](evidencias/fase1/F1_05_base_datos.jpg)

### 1.12. Prueba de persistencia y arranque automático

Para finalizar esta primera fase he realizado una prueba
de reinicio de la instancia EC2, con el objetivo de comprobar
que los servicios se inician automáticamente y que los datos
almacenados en MongoDB se conservan.

Antes del reinicio había dejado cuatro tareas almacenadas
en la aplicación después de realizar las pruebas CRUD.

Desde la terminal SSH he ejecutado el siguiente comando:

```bash
sudo reboot
```

Al reiniciar la instancia se ha cerrado la conexión SSH,
por lo que he esperado a que el servidor volviera a estar
disponible y me he conectado nuevamente utilizando la misma
IP elástica y la clave privada de AWS Academy.

#### 1.12.1. Comprobación del reinicio

Para verificar que la instancia se había reiniciado he
consultado la fecha y hora del sistema, el momento del último
arranque y el tiempo que llevaba funcionando el servidor.

```bash
date
uptime -s
uptime -p
```

| Comando | Función |
|---|---|
| date | Mostrar la fecha y hora actual |
| uptime -s | Mostrar la fecha y hora del último arranque |
| uptime -p | Mostrar el tiempo transcurrido desde el arranque |

#### 1.12.2. Comprobación del arranque automático de los servicios

Sin iniciar manualmente ninguno de los servicios, he comprobado
el estado de MongoDB, Node.js y Nginx.

Para evitar ejecutar los mismos comandos individualmente
para cada servicio he utilizado un bucle en Bash.

```bash
for servicio in mongod mern-todo nginx; do
    echo "$servicio"
    systemctl is-active "$servicio"
    systemctl is-enabled "$servicio"
done
```

Los resultados obtenidos han sido los siguientes:

| Servicio | Estado | Arranque automático |
|---|---|---|
| mongod | active | enabled |
| mern-todo | active | enabled |
| nginx | active | enabled |

Los tres servicios se han iniciado automáticamente después
del reinicio de la instancia, sin necesidad de ejecutar
ningún comando adicional para arrancarlos.

#### 1.12.3. Comprobación del frontend y del backend

Una vez comprobado el estado de los servicios he realizado
una petición HTTP al servidor web.

```bash
curl -sI http://127.0.0.1/ | head -3
```

También he comprobado el funcionamiento de la API a través
del proxy inverso de Nginx.

```bash
curl -s -o /dev/null -w "HTTP %{http_code}\n" http://127.0.0.1/api/todos
```

En ambos casos he obtenido una respuesta HTTP 200, comprobando
que tanto el servidor web como el backend se encuentran
operativos después del reinicio.

#### 1.12.4. Comprobación de la persistencia de los datos

Para comprobar que los datos se habían conservado he realizado
una consulta directamente sobre la colección `todos` de la
base de datos `mern_todo`.

En esta ocasión he utilizado la opción `--eval` de mongosh
para ejecutar la consulta directamente desde la terminal
de Linux, sin necesidad de entrar en la consola interactiva
de MongoDB.

```bash
mongosh mern_todo --quiet --eval 'db.todos.find({}, {_id:0,text:1,completed:1}).toArray()'
```

También he comprobado el número total de documentos
almacenados.

```bash
mongosh mern_todo --quiet --eval 'db.todos.countDocuments()'
```

El resultado obtenido coincide con las cuatro tareas que
había dejado almacenadas antes de reiniciar la instancia.

| Tarea |
|---|
| AA1 - Configurar servidor EC2 |
| AA1 - Instalar MongoDB y Node.js |
| AA1 - Configurar Nginx |
| AA1 - Comprobar persistencia tras reinicio |

Finalmente he vuelto a acceder a la aplicación desde el
navegador utilizando la IP elástica y he comprobado que
las tareas continuaban disponibles.

Los datos se conservan porque MongoDB almacena la información
en el disco de la instancia. Al reiniciar el servidor se
detienen los procesos que están en ejecución, pero se
mantiene el contenido del volumen EBS.

**Comprobación del reinicio, arranque automático y persistencia de los datos**

![Persistencia y reinicio](evidencias/fase1/F1_06_persistencia_reinicio.jpg)

### 1.13. Resultado final de la fase 1

Una vez realizadas las pruebas he conseguido desplegar
la aplicación MERN-Todo en una instancia EC2 con Ubuntu
Server, instalando y configurando manualmente todos sus
componentes.

La configuración final del servidor es la siguiente:

| Componente | Configuración |
|---|---|
| Sistema operativo | Ubuntu Server 24.04.5 LTS |
| Instancia | t3.small |
| Región | Norte de Virginia (us-east-1) |
| Servidor web | Nginx 1.24.0 |
| Node.js | 24.24.0 |
| npm | 11.21.3 |
| MongoDB | 8.0.40 |
| React | 18.3.1 |
| Vite | 5.4.21 |
| Base de datos | mern_todo |
| Colección | todos |
| Servicio del backend | mern-todo.service |

En cuanto a la configuración de red, he dejado únicamente
accesibles desde el exterior los servicios necesarios.

| Puerto | Servicio | Acceso |
|---|---|---|
| 22 | SSH | Restringido a mi IP pública |
| 80 | Nginx | Público |
| 5000 | Node.js | Local |
| 27017 | MongoDB | Local |

Durante esta fase los principales problemas que he encontrado
han sido la ausencia de Vite durante la compilación y la
configuración inicial del frontend para realizar las
peticiones a localhost.

La primera incidencia la he solucionado instalando las
dependencias de desarrollo necesarias para compilar React.
La segunda la he resuelto utilizando una ruta relativa para
las peticiones a la API y configurando Nginx como proxy inverso.

También he comprobado la importancia de configurar los
servicios mediante systemd, ya que el servidor debe recuperar
su funcionamiento automáticamente después de reiniciar la
instancia o volver a iniciar el laboratorio.

Mantendré esta instancia desplegada para poder comparar
su funcionamiento con el despliegue mediante Docker Compose
de la siguiente fase y aprovecharé posteriormente el mismo
servidor Nginx para realizar la fase 3.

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
- [Documentación de React](https://react.dev/)
- [Compilación para producción con Vite](https://vite.dev/guide/build)
- [Configuración de Nginx como proxy inverso](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Documentación del módulo proxy de Nginx](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)
- [Documentación de npm ci](https://docs.npmjs.com/cli/v11/commands/npm-ci/)
