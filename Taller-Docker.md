# Taller de Docker

Este taller presenta el proceso completo para trabajar con Docker: desde la creación de imágenes personalizadas hasta la ejecución de múltiples contenedores con balanceo de carga, finalizando con la publicación de imágenes en Docker Hub.
El documento resume lo aprendido e incluye espacios donde deben insertarse las capturas de pantalla obtenidas durante la actividad.

1. Creación de imágenes personalizadas

La primera parte del taller se centra en entender cómo se construyen imágenes Docker a partir de un Dockerfile y un build context.
Los puntos clave fueron:

Definir una imagen base.

Copiar archivos necesarios dentro de la imagen.

Ejecutar instrucciones durante la construcción.

Etiquetar la imagen resultante para su uso local.

Después del proceso de construcción, se verificó que la imagen se había creado correctamente consultando la lista de imágenes con docker images.

2. Aplicación FriendlyHello (Flask + Redis)

La aplicación FriendlyHello, desarrollada en Python con Flask, permite:

Mostrar un saludo.

Indicar el hostname del contenedor.

Conectarse a un servicio Redis para llevar un contador de visitas.

Este ejercicio introduce cómo contenerizar aplicaciones completas con su código y dependencias.

3. Ejecución con docker run

Antes de usar Docker Compose, se ejecutó la aplicación con:

docker run -p 80:80 friendlyhello


Cuando Redis no está disponible, la aplicación muestra un mensaje indicando que no puede conectarse:

“Visits: cannot connect to Redis, counter disabled”.

Esto permite comprender la necesidad de levantar servicios adicionales cuando una app depende de ellos.

4. Orquestación con Docker Compose

Para resolver la dependencia con Redis, se utilizó Docker Compose, lo que permitió:

Levantar la aplicación web.

Levantar Redis como contenedor independiente.

Crear una red interna automática.

Permitir que la aplicación se comunique con Redis mediante nombre de servicio.

Con ambos contenedores activos, el contador comenzó a incrementarse correctamente.

5. Balanceo de carga con Traefik

Se agregó escalamiento horizontal levantando varias instancias de la app:

docker compose up -d --scale web=5

Traefik se usó como balanceador de carga para distribuir las solicitudes entre los contenedores. Cada actualización del navegador podía mostrar un hostname distinto, indicando que la petición llegó a un contenedor diferente.

Este ejercicio demuestra:

Cómo escalar servicios fácilmente con Docker Compose.

Cómo funciona un balanceador real.

6. Publicación en Docker Hub

La imagen creada fue preparada para su publicación. Los pasos incluyeron:

Iniciar sesión en Docker Hub:

docker login


Etiquetar la imagen:

docker tag friendlyhello usuario/friendlyhello:v1


Publicarla:

docker push usuario/friendlyhello:v1

7. Evidencias del taller

A lo largo del taller se registraron múltiples pantallazos que evidencian:

Construcción de imágenes.

Ejecución de contenedores.

Fallos y reconexión con Redis.

Balanceo de carga.

Publicación de imágenes.

Las imágenes deben incluirse en las secciones donde se indican.

Conclusiones

El taller permitió comprender:

Cómo construir imágenes personalizadas.

Cómo contenerizar aplicaciones con dependencias.

Cómo orquestar múltiples servicios con Docker Compose.

Cómo escalar aplicaciones a múltiples contenedores.

Cómo utilizar Traefik como balanceador.

Cómo publicar imágenes en Docker Hub.

Docker se consolida como una herramienta esencial para desarrollo moderno, creando entornos consistentes, portables y escalables.

# Imagenes anexas: 
<img width="1847" height="1024" alt="Captura de pantalla 2025-11-17 213147" src="https://github.com/user-attachments/assets/eefb8802-08e5-4176-a73e-2914cbf9f5b4" />
<img width="1844" height="1022" alt="Captura de pantalla 2025-11-17 212707" src="https://github.com/user-attachments/assets/a091c76b-531b-422a-99a9-62f3e60b8d1e" />
<img width="1848" height="1023" alt="Captura de pantalla 2025-11-17 213035" src="https://github.com/user-attachments/assets/2932dd35-5f64-4e9a-9bb1-7f5ed2151d99" />
<img width="1848" height="1020" alt="Captura de pantalla 2025-11-17 213142" src="https://github.com/user-attachments/assets/ae7b720a-f464-4eb2-886e-85f6e0cc6e0a" />
<img width="744" height="457" alt="image" src="https://github.com/user-attachments/assets/9dcd95f8-d3ac-4888-92d9-78aed29e63e9" />

