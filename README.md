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
