# Modelo de Despliegue AWS

## Entrega 5

Modelo de despliegue de recursos AWS actualizado para la entrega 5.

Se tienen **3 AZs** en la región `us-east-1` y un diseño de de redes con **3 Subnets públicas y 3 Subnets privadas** distribuidas en las 3 AZs. Se tiene una instancia de **NAT Gateway** para salida a Internet desde las Subnets privadas, y un **EC2 Instance** `misw4204-vm-monitoringserver` en la AZ `us-east-1a` con herramientas de monitoreo como Prometheus y Grafana.

Las Subnets públicas también tienen instancias del **Application Load Balancer** configurado para recibir peticiones por el puerto 80 y redirigir peticiones hacia los ECS Tasks de `api-anbrss` (Service FastAPI).

Las Subnets privadas tienen los nodos worker del **Cluster ECS** manejados por AWs, donde se despliegan los ECS Tasks `api-anbrss` y `worker-anbrss`. También tienen la instancia de RDS PostgreSQL en 1 sola AZ `us-east-1b`.

Se configura auto scaling para los ECS Services de `api-anbrss` y `worker-anbrss` manejando hasta 3 instancias usando la métricas de `AverageCPUUtilization` con threshold de 50%. Los ECS Services permiten configurar el ALB con rutas y Target Groups que apunten hacia los ECS Tasks, además del auto scaling.

<img width="1402" height="1281" alt="MISW4204 Proyecto - Diagramas Despliegue v5 0_20251118 drawio" src="https://github.com/user-attachments/assets/e805dfbd-fc29-4540-bb17-c1f917f0401b" />
