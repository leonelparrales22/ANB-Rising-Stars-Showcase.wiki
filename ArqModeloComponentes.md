# Modelo de Componentes

## Entrega 4

Modelo de componentes C4 actualizado para la entrega 4.

<img width="1441" height="881" alt="MISW4204 Proyecto - Diagrama Components C4 v4 0 drawio" src="https://github.com/user-attachments/assets/bb66921b-dae6-48ea-8402-63a81a2a4775" />

Cambios:
- Se cambia tecnología del container `Cola de Videos Por Procear` por `SQS Queue`.
- Se cambia al protocolo de comunicación `HTTPS` desde los containers `Servicio FastAPI` y `Worker Celery` hacia el container `Cola de Videos Por Procesar`.

## Entrega 3

Modelo de componentes C4 actualizado para la entrega 3.

<img width="1441" height="881" alt="MISW4204 Proyecto - Diagrama Components C4 v3 0 drawio" src="https://github.com/user-attachments/assets/4722c141-388b-40f1-8092-9a8a3c50e127" />

Cambios:
- Se cambia la tecnología `S3 Bucket` del container `Almacén de Videos`.
- Se cambia al protocolo de comunicación `HTTPS` desde los containers `Servicio FastAPI` y `Worker Celery` hacia el container `Almacén de Videos`.

## Entrega 2

Modelo de componentes C4 actualizado para la entrega 2.

<img width="1441" height="881" alt="MISW4204 Proyecto - Diagrama Components v2 0 drawio" src="https://github.com/user-attachments/assets/f725998e-e2c5-4fbf-8a86-3c35b38f79f0" />

Cambios:
- Se cambia la tecnología `NFS` del container `Almacén de Videos`.
- Se cambia al protocolo de comunicación `NFS` desde los containers `Servicio FastAPI` y `Worker Celery` hacia el container `Almacén de Videos`.
- Se realizan pequeños cambios en las descripciones del diagrama.

## Entrega 1

Modelo de componentes C4 de la entrega 1 donde se muestran los módulos internos de los componentes de aplicación desarrollados y su interacción con los contenedores de datos:
- `Servicio Fast API`
- `Worker Celery`

<img width="1521" height="881" alt="MISW4204 Proyecto - Modelo de Componentes C4 v1 0-A" src="https://github.com/user-attachments/assets/97ec8a0b-bade-45c8-b902-cffaabc3587b" />
