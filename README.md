# End-to-End CI/CD Pipeline Project with Microservices

## Project Overview
This project demonstrates a production-ready CI/CD pipeline for a Java microservices application deployed on AWS EKS using Jenkins, Nexus, SonarQube, Trivy, and Kubernetes.

## Architecture
```
AWS EC2 (Terraform) → EKS Cluster → Jenkins (in EKS) → Build & Test → 
SonarQube Analysis → Trivy Security Scan → Nexus (Artifact Storage) → 
Kubernetes Deployment → Monitoring (Prometheus & Grafana)
```

## Repository Structure
```
devops-microservices-pipeline/
├── README.md
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── vpc.tf
│   ├── eks.tf
│   ├── ec2.tf
│   └── security-groups.tf
├── microservices/
│   ├── user-service/
│   │   ├── src/
│   │   ├── Dockerfile
│   │   ├── pom.xml
│   │   └── k8s/
│   │       ├── deployment.yaml
│   │       ├── service.yaml
│   │       └── configmap.yaml
│   ├── order-service/
│   │   ├── src/
│   │   ├── Dockerfile
│   │   ├── pom.xml
│   │   └── k8s/
│   │       ├── deployment.yaml
│   │       ├── service.yaml
│   │       └── configmap.yaml
│   └── product-service/
│       ├── src/
│       ├── Dockerfile
│       ├── pom.xml
│       └── k8s/
│           ├── deployment.yaml
│           ├── service.yaml
│           └── configmap.yaml
├── helm-charts/
│   ├── microservices-app/
│   │   ├── Chart.yaml
│   │   ├── values.yaml
│   │   └── templates/
│   │       ├── deployment.yaml
│   │       ├── service.yaml
│   │       ├── ingress.yaml
│   │       └── configmap.yaml
├── jenkins/
│   ├── Jenkinsfile
│   ├── jenkins-deployment.yaml
│   ├── jenkins-service.yaml
│   └── jenkins-pvc.yaml
├── nexus/
│   ├── nexus-deployment.yaml
│   ├── nexus-service.yaml
│   └── nexus-pvc.yaml
├── sonarqube/
│   ├── sonarqube-deployment.yaml
│   ├── sonarqube-service.yaml
│   └── sonarqube-pvc.yaml
├── monitoring/
│   ├── prometheus/
│   │   ├── prometheus-config.yaml
│   │   ├── prometheus-deployment.yaml
│   │   └── prometheus-service.yaml
│   └── grafana/
│       ├── grafana-deployment.yaml
│       ├── grafana-service.yaml
│       └── dashboards/
├── scripts/
│   ├── setup-infrastructure.sh
│   ├── deploy-jenkins.sh
│   ├── deploy-nexus.sh
│   ├── deploy-sonarqube.sh
│   └── setup-monitoring.sh
└── .gitignore
```

## Branch Strategy
- `main` - Production-ready code
- `develop` - Development branch
- `feature/*` - Feature branches
- `hotfix/*` - Hotfix branches
- `release/*` - Release branches

---

## Phase 1: Infrastructure Setup with Terraform

### Prerequisites
- AWS Account with appropriate permissions
- AWS CLI configured
- Terraform installed (v1.5+)
- kubectl installed
- helm installed

### Step 1.1: Initialize Terraform
```bash
cd terraform
terraform init
```

### Step 1.2: Review and Customize Variables
Edit `terraform/variables.tf` with your settings:
```bash
# Review the variables
cat variables.tf

# Create terraform.tfvars
cat > terraform.tfvars <<EOF
aws_region = "us-east-1"
cluster_name = "devops-eks-cluster"
environment = "production"
EOF
```

### Step 1.3: Plan Infrastructure
```bash
terraform plan -out=tfplan
```

### Step 1.4: Apply Infrastructure
```bash
terraform apply tfplan
```

This will create:
- VPC with public and private subnets
- EKS Cluster with node groups
- Security groups
- IAM roles and policies
- EC2 bastion host (optional)

### Step 1.5: Configure kubectl
```bash
aws eks update-kubeconfig --name devops-eks-cluster --region us-east-1
kubectl get nodes
```

---

## Phase 2: Deploy Jenkins in EKS

### Step 2.1: Create Jenkins Namespace
```bash
kubectl create namespace devops-tools
```

### Step 2.2: Deploy Jenkins
```bash
cd jenkins
kubectl apply -f jenkins-pvc.yaml -n devops-tools
kubectl apply -f jenkins-deployment.yaml -n devops-tools
kubectl apply -f jenkins-service.yaml -n devops-tools
```

### Step 2.3: Get Jenkins Admin Password
```bash
kubectl exec -it <jenkins-pod-name> -n devops-tools -- cat /var/jenkins_home/secrets/initialAdminPassword
```

### Step 2.4: Access Jenkins
```bash
kubectl get svc -n devops-tools
# Use LoadBalancer external IP or port-forward
kubectl port-forward svc/jenkins-service 8080:8080 -n devops-tools
```

### Step 2.5: Install Required Jenkins Plugins
- Kubernetes Plugin
- Docker Pipeline Plugin
- Git Plugin
- Nexus Artifact Uploader
- SonarQube Scanner
- Pipeline Maven Integration

---

## Phase 3: Deploy Nexus Repository

### Step 3.1: Deploy Nexus
```bash
cd nexus
kubectl apply -f nexus-pvc.yaml -n devops-tools
kubectl apply -f nexus-deployment.yaml -n devops-tools
kubectl apply -f nexus-service.yaml -n devops-tools
```

### Step 3.2: Access Nexus
```bash
kubectl get svc -n devops-tools
# Get admin password
kubectl exec -it <nexus-pod-name> -n devops-tools -- cat /nexus-data/admin.password
```

### Step 3.3: Configure Nexus Repositories
1. Login to Nexus (admin/password from above)
2. Create Maven hosted repository: `maven-releases`
3. Create Maven hosted repository: `maven-snapshots`
4. Create Docker hosted repository: `docker-hosted`
5. Create Maven group repository: `maven-public`

---

## Phase 4: Deploy SonarQube

### Step 4.1: Deploy SonarQube
```bash
cd sonarqube
kubectl apply -f sonarqube-pvc.yaml -n devops-tools
kubectl apply -f sonarqube-deployment.yaml -n devops-tools
kubectl apply -f sonarqube-service.yaml -n devops-tools
```

### Step 4.2: Access SonarQube
```bash
kubectl get svc -n devops-tools
# Default credentials: admin/admin
```

### Step 4.3: Configure SonarQube
1. Change default password
2. Create project token for Jenkins
3. Configure quality gates
4. Set up quality profiles for Java

---

## Phase 5: Configure Jenkins Pipeline

### Step 5.1: Configure Jenkins Credentials
Add the following credentials in Jenkins:
- `github-credentials` - GitHub token
- `nexus-credentials` - Nexus username/password
- `sonarqube-token` - SonarQube token
- `dockerhub-credentials` - Docker Hub credentials
- `kubeconfig` - Kubernetes config file

### Step 5.2: Configure Jenkins Global Tools
1. Maven: Name = `Maven-3.9`, Install automatically
2. JDK: Name = `JDK-17`, Install automatically
3. Docker: Name = `Docker`, Install automatically
4. SonarQube Scanner: Name = `SonarQube-Scanner`

### Step 5.3: Configure SonarQube Server in Jenkins
1. Manage Jenkins → Configure System
2. SonarQube servers → Add SonarQube
3. Name: `SonarQube`
4. Server URL: `http://sonarqube-service.devops-tools.svc.cluster.local:9000`
5. Server authentication token: Use the credential created

### Step 5.4: Create Jenkins Pipeline Job
1. New Item → Pipeline
2. Name: `microservices-cicd-pipeline`
3. Pipeline definition: Pipeline script from SCM
4. SCM: Git
5. Repository URL: Your GitHub repo
6. Branch: `*/main`
7. Script Path: `jenkins/Jenkinsfile`

---

## Phase 6: Understanding the CI/CD Pipeline

### Pipeline Stages Overview

1. **Checkout** - Clone code from Git
2. **Build** - Maven build for each microservice
3. **Unit Tests** - Run JUnit tests
4. **SonarQube Analysis** - Code quality and security analysis
5. **Package** - Create JAR files
6. **Docker Build** - Build Docker images
7. **Trivy Scan** - Security vulnerability scan
8. **Push to Nexus** - Upload artifacts
9. **Push Docker Images** - Push to Docker registry
10. **Deploy to Kubernetes** - Deploy using kubectl/Helm
11. **Smoke Tests** - Basic health checks

### Pipeline Execution Flow
```
Git Checkout → Maven Build → Unit Tests → SonarQube Analysis → 
Quality Gate Check → Docker Build → Trivy Scan → 
Nexus Upload → Docker Push → K8s Deploy → Verification
```

---

## Phase 7: Run the Pipeline

### Step 7.1: Push Code to Repository
```bash
git checkout main
git add .
git commit -m "Initial commit with CI/CD setup"
git push origin main
```

### Step 7.2: Trigger Pipeline
- Option 1: Click "Build Now" in Jenkins
- Option 2: Push to main branch (webhook trigger)
- Option 3: Schedule build

### Step 7.3: Monitor Pipeline Execution
Watch each stage in Jenkins Blue Ocean or classic view:
- Check build logs
- Review SonarQube analysis results
- Verify Trivy scan reports
- Confirm artifacts in Nexus
- Check Kubernetes deployments

### Step 7.4: Verify Deployment
```bash
# Check pods
kubectl get pods -n production

# Check services
kubectl get svc -n production

# Check deployment status
kubectl rollout status deployment/user-service -n production
kubectl rollout status deployment/order-service -n production
kubectl rollout status deployment/product-service -n production

# Test endpoints
kubectl port-forward svc/user-service 8081:8080 -n production
curl http://localhost:8081/api/users/health
```

---

## Phase 8: Setup Monitoring

### Step 8.1: Deploy Prometheus
```bash
cd monitoring/prometheus
kubectl create namespace monitoring
kubectl apply -f prometheus-config.yaml -n monitoring
kubectl apply -f prometheus-deployment.yaml -n monitoring
kubectl apply -f prometheus-service.yaml -n monitoring
```

### Step 8.2: Deploy Grafana
```bash
cd monitoring/grafana
kubectl apply -f grafana-deployment.yaml -n monitoring
kubectl apply -f grafana-service.yaml -n monitoring
```

### Step 8.3: Access Grafana
```bash
kubectl get svc -n monitoring
# Default credentials: admin/admin
kubectl port-forward svc/grafana-service 3000:3000 -n monitoring
```

### Step 8.4: Configure Grafana
1. Add Prometheus as data source
2. URL: `http://prometheus-service.monitoring.svc.cluster.local:9090`
3. Import dashboards:
   - Kubernetes Cluster Monitoring (ID: 7249)
   - JVM Micrometer (ID: 4701)
   - Node Exporter Full (ID: 1860)

### Step 8.5: Key Metrics to Monitor
- Pod CPU and Memory usage
- Application response times
- Error rates
- Request rates
- Jenkins build success/failure rates
- Kubernetes cluster health

---

## Phase 9: Testing Different Scenarios

### Scenario 1: Feature Branch Deployment
```bash
git checkout -b feature/new-feature
# Make changes
git add .
git commit -m "Add new feature"
git push origin feature/new-feature
```

### Scenario 2: Rollback Deployment
```bash
kubectl rollout undo deployment/user-service -n production
kubectl rollout status deployment/user-service -n production
```

### Scenario 3: Scale Application
```bash
kubectl scale deployment/user-service --replicas=5 -n production
```

### Scenario 4: Failed Quality Gate
Introduce code smells or bugs to fail SonarQube quality gate and observe pipeline behavior.

### Scenario 5: Security Vulnerability Detection
Use a Docker base image with known vulnerabilities to see Trivy detection.

---

## Phase 10: Best Practices Implemented

1. **Multi-stage Docker builds** - Smaller image sizes
2. **Immutable infrastructure** - Terraform for reproducibility
3. **GitOps workflow** - Git as source of truth
4. **Security scanning** - Trivy for vulnerabilities
5. **Code quality gates** - SonarQube integration
6. **Artifact versioning** - Semantic versioning in Nexus
7. **Resource limits** - CPU and memory limits in K8s
8. **Health checks** - Liveness and readiness probes
9. **Logging** - Centralized logging (can add ELK stack)
10. **Secrets management** - Kubernetes secrets (can integrate with Vault)

---

## Troubleshooting Guide

### Jenkins Issues
```bash
# Check Jenkins logs
kubectl logs <jenkins-pod> -n devops-tools

# Check Jenkins service
kubectl describe svc jenkins-service -n devops-tools

# Restart Jenkins
kubectl rollout restart deployment/jenkins -n devops-tools
```

### Pipeline Failures
- **Maven build fails**: Check pom.xml and dependencies
- **Docker build fails**: Verify Dockerfile syntax
- **SonarQube fails**: Check token and connectivity
- **K8s deployment fails**: Check image pull secrets and RBAC

### Nexus Issues
```bash
# Check Nexus logs
kubectl logs <nexus-pod> -n devops-tools

# Check storage
kubectl get pvc -n devops-tools
```

### Application Issues
```bash
# Check application logs
kubectl logs <pod-name> -n production

# Describe pod for events
kubectl describe pod <pod-name> -n production

# Check service endpoints
kubectl get endpoints -n production
```

---

## Cleanup

### Remove Applications
```bash
kubectl delete namespace production
kubectl delete namespace devops-tools
kubectl delete namespace monitoring
```

### Destroy Infrastructure
```bash
cd terraform
terraform destroy
```

---

## Next Steps and Enhancements

1. **Add Helm charts** - Use Helm for easier deployments
2. **Implement GitOps** - ArgoCD or Flux
3. **Add API Gateway** - Kong or Ambassador
4. **Service Mesh** - Istio or Linkerd
5. **Secrets Management** - HashiCorp Vault
6. **Log Aggregation** - ELK or EFK stack
7. **Distributed Tracing** - Jaeger or Zipkin
8. **Chaos Engineering** - Chaos Mesh
9. **Backup Strategy** - Velero for K8s backups
10. **Cost Optimization** - Implement auto-scaling

---

## Resources and Documentation

- [Jenkins Documentation](https://www.jenkins.io/doc/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Helm Documentation](https://helm.sh/docs/)
- [SonarQube Documentation](https://docs.sonarqube.org/)
- [Nexus Repository Manager](https://help.sonatype.com/repomanager3)

---

## Contributing

1. Fork the repository
2. Create feature branch
3. Commit changes
4. Push to branch
5. Create Pull Request

---

## License

This project is for educational purposes.

---

## Support

For issues or questions, please create an issue in the GitHub repository.
