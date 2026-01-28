\# portfolio-k8s-demo



Demo rekrutacyjne (Junior DevOps Trainee): konteneryzacja prostej aplikacji WWW (Next.js) i uruchomienie w lokalnym klastrze Kubernetes (Minikube).



\## Co tu jest

\- `Dockerfile` + `.dockerignore` – budowanie obrazu aplikacji (multi-stage)

\- `app/portfolio-devops` – kod aplikacji Next.js

\- `k8s/` – manifesty Kubernetes:

&nbsp; - `configmap.yaml`

&nbsp; - `deployment.yaml`

&nbsp; - `service.yaml`

&nbsp; - `pvc.yaml` (volume – opcjonalnie)



\## Wymagania

\- Docker Desktop

\- kubectl

\- minikube



\## 1) Docker (lokalnie)

Build obrazu:

```bash

docker build -t portfolio-devops:1.0 .



