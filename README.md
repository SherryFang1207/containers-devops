# Containers & DevOps — Microservices Deployment

## Highlights

- Three Spring Boot services (login, profile, chat) deployed as one system,
  not three demos: Ingress routing in front, Helm charts for repeatable
  installs, and a GitHub Actions pipeline building and shipping them.
- The chat service does real-time fan-out over WebSockets with Redis pub/sub,
  so messages reach clients connected to any replica.
- This is the deployment half of my backend work: the same care I put into
  application code (validation, failure modes) applied to how it runs.

A microservices system (login, profile, and chat services) built to practice containerized deployment and DevOps workflows end to end.

## What's inside

- `login-service`, `profile-service`, `chat-service` — Spring Boot services; the chat service uses WebSockets with Redis pub/sub for message fan-out.
- `helm/` — Helm charts for deploying the services to Kubernetes.
- `Ingress/` — Ingress configuration (including an Azure variant) routing external traffic to the services.
- `.github/workflows/cicd.yml` — CI/CD pipeline building and deploying the services.

## Tech

Java / Spring Boot, WebSockets, Redis, Docker, Kubernetes, Helm, GitHub Actions.

---

## Origin & backup note

This repository was moved from my school GitHub account (ziqif-cmu-F25) to my personal account to consolidate my work under my personal account. The original commit history is preserved intact; this note was added as a single commit on top after the move.
