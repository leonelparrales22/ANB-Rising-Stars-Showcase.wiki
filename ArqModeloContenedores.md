# Modelo de Contenedores

## Entrega 4

Modelo contenedores C4 actualizado para la entrega 4.

<img width="1441" height="1281" alt="MISW4204 Proyecto - Diagrama Containers C4 v4 0" src="https://github.com/user-attachments/assets/16da4331-5b2e-4c64-9757-7a9f9cafa0b8" />

Cambios:
- Se cambia tecnología del container `Cola de Videos Por Procear` por `SQS Queue`.
- Se cambia al protocolo de comunicación `HTTPS` desde los containers `Servicio FastAPI` y `Worker Celery` hacia el container `Cola de Videos Por Procesar`.

## Entrega 3

Modelo contenedores C4 actualizado para la entrega 3.

<img width="1442" height="1281" alt="MISW4204 Proyecto - Diagrama Containers C4 v3 0" src="https://github.com/user-attachments/assets/951a0080-0dfb-45ba-88a5-a78a424c4ef6" />

Cambios:
- Se cambia tecnología del container `Almacén de Videos` por `S3 Bucket`.
- Se cambia al protocolo de comunicación `HTTPS` desde los containers `Servicio FastAPI` y `Worker Celery` hacia el container `Almacén de Videos`.

## Entrega 2

Modelo contenedores C4 actualizado para la entrega 2.

<img width="1441" height="1281" alt="MISW4204 Proyecto - Diagrama Containers v2 0 drawio" src="https://github.com/user-attachments/assets/089362dc-272b-4cb9-a1ef-e398aa9aa449" />

Cambios:
- Se cambia tecnología del container `Almacén de Videos` por `NFS`.
- Se cambia al protocolo de comunicación `NFS` desde los containers `Servicio FastAPI` y `Worker Celery` hacia el container `Almacén de Videos`.
- Se realizan pequeños cambios en las descripciones del diagrama.

## Entrega 1

Modelo contenedores C4 de la entrega 1 donde se muestran todos los contenedores de aplicación, datos y middleware que hacen parte del `Sistema ANB RSS`.
- Contenedores de aplicaciones: `Servicio Fast API` y `Worker Celery`.
- Contenedores de datos: `Base de Datos Principal`, `Cola Video Por Procesar`, `Almacén de Videos`.
- Contenedores middleware: `API Gateway NGINX`

<img width="1441" height="1281" alt="MISW4204 Proyecto - Modelo de Contenedores C4 v1 0-A" src="https://github.com/user-attachments/assets/e86db557-2db8-423b-bd66-f93bce6dd90c" />
