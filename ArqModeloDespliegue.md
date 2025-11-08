# Modelo de Despliegue

## Entrega 3

Modelo de despliegue actualizado para la entrega 3 donde se muestra el setup del ALB y Auto Scaling para la capa web y el storage de videos en S3.

<img width="1401" height="1481" alt="MISW4204 Proyecto - Diagrama Despliegue v3 0 drawio" src="https://github.com/user-attachments/assets/727d572d-4515-4d16-a665-dc763bc1da11" />

Cambios:
- Se despliega un ALB para la capa web.
- Se crear un Auto Scaling Group para la capa web.
- Se despliega un Bucket S3 `Storage Videos` y se eliminar el servidor NFS `NFS Server`.
- Se actualiza el protocolo de comunicación `HTTPS` desde los `Web Server` y `Worker Server` hacia el Bucket S3 `Storage Videos`.

## Entrega 2

Modelo de despliegue actualizado para la entrega 2 donde se muestra el setup de las instancias EC2 y la instancia RDS PostgreSQL.

Cambios:
- Se despliegan los containers `API Gateway NGINX` y `Service FastAPI` en una sola instancia `Web Server`.
- Se despliega el container `Worker Celery` en una instancia EC2 `Worker Server`.
- Se despliega el container `RabbitMQ Container` en una instancia EC2 `RabbitMQ Server`.
- Se despliega una instancia RDS for PostgreSQL `PostgreSQL Database`, se reemplaza por el container `PostgreSQL Database Container`, que ahora solo se usa en ejecución local.
- Se despliega servidor NFS en una instancia EC2 `NFS Server` para almacenamiento de videos cargados y procesados y se conecta a directorios locales en `Web Server` y `Worker Server`, se reemplaza por el volumen Docker `Local File Storage`, que ahora solo se usa en ejecución local.

<img width="1442" height="1402" alt="MISW4204 Proyecto - Diagrama Deployment v2 0 draw io" src="https://github.com/user-attachments/assets/97a99279-0e42-4687-8099-87fb00beb37e" />

## Entrega 1

Modelo de despliegue para la entrega 1 donde se muestra el despliegue de los componentes nuevos y middleware como containers Docker en un ambiente local.

<img width="1321" height="641" alt="MISW4204 Proyecto - Modelo de Despliegue v1 0-A" src="https://github.com/user-attachments/assets/51eef508-fc11-4d28-ba72-67d1c3f9e038" />
