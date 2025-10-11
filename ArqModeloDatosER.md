# Modelo de Datos ER

## Entrega 1

Modelo de datos entidad-relación para la entrega 1. Se definen las tablas del sistema en una base de datos relacional PostgreSQL.

<img width="1561" height="881" alt="MISW4204 Proyecto - Modelo de Datos ER v1 0" src="https://github.com/user-attachments/assets/7248c1a8-a260-4cd6-8365-723da4b780ec" />

Entidades:

| Entidad  | Descripción |
| -------- | ----------- |
| `users`  | Usuario jugador que sube videos al sistema. |
| `videos` | Video cargado por un usuario jugador en el sistema para que sea evaluado por los público. |
| `votes`  | Representa un voto emitido por un usuario del sistema para un video específico. |