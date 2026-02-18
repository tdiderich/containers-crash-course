# Containers Crash Course

A hands-on learning lab for container security, Kubernetes, and AWS container platforms.

## Who This Is For

Anyone looking to learn containers, Kubernetes, and AWS container services through practical exercises. You'll build, scan, deploy, and investigate vulnerabilities across EC2, EKS, and ECS environments.

## How to Use This Repo

1. **Copy the lab guide** - Start by copying `TODOS.copyme.md` to your own `TODOS.md`:
   ```bash
   cp TODOS.copyme.md TODOS.md
   ```

2. **Work through the phases** - Check off items as you complete them. The phases build on each other:

   | Phase | What You'll Learn |
   |-------|-------------------|
   | 1. Local Setup | Install Docker, kubectl, Minikube, scanners |
   | 2. Juice Shop | Image scanning, SBOMs, container layers |
   | 3. Voting App + Minikube | Local K8s, Pod Security Standards, RBAC, Network Policies |
   | 4. ECR | Push images to AWS, enable enhanced scanning |
   | 5. EC2 | Deploy containers on EC2 |
   | 6. EKS | Managed Kubernetes on AWS |
   | 7. ECS/Fargate | AWS-native serverless containers |
   | 8. AWS Inspector | Unified vulnerability scanning |

3. **Stop when you're done** - Most people complete through Phase 8. That covers the core container and Kubernetes security concepts plus all three AWS deployment models.

> **Note:** Phases 9-10 in the full TODOS.md are specific to internal tooling (Maze integration) and won't be relevant to most learners. Feel free to ignore them.

## Apps Used

| App | Description | Where It's Deployed |
|-----|-------------|---------------------|
| [Juice Shop](https://hub.docker.com/r/bkimminich/juice-shop) | OWASP intentionally vulnerable web app | EC2 |
| [Example Voting App](https://github.com/dockersamples/example-voting-app) | 5-service microservices demo | Local, EKS, ECS |

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         AWS Account                              │
├─────────────────┬─────────────────┬─────────────────────────────┤
│      EC2        │       EKS       │         ECS/Fargate         │
│   ┌─────────┐   │  ┌───────────┐  │      ┌───────────────┐      │
│   │  Juice  │   │  │  vote     │  │      │     vote      │      │
│   │  Shop   │   │  │  result   │  │      │     result    │      │
│   │         │   │  │  worker   │  │      │     worker    │      │
│   └─────────┘   │  │  redis    │  │      │     redis     │      │
│                 │  │  db       │  │      │     db        │      │
│                 │  └───────────┘  │      └───────────────┘      │
├─────────────────┴─────────────────┴─────────────────────────────┤
│                           ECR                                    │
├─────────────────────────────────────────────────────────────────┤
│                      AWS Inspector                               │
└─────────────────────────────────────────────────────────────────┘
```

## Prerequisites

- Docker Desktop
- kubectl
- Minikube
- AWS CLI (with credentials configured)
- eksctl
- Trivy, Grype, Syft (image scanning tools)

All installation commands are in Phase 1 of the lab guide.

## Learning Objectives

### Container Image Security
- Image scanning with Trivy, Grype, and AWS Inspector
- SBOM generation and dependency tracking
- Understanding container layers
- Why some CVEs aren't exploitable in containers
- Runtime vs. image-time security

### Kubernetes Security
- Pod Security Standards (PSS)
- RBAC (Role-Based Access Control)
- Network Policies
- Secrets management
- Runtime monitoring with Falco

### AWS Container Platforms
- **EKS** - Managed Kubernetes
- **ECS/Fargate** - AWS-native serverless containers
- **ECR** - Container registry with integrated scanning
- **AWS Inspector** - Vulnerability management

## Resources

- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [Kubernetes Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [AWS Inspector Documentation](https://docs.aws.amazon.com/inspector/)
- [Trivy Documentation](https://aquasecurity.github.io/trivy/)
