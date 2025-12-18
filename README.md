# Kubernetes Nginx on AWS (K3s)

Este proyecto despliega Nginx en un clúster Kubernetes (K3s)
ejecutándose en una instancia EC2 de AWS.

## Pasos para desplegar
1. kubectl apply -f nginx-deployment.yaml
2. kubectl apply -f nginx-service.yaml
3. Acceder vía http://IP_PUBLICA:30080

## Tecnologías
- AWS EC2
- Kubernetes (K3s)
- kubectl
- YAML
