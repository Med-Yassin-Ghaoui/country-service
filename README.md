# 🌍 Country Service: A Microservice with a Full CI/CD Pipeline
 
> One `git push` → code analysed, built, tested, containerised, deployed to Kubernetes and monitored. **Zero manual steps.**
 
![Jenkins](https://img.shields.io/badge/Jenkins-CI-D24939?logo=jenkins&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-Quality-4E9BCD?logo=sonarqube&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36?logo=apachemaven&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Container-2496ED?logo=docker&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-CD-EE0000?logo=ansible&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-Metrics-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?logo=grafana&logoColor=white)
 
---
 
## 🎯 What this project is about
 
`country-service` is a Java / Spring Boot REST microservice that [**one line: what it exposes, e.g. serves country data via a REST API**].
 
The service itself is simple **on purpose**. The real goal of this repository is to show how I take an application from a developer's commit all the way to a monitored production-like environment, using the same tools and practices found in real DevOps teams.
 
## 🔄 The pipeline at a glance
 
<!-- Put your slide here: docs/pipeline.png -->
![CI/CD pipeline](docs/pipeline.png)
 
```mermaid
flowchart LR
    DEV[👨‍💻 Developer<br/>git commit & push] --> GH[GitHub]
    GH -->|pull code| JK[Jenkins]
    JK -->|analyse code| SQ[SonarQube]
    JK -->|build| MV[Maven]
    MV -->|test| JU[JUnit]
    JK -->|continuous delivery| AN[Ansible]
    AN -->|push image| DH[(Docker Hub)]
    DH -->|pull image| K8S[Kubernetes]
    AN -->|deploy| K8S
    K8S -.->|metrics| PR[Prometheus]
    PR --> GF[Grafana]
```
 
| # | Stage | Tool | What happens |
|---|-------|------|--------------|
| 1 | **Source** | Git + GitHub | Every commit to `main` triggers the pipeline |
| 2 | **Code quality** | SonarQube | Static analysis: bugs, code smells, vulnerabilities, coverage |
| 3 | **Build** | Maven | Compiles the project and packages the JAR |
| 4 | **Test** | JUnit | Unit tests run automatically; a failing test stops the pipeline |
| 5 | **Containerise** | Docker | The app is packaged into an image and pushed to Docker Hub |
| 6 | **Deliver** | Ansible | Playbook (`playbookCICD.yml`) orchestrates image push and deployment |
| 7 | **Deploy** | Kubernetes | `deployment.yaml` and `service.yaml` roll out the new version |
| 8 | **Observe** | Prometheus + Grafana | Metrics are scraped and visualised, with alerting |
 
## ✨ Why it's built this way
 
- **Fully automated**: the whole flow is defined as code in the `Jenkinsfile`; nothing is clicked by hand.
- **Quality gate before delivery**: code that fails analysis or tests never reaches the cluster.
- **Reproducible**: the same Docker image runs everywhere, from local `docker-compose` to Kubernetes.
- **Infrastructure as code**: Ansible and Kubernetes manifests are versioned alongside the application.
- **Secrets handled separately**: credentials live in an Ansible Vault file, not in plain text.
- **Observable**: you can see what the service is doing in production, not just whether it started.
## 🧱 Tech stack
 
| Area | Technologies |
|------|--------------|
| Application | Java, Spring Boot, Maven |
| CI | Jenkins, SonarQube, JUnit |
| Containers | Docker, Docker Hub, Docker Compose |
| CD / Config management | Ansible (with Ansible Vault) |
| Orchestration | Kubernetes |
| Monitoring | Prometheus, Grafana |
 
## 📁 Repository structure
 
```
country-service/
├── src/                  # Spring Boot application + tests
├── pom.xml               # Maven build configuration
├── Jenkinsfile           # CI pipeline definition (pipeline as code)
├── Dockerfile            # Image build instructions
├── docker-compose.yml    # Local run / supporting services
├── playbookCICD.yml      # Ansible playbook: continuous delivery
├── vault.yml             # Ansible Vault: encrypted secrets
├── deployment.yaml       # Kubernetes Deployment
├── service.yaml          # Kubernetes Service
└── config/               # Configuration files
```
 
## 🚀 Getting started
 
### Prerequisites
Java 17+ (adjust to your version), Maven, Docker, and for the full pipeline: Jenkins, SonarQube, Ansible and a Kubernetes cluster (Minikube works fine).
 
### Run the service locally
```bash
git clone https://github.com/Med-Yassin-Ghaoui/country-service.git
cd country-service
 
# Option 1: Maven
./mvnw spring-boot:run
 
# Option 2: Docker
docker compose up --build
```
The API is then available at `http://localhost:[PORT]`.
 
### Run the full pipeline
1. Start Jenkins and SonarQube, and add your credentials (Docker Hub, SonarQube token, Ansible Vault password) in Jenkins.
2. Create a Pipeline job pointing at this repository (it will pick up the `Jenkinsfile`).
3. Push a commit. The pipeline runs end to end.
4. Check the rollout:
```bash
kubectl get pods
kubectl get svc
```
 
## 📸 Pipeline in action
 
<!-- Replace with your real screenshots, they make the biggest difference for recruiters -->
| Jenkins pipeline run | SonarQube report |
|---|---|
| ![Jenkins](docs/jenkins.png) | ![SonarQube](docs/sonarqube.png) |
 
| Kubernetes pods | Grafana dashboard |
|---|---|
| ![K8s](docs/k8s.png) | ![Grafana](docs/grafana.png) |
 
## 🧠 What I learned
 
- Wiring Jenkins to SonarQube, Docker Hub and Ansible, and debugging each handoff between tools.
- Writing a Jenkins pipeline as code instead of configuring jobs through the UI.
- Using Ansible to drive deployments and keeping secrets safe with Ansible Vault.
- Writing Kubernetes manifests and understanding how a Deployment and a Service work together.
- Exposing and reading metrics with Prometheus and Grafana.

## 🙌 Credits
  Work in collaboration with : Nada Ben Abdlahfidh - Seifeddine Hamdi
## 👤 Author
 
**Mohamed Yassin Ghaoui**: Computer Engineering student at ENSI, Tunisia
🔗 [GitHub](https://github.com/Med-Yassin-Ghaoui) · 💼 [LinkedIn](https://www.linkedin.com/in/YOUR-PROFILE)
 
