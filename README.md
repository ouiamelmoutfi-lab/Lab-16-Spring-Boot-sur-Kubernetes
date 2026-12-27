# Lab 16 — Déploiement d'une Application Spring Boot sur Kubernetes

Réalisation complète et réelle du Lab 16 sur le cluster **Kubernetes `docker-desktop` (`kind`, `v1.36.1`)** : `spring-boot-deployment` (`replicas: 2`) et `spring-boot-service` (`LoadBalancer`, `80 -> 8080`), vérification HTTP `/hello` et `/greet`, scaling à `5` puis `2`, rolling update (`GREETING=Salut`), `rollout history` / `rollout undo`, logs et événements réels, puis nettoyage.

> **Remarque :** L'image locale `spring-boot-demo:2.0` (construite au Lab 11, multi-stage `303MB`) a été importée dans `kind` avec `imagePullPolicy: IfNotPresent` afin d'exécuter immédiatement l'application Spring Boot sans téléchargement externe.

## Captures réelles Kubernetes

**Figure 01 — Déploiement de `deployment.yaml` et `service.yaml` (`kubectl apply`, `get deployments,services,pods`).**

![Apply Lab 16](captures/01-apply.png)

**Figure 02 — Vérification HTTP `/hello` et `/greet` via `kubectl port-forward svc/spring-boot-service 8096:80`.**

![Test HTTP Spring Boot](captures/02-http-test.png)

**Figure 03 — Mise à l'échelle à 5 réplicas puis retour à 2 (`kubectl scale`).**

![Scaling](captures/03-scaling.png)

**Figure 04 — Rolling update (`kubectl set env GREETING=Salut`) et vérification de la nouvelle réponse.**

![Rolling update](captures/04-rolling-update.png)

**Figure 05 — Historique des révisions et rollback (`kubectl rollout history` & `rollout undo`).**

![Rollout undo](captures/05-rollout-undo.png)

**Figure 06 — Logs Spring Boot et événements du cluster (`kubectl logs` & `get events`).**

![Logs et events](captures/06-logs-events.png)

**Figure 07 — Inspection du Service (`kubectl get svc` & `describe svc`).**

![Service describe](captures/07-service-describe.png)

**Figure 08 — Nettoyage des ressources (`kubectl delete`).**

![Cleanup](captures/08-cleanup.png)

## Capture GitHub réelle

**Figure 09 — Page principale du dépôt GitHub.**

![Dépôt GitHub Lab 16](captures/09-github-repo.png)

**Figure 10 — Endpoint `/hello` servi depuis Kubernetes dans le navigateur (`http://localhost:8096/hello`).**

![Navigateur Spring Boot K8s](captures/10-browser-hello.png)
