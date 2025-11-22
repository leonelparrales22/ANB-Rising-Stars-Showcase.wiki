# Modelo de Despliegue UML

## Entrega 5

Modelo de despliegue actualizado para la entrega 5 donde se configura un Cluster ECS con nodos EC2 manejados donde se despliegan los containers de `Service FastAPI` y `Worker Celery`. El resto de componentes se conservan.

<img width="1402" height="1281" alt="MISW4204 Proyecto - Diagramas Despliegue v5 0_20251118 drawio" src="https://github.com/user-attachments/assets/e805dfbd-fc29-4540-bb17-c1f917f0401b" />

Cambios:
- Se crea un Cluster ECS con Worker Nodes en 3 AZs.
- Se despliegan los container `Service FastAPI` y `Worker Celery` como ECS Services.
- Se configura el ECS Service de `Service FastAPI` para que sea accesible desde el `Web Load Balancer`.
- Se configura Auto Scaling para los ECS Services de `Service FastAPI` y `Worker Celery`.

## Entrega 4

Modelo de despliegue actualizado para la entrega 4 donde se muestra configuración del Auto Scaling para la capa worker y el reemplazo de `RabbitMQ Server` por una cola en Amazon SQS.

<img width="1402" height="1521" alt="MISW4204 Proyecto - Diagrama Despliegue v4 0 drawio" src="https://github.com/user-attachments/assets/ed5ea8bf-0c91-4a99-b406-fa9e2a240864" />

Cambios:
- Se crea un Auto Scaling Group para la capa worker, el cual escala los `Worker Servers`.
- Se despliega un SQS Queue para la `Cola de Videos Por Procesar` como reemplazo del `RabbitMQ Server`.
- Se actualiza el protocolo de comunicación **HTTPS** desde los `Web Servers` y `Worker Servers` hacia SQS Queue `Cola de Videos Por Procesar`.

## Entrega 3

Modelo de despliegue actualizado para la entrega 3 donde se realiza el setup de un ALB y Auto Scaling Group para la capa web, y se reemplaza el `NFS Server` por un Bucket S3 para el almacenamiento de videos.

<img width="1401" height="1481" alt="MISW4204 Proyecto - Diagrama Despliegue v3 0 drawio" src="https://github.com/user-attachments/assets/727d572d-4515-4d16-a665-dc763bc1da11" />

Cambios:
- Se despliega un ALB para para la capa web.
- Se crea un Auto Scaling Group para la capa web, el cual escala los `Web Servers`.
- Se despliega un Bucket S3 `Storage Videos` y se eliminar el servidor NFS `NFS Server`.
- Se actualiza el protocolo de comunicación **HTTPS** desde los `Web Server` y `Worker Server` hacia el Bucket S3 `Storage Videos`.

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
