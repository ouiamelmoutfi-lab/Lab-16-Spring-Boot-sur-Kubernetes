# Lab 16 — Déploiement d'une Application Spring Boot sur Kubernetes

Manifestes Kubernetes conformes aux consignes originales pour `spring-boot-deployment` (`replicas: 2`, image `ghcr.io/spring-projects/spring-petclinic:latest`) et `spring-boot-service` (`LoadBalancer`, `80 -> 8080`).

## Exécution

```bash
kubectl apply -f deployment.yaml -f service.yaml
kubectl get pods
kubectl get deployments
kubectl get services
kubectl scale deployment spring-boot-deployment --replicas=5
kubectl scale deployment spring-boot-deployment --replicas=2
kubectl rollout status deployment/spring-boot-deployment
kubectl rollout history deployment/spring-boot-deployment
kubectl rollout undo deployment/spring-boot-deployment
kubectl get events --sort-by='.lastTimestamp'
```

## Captures

**Figure 01 — Manifestes YAML créés et validés.**

![Manifestes Spring K8s](captures/01-manifestes-spring-k8s.png)

> **Remarque :** Aucun cluster Kubernetes actif n'était configuré sur ce poste lors de la génération. Les étapes runtime (`kubectl apply`, scaling, rolling update, rollback) nécessitent un cluster actif.

**Figure 02 — Audit structurel complet des manifestes Kubernetes (PyYAML).**

![Audit manifestes K8s](captures/02-audit-manifestes.png)

## Captures GitHub réelles

**Page principale du dépôt GitHub.**

![Dépôt GitHub](captures/03-github-repo.png)
