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

Pendiente de realizar.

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
