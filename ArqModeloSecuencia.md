# Modelo de Secuencia

## Entrega 4

Modelo de secuencia para la entrega 4 no tiene cambios con respecto al de la entrega 1.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant V as Video Module
    participant M as Message Broker
    participant W as Celery Worker
    participant S as Storage
    participant DB as Database
    
    U->>V: POST /api/videos/upload
    V->>DB: Guardar metadata (status: uploaded)
    V->>S: Guardar video original
    V->>M: Encolar tarea de procesamiento
    V->>U: 201 - "Procesamiento en curso"
    
    M->>W: Asignar tarea
    W->>S: Descargar video
    W->>W: Procesar video
    W->>S: Guardar procesado
    W->>DB: Actualizar status → processed
```

## Entrega 3

Modelo de secuencia para la entrega 3 no tiene cambios con respecto al de la entrega 1.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant V as Video Module
    participant M as Message Broker
    participant W as Celery Worker
    participant S as Storage
    participant DB as Database
    
    U->>V: POST /api/videos/upload
    V->>DB: Guardar metadata (status: uploaded)
    V->>S: Guardar video original
    V->>M: Encolar tarea de procesamiento
    V->>U: 201 - "Procesamiento en curso"
    
    M->>W: Asignar tarea
    W->>S: Descargar video
    W->>W: Procesar video
    W->>S: Guardar procesado
    W->>DB: Actualizar status → processed
```

## Entrega 2

Modelo de secuencia para la entrega 2 no tiene cambios con respecto al de la entrega 1.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant V as Video Module
    participant M as Message Broker
    participant W as Celery Worker
    participant S as Storage
    participant DB as Database
    
    U->>V: POST /api/videos/upload
    V->>DB: Guardar metadata (status: uploaded)
    V->>S: Guardar video original
    V->>M: Encolar tarea de procesamiento
    V->>U: 201 - "Procesamiento en curso"
    
    M->>W: Asignar tarea
    W->>S: Descargar video
    W->>W: Procesar video
    W->>S: Guardar procesado
    W->>DB: Actualizar status → processed
```

## Entrega 1

Modelo de secuencia para la entrega 1 que muestra el proceso de carga de archivos de video y su procesamiento de forma asíncrona a través del worker.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant V as Video Module
    participant M as Message Broker
    participant W as Celery Worker
    participant S as Storage
    participant DB as Database
    
    U->>V: POST /api/videos/upload
    V->>DB: Guardar metadata (status: uploaded)
    V->>S: Guardar video original
    V->>M: Encolar tarea de procesamiento
    V->>U: 201 - "Procesamiento en curso"
    
    M->>W: Asignar tarea
    W->>S: Descargar video
    W->>W: Procesar video
    W->>S: Guardar procesado
    W->>DB: Actualizar status → processed
```