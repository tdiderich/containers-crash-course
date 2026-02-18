# Containers Crash Course - Lab Guide

> **Note:** This guide was created in February 2026. AWS services, CLI commands, and tool versions may have changed since then.

## Apps
- **EC2**: [Juice Shop](https://hub.docker.com/r/bkimminich/juice-shop) - OWASP vulnerable web app
- **EKS/ECS**: [Example Voting App](https://github.com/dockersamples/example-voting-app) - 5-service microservices demo

---

## Phase 1: Local Setup & Prerequisites

### 1.1 Install Tools
- [ ] Install Docker Desktop: https://docs.docker.com/desktop/
- [ ] Install kubectl
  ```bash
  # macOS
  brew install kubectl

  # Verify
  kubectl version --client
  ```
- [ ] Install Minikube (local K8s)
  ```bash
  brew install minikube
  ```
- [ ] Install Trivy (image scanner)
  ```bash
  brew install trivy
  ```
- [ ] Install Grype (alternative scanner)
  ```bash
  brew install grype
  ```
- [ ] Install Syft (SBOM generator)
  ```bash
  brew install syft
  ```
- [ ] Install AWS CLI
  ```bash
  brew install awscli
  aws configure  # Set up your credentials
  ```
- [ ] Install eksctl (EKS cluster management)
  ```bash
  brew install eksctl
  ```
- [ ] Install AWS Session Manager plugin (required for ECS exec)
  ```bash
  brew install --cask session-manager-plugin
  ```

---

## Phase 2: Juice Shop - Image Security Fundamentals (EC2 Target)

### 2.1 Pull and Run Locally
- [ ] Pull Juice Shop image
  ```bash
  docker pull bkimminich/juice-shop
  ```
- [ ] Run locally to verify it works
  ```bash
  docker run -d -p 3000:3000 --name juice-shop bkimminich/juice-shop
  # Visit http://localhost:3000
  ```
- [ ] Inspect the image layers
  ```bash
  docker history bkimminich/juice-shop
  ```
- [ ] Check what user it runs as
  ```bash
  docker inspect bkimminich/juice-shop --format='{{.Config.User}}'
  # Empty = runs as root (bad!)
  ```

### 2.2 Image Scanning
- [ ] Scan with Trivy
  ```bash
  trivy image bkimminich/juice-shop

  # Only show HIGH and CRITICAL
  trivy image --severity HIGH,CRITICAL bkimminich/juice-shop
  ```
- [ ] Scan with Grype (compare results)
  ```bash
  grype bkimminich/juice-shop
  ```
- [ ] Compare scanner outputs - note differences in CVE detection

### 2.3 Generate SBOM
- [ ] Generate SBOM with Syft
  ```bash
  # Human-readable table
  syft bkimminich/juice-shop

  # Export to JSON if needed for tooling (optional)
  # syft bkimminich/juice-shop -o spdx-json > juice-shop-sbom.json
  ```

### 2.4 Understand Container Layers
- [ ] Export and explore the filesystem
  ```bash
  # Create container without starting
  docker create --name juice-temp bkimminich/juice-shop

  # Export filesystem
  docker export juice-temp > juice-shop-fs.tar

  # Extract and explore
  mkdir juice-shop-fs
  tar -xf juice-shop-fs.tar -C juice-shop-fs

  # Look at what's installed
  ls -la juice-shop-fs/

  # Clean up
  docker rm juice-temp
  rm -rf juice-shop-fs juice-shop-fs.tar
  ```

### 2.5 Cleanup
- [ ] Stop and remove local container
  ```bash
  docker stop juice-shop
  docker rm juice-shop
  ```

---

## Phase 3: Example Voting App - Local Kubernetes

### 3.1 Clone and Explore
- [ ] Clone the repo
  ```bash
  git clone https://github.com/dockersamples/example-voting-app.git
  cd example-voting-app
  ```
- [ ] Review the architecture (5 services)
  ```
  vote (Python) → redis → worker (.NET) → db (Postgres) → result (Node.js)
  ```
- [ ] Examine the Dockerfiles
  ```bash
  # Look at each service's Dockerfile
  cat vote/Dockerfile
  cat result/Dockerfile
  cat worker/Dockerfile
  ```

### 3.2 Scan All Images
- [ ] Build images locally
  ```bash
  docker compose build
  ```
- [ ] Scan each service image
  ```bash
  trivy image example-voting-app-vote
  trivy image example-voting-app-result
  trivy image example-voting-app-worker
  trivy image redis:alpine
  trivy image postgres:15-alpine
  ```
- [ ] Generate SBOMs for each (table view)
  ```bash
  syft example-voting-app-vote
  syft example-voting-app-result
  syft example-voting-app-worker
  ```

### 3.3 Run with Docker Compose (Baseline)
- [ ] Start all services
  ```bash
  docker compose up -d
  # Vote app: http://localhost:8080
  # Results: http://localhost:8081
  ```
- [ ] Verify everything works
- [ ] Stop services
  ```bash
  docker compose down
  ```

### 3.4 Start Local Kubernetes Cluster
- [ ] Start Minikube
  ```bash
  minikube start --memory=4096 --cpus=2

  # Verify
  kubectl get nodes
  ```
- [ ] Enable metrics server (useful for monitoring)
  ```bash
  minikube addons enable metrics-server
  ```

### 3.5 Deploy to Kubernetes
- [ ] Review the K8s manifests
  ```bash
  ls k8s-specifications/
  cat k8s-specifications/vote-deployment.yaml
  ```
- [ ] Create a namespace
  ```bash
  kubectl create namespace voting-app
  ```
- [ ] Deploy the app
  ```bash
  kubectl apply -f k8s-specifications/ -n voting-app
  ```
- [ ] Check deployment status
  ```bash
  kubectl get pods -n voting-app
  kubectl get services -n voting-app
  ```
- [ ] Access the services
  ```bash
  # Option 1: Port forward
  kubectl port-forward svc/vote -n voting-app 8080:80 &
  kubectl port-forward svc/result -n voting-app 8081:80 &

  # Option 2: Minikube service (opens browser)
  minikube service vote -n voting-app
  minikube service result -n voting-app
  ```

### 3.6 Pod Security Standards (PSS)

**What:** PSS is Kubernetes' built-in way to enforce security constraints on pods. Three levels:
- `privileged` - No restrictions (dangerous in prod)
- `baseline` - Blocks known privilege escalations (minimum for prod)
- `restricted` - Hardened, follows security best practices (ideal for prod)

**Why it matters:** Without PSS, any pod can run as root, mount host filesystems, or escalate privileges. An attacker who compromises a container could escape to the host node.

- [ ] Check current pod security context
  ```bash
  # Shows what security settings each pod has (probably empty/permissive)
  kubectl get pods -n voting-app -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.securityContext}{"\n"}{end}'
  ```
- [ ] Create a restricted namespace
  ```bash
  # Labels tell K8s to enforce restricted PSS on this namespace
  # enforce = block violations, warn = allow but warn, audit = log violations
  kubectl create namespace voting-app-restricted
  kubectl label namespace voting-app-restricted \
    pod-security.kubernetes.io/enforce=restricted \
    pod-security.kubernetes.io/warn=restricted \
    pod-security.kubernetes.io/audit=restricted
  ```
- [ ] Try deploying to restricted namespace (expect failures)
  ```bash
  # This WILL FAIL - the voting app manifests don't meet restricted requirements
  # You'll see errors about running as root, missing seccomp profile, etc.
  kubectl apply -f k8s-specifications/ -n voting-app-restricted
  ```
- [ ] Create hardened deployment manifests
  ```bash
  # Copy all manifests to a new folder
  cp -r k8s-specifications k8s-specifications-hardened
  ```
  Then edit EACH deployment file in `k8s-specifications-hardened/`:
  - `vote-deployment.yaml`
  - `result-deployment.yaml`
  - `worker-deployment.yaml`
  - `db-deployment.yaml`
  - `redis-deployment.yaml`

  Add this `securityContext` block under `spec.template.spec.containers[0]`:
  ```yaml
  containers:
  - name: vote  # (or whatever the container name is)
    image: ...
    securityContext:
      runAsNonRoot: true           # Container cannot run as UID 0 (root)
      runAsUser: 1000              # Run as non-root user
      allowPrivilegeEscalation: false  # Process can't gain more privileges
      capabilities:
        drop: ["ALL"]              # Remove all Linux capabilities
      seccompProfile:
        type: RuntimeDefault       # Restrict syscalls to safe defaults
  ```

  **Note:** postgres and redis official images run as root by default. You may need to:
  - Use Bitnami versions (built for non-root): `bitnami/redis`, `bitnami/postgresql`
  - Or skip hardening those and focus on vote/result/worker

### 3.7 RBAC Basics

**What:** Role-Based Access Control - defines WHO can do WHAT to WHICH resources.
- **ServiceAccount** - Identity for pods (like a user account for containers)
- **Role** - Defines permissions (e.g., "can read pods")
- **RoleBinding** - Connects a ServiceAccount to a Role

**Why it matters:** By default, pods get a service account with minimal permissions. But if you grant too much access (e.g., cluster-admin), a compromised pod can read secrets, delete deployments, or take over the cluster.

**Real-world danger:** Many attacks exploit overly permissive service accounts to pivot from one compromised pod to cluster-wide access.

- [ ] View default service accounts
  ```bash
  # Every namespace gets a "default" service account automatically
  # Pods use this unless you specify a different one
  kubectl get serviceaccounts -n voting-app
  ```
- [ ] Create a read-only role and service account
  Create file `rbac-pod-reader.yaml`:
  ```yaml
  # This role can ONLY get/watch/list pods - nothing else
  # apiGroups: [""] means the core API (pods, services, secrets, etc.)
  apiVersion: rbac.authorization.k8s.io/v1
  kind: Role
  metadata:
    namespace: voting-app
    name: pod-reader
  rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "watch", "list"]
  ---
  # Create a dedicated service account (not using "default")
  apiVersion: v1
  kind: ServiceAccount
  metadata:
    name: voting-reader
    namespace: voting-app
  ---
  # RoleBinding = "voting-reader service account gets pod-reader permissions"
  apiVersion: rbac.authorization.k8s.io/v1
  kind: RoleBinding
  metadata:
    name: read-pods
    namespace: voting-app
  subjects:
  - kind: ServiceAccount
    name: voting-reader
    namespace: voting-app
  roleRef:
    kind: Role
    name: pod-reader
    apiGroup: rbac.authorization.k8s.io
  ```
  Apply it:
  ```bash
  kubectl apply -f rbac-pod-reader.yaml
  ```
- [ ] Test the permissions
  ```bash
  # Impersonate the service account to test what it can do
  # Should return "yes"
  kubectl auth can-i list pods -n voting-app --as=system:serviceaccount:voting-app:voting-reader

  # Should return "no" - we didn't grant delete permission
  kubectl auth can-i delete pods -n voting-app --as=system:serviceaccount:voting-app:voting-reader
  ```

### 3.8 Network Policies

**What:** Firewall rules for pod-to-pod traffic. By default, all pods can talk to all other pods (flat network). Network policies restrict this.

**Why it matters:** If an attacker compromises the vote pod, without network policies they can:
- Scan and connect to the database directly
- Reach internal services they shouldn't
- Exfiltrate data to external IPs

With network policies, vote can ONLY talk to redis. Blast radius = contained.

**Note:** Network policies require a CNI that supports them (Calico, Cilium, etc.). Default Minikube CNI doesn't enforce them!

- [ ] Enable network policy support in Minikube
  ```bash
  # Calico is a CNI (Container Network Interface) that enforces network policies
  # Without this, policies are ignored!
  minikube start --cni=calico
  # Or if already running: minikube delete && minikube start --cni=calico
  ```
- [ ] Create a default deny policy
  Create file `network-policy-deny-all.yaml`:
  ```yaml
  # IMPORTANT: This blocks ALL traffic in the namespace
  # podSelector: {} means "all pods", policyTypes lists what to block
  # After this, nothing can talk to anything until you whitelist it
  apiVersion: networking.k8s.io/v1
  kind: NetworkPolicy
  metadata:
    name: default-deny-all
    namespace: voting-app
  spec:
    podSelector: {}
    policyTypes:
    - Ingress
    - Egress
  ```
  Apply it:
  ```bash
  kubectl apply -f network-policy-deny-all.yaml
  ```
- [ ] Create policy allowing vote → redis
  Create file `network-policy-vote-redis.yaml`:
  ```yaml
  # This says: pods with label app=vote can send traffic to pods
  # with label app=redis on port 6379 (redis default port)
  # Egress = outbound traffic from vote's perspective
  apiVersion: networking.k8s.io/v1
  kind: NetworkPolicy
  metadata:
    name: vote-to-redis
    namespace: voting-app
  spec:
    podSelector:
      matchLabels:
        app: vote
    policyTypes:
    - Egress
    egress:
    - to:
      - podSelector:
          matchLabels:
            app: redis
      ports:
      - protocol: TCP
        port: 6379
  ```
  Apply it:
  ```bash
  kubectl apply -f network-policy-vote-redis.yaml
  ```
- [ ] Create similar policies for other service communications
  - redis needs to accept from vote and worker
  - worker needs egress to redis and db
  - db needs to accept from worker and result
  - result needs egress to db

### 3.9 Secrets Management

**What:** Kubernetes Secrets store sensitive data (passwords, API keys, certs) separately from pod specs.

**The dirty secret about Secrets:** They're base64 encoded, NOT encrypted. Anyone with RBAC access to read secrets can decode them trivially. They're "secrets" in name only by default.

**Why it matters:**
- Hardcoding passwords in deployment YAMLs = they end up in git history forever
- Secrets at least separate sensitive data from config
- But you need additional measures for real security (encryption at rest, external secret managers)

**Better patterns (for later):**
- Enable encryption at rest in etcd
- Use external-secrets operator to pull from AWS Secrets Manager, Vault, etc.
- Use sealed-secrets for GitOps workflows

- [ ] View how secrets are currently handled
  ```bash
  # See what secrets exist - you'll see default service account tokens
  kubectl get secrets -n voting-app
  ```
- [ ] Create a secret for database credentials
  ```bash
  # --from-literal puts the value directly (gets base64 encoded)
  # In real life, don't put passwords in shell history like this!
  kubectl create secret generic db-credentials \
    -n voting-app \
    --from-literal=username=postgres \
    --from-literal=password=postgres
  ```
- [ ] View the secret (base64 encoded, not encrypted!)
  ```bash
  # Look at the YAML - values are base64, not plaintext, but trivially reversible
  kubectl get secret db-credentials -n voting-app -o yaml

  # Prove it - decode the password in one command
  # This is why RBAC matters - anyone who can "get secrets" can read them all
  kubectl get secret db-credentials -n voting-app -o jsonpath='{.data.password}' | base64 -d
  ```
- [ ] Mount secret as environment variable in deployment (modify db deployment)
  ```yaml
  # Add this to the container spec in the deployment:
  env:
  - name: POSTGRES_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-credentials
        key: password
  ```

### 3.10 Runtime Security with Falco (Optional)

**What:** Falco monitors syscalls (kernel-level activity) in real-time and alerts on suspicious behavior. Think of it as an intrusion detection system for containers.

**Why it matters:** Image scanning finds vulnerabilities BEFORE runtime. Falco catches attacks DURING runtime:
- Someone exec'd into a production container (why?)
- A process spawned a shell (reverse shell?)
- Sensitive file was read (/etc/shadow, /etc/passwd)
- Unexpected network connection (C2 callback?)
- Binary was downloaded and executed (malware?)

**This is the "runtime vs image-time security" difference from your learning objectives.** Scanners find CVEs in packages; Falco detects exploitation.

- [ ] Install Falco via Helm
  ```bash
  # Falco runs as a DaemonSet (one pod per node) with privileged access
  # to monitor syscalls via eBPF or kernel module
  helm repo add falcosecurity https://falcosecurity.github.io/charts
  helm repo update
  helm install falco falcosecurity/falco -n falco --create-namespace
  ```
- [ ] View Falco logs
  ```bash
  # Watch for alerts in real-time
  # You'll see JSON events when rules are triggered
  kubectl logs -l app.kubernetes.io/name=falco -n falco -f
  ```
- [ ] Trigger an alert (exec into container)
  ```bash
  # This simulates an attacker getting shell access to a running container
  # Falco will alert: "Terminal shell in container" (default rule)
  kubectl exec -it $(kubectl get pods -n voting-app -l app=vote -o jsonpath='{.items[0].metadata.name}') -n voting-app -- /bin/sh

  # Try other suspicious things inside the container:
  # cat /etc/passwd        # Reading sensitive files
  # curl http://evil.com   # Outbound connections
  # apt-get update         # Package manager in production (why?)
  ```

### 3.11 Local Cleanup
- [ ] Delete namespace
  ```bash
  kubectl delete namespace voting-app
  kubectl delete namespace voting-app-restricted
  ```
- [ ] Stop Minikube
  ```bash
  minikube stop
  ```

---

## Phase 4: AWS - ECR Setup

### 4.0 AWS CLI Setup

- [ ] Login to AWS (test environment - use your user)
  ```bash
  # If using SSO
  aws sso login

  # Or if using access keys, configure them
  aws configure
  ```
- [ ] Verify credentials and get account ID
  ```bash
  aws sts get-caller-identity
  ```
- [ ] Export account ID (run this in each new terminal session)
  ```bash
  # All commands below use $AWS_ACCOUNT_ID - run this first!
  export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
  echo $AWS_ACCOUNT_ID
  ```

### 4.1 Create ECR Repositories
- [ ] Create repository for Juice Shop
  ```bash
  aws ecr create-repository --repository-name juice-shop --region eu-north-1
  ```
- [ ] Create repositories for voting app services
  ```bash
  aws ecr create-repository --repository-name voting-app/vote --region eu-north-1
  aws ecr create-repository --repository-name voting-app/result --region eu-north-1
  aws ecr create-repository --repository-name voting-app/worker --region eu-north-1
  ```
- [ ] Enable Enhanced Scanning (uses AWS Inspector)
  ```bash
  # Enhanced scanning works better than basic scanning and integrates with Inspector
  # This enables it for all repos in the registry
  aws ecr put-registry-scanning-configuration \
    --scan-type ENHANCED \
    --rules '[{"repositoryFilters":[{"filter":"*","filterType":"WILDCARD"}],"scanFrequency":"SCAN_ON_PUSH"}]' \
    --region eu-north-1
  ```

### 4.2 Push Images to ECR
- [ ] Login to ECR
  ```bash
  aws ecr get-login-password --region eu-north-1 | docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.eu-north-1.amazonaws.com
  ```
- [ ] Tag and push Juice Shop
  ```bash
  docker tag bkimminich/juice-shop:latest $AWS_ACCOUNT_ID.dkr.ecr.eu-north-1.amazonaws.com/juice-shop:latest
  docker push $AWS_ACCOUNT_ID.dkr.ecr.eu-north-1.amazonaws.com/juice-shop:latest
  ```
- [ ] Build, tag, and push voting app images
  ```bash
  cd example-voting-app

  # Vote
  docker build -t voting-app/vote ./vote
  docker tag voting-app/vote:latest $AWS_ACCOUNT_ID.dkr.ecr.eu-north-1.amazonaws.com/voting-app/vote:latest
  docker push $AWS_ACCOUNT_ID.dkr.ecr.eu-north-1.amazonaws.com/voting-app/vote:latest

  # Result
  docker build -t voting-app/result ./result
  docker tag voting-app/result:latest $AWS_ACCOUNT_ID.dkr.ecr.eu-north-1.amazonaws.com/voting-app/result:latest
  docker push $AWS_ACCOUNT_ID.dkr.ecr.eu-north-1.amazonaws.com/voting-app/result:latest

  # Worker
  docker build -t voting-app/worker ./worker
  docker tag voting-app/worker:latest $AWS_ACCOUNT_ID.dkr.ecr.eu-north-1.amazonaws.com/voting-app/worker:latest
  docker push $AWS_ACCOUNT_ID.dkr.ecr.eu-north-1.amazonaws.com/voting-app/worker:latest
  ```

### 4.3 View Scan Results in Inspector

**Note:** Enhanced scanning results appear in AWS Inspector, not the ECR console.

- [ ] List all findings
  ```bash
  aws inspector2 list-findings --region eu-north-1
  ```
- [ ] Filter to just ECR container images
  ```bash
  aws inspector2 list-findings \
    --filter-criteria '{"resourceType":[{"comparison":"EQUALS","value":"AWS_ECR_CONTAINER_IMAGE"}]}' \
    --region eu-north-1
  ```
- [ ] Or view in AWS Console: **Inspector → Findings → Filter by ECR Container Image**

---

## Phase 5: AWS - EC2 Deployment (Juice Shop)

### 5.1 Create SSH Key Pair
- [ ] Create secrets directory (gitignored)
  ```bash
  mkdir -p secrets
  ```
- [ ] Create key pair for SSH access
  ```bash
  aws ec2 create-key-pair --key-name juice-shop-key --region eu-north-1 --query 'KeyMaterial' --output text > secrets/juice-shop-key.pem
  ```
  ```bash
  chmod 400 secrets/juice-shop-key.pem
  ```

### 5.2 Create IAM Role for EC2

EC2 instances can't use SSO login - they need an IAM role attached to access AWS services.

- [ ] Create IAM role (trust policy template in config/)
  ```bash
  aws iam create-role --role-name ec2-ecr-access --assume-role-policy-document file://config/ec2-trust-policy.json
  ```
- [ ] Attach ECR read policy
  ```bash
  aws iam attach-role-policy --role-name ec2-ecr-access --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly
  ```
- [ ] Create instance profile
  ```bash
  aws iam create-instance-profile --instance-profile-name ec2-ecr-access
  ```
- [ ] Add role to instance profile
  ```bash
  aws iam add-role-to-instance-profile --instance-profile-name ec2-ecr-access --role-name ec2-ecr-access
  ```

### 5.3 Create Security Group
- [ ] Create security group
  ```bash
  aws ec2 create-security-group --group-name juice-shop-sg --description "Security group for Juice Shop" --region eu-north-1
  ```
- [ ] Allow SSH only (Juice Shop is intentionally vulnerable - don't expose it publicly!)
  ```bash
  aws ec2 authorize-security-group-ingress --group-name juice-shop-sg --protocol tcp --port 22 --cidr 0.0.0.0/0 --region eu-north-1
  ```

### 5.4 Launch EC2 Instance
- [ ] Find Amazon Linux 2023 AMI for eu-north-1
  ```bash
  aws ec2 describe-images --region eu-north-1 --owners amazon --filters "Name=name,Values=al2023-ami-2023*-x86_64" --query 'Images | sort_by(@, &CreationDate) | [-1].ImageId' --output text
  ```
- [ ] Launch instance with IAM role (replace AMI_ID with output from above)
  ```bash
  aws ec2 run-instances --image-id AMI_ID --instance-type t3.small --key-name juice-shop-key --security-groups juice-shop-sg --iam-instance-profile Name=ec2-ecr-access --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=juice-shop}]' --region eu-north-1
  ```
- [ ] Get public IP (wait a few seconds for instance to start)
  ```bash
  aws ec2 describe-instances --filters "Name=tag:Name,Values=juice-shop" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text --region eu-north-1
  ```

### 5.5 Setup Docker on EC2
- [ ] SSH into instance (replace PUBLIC_IP)
  ```bash
  ssh -i secrets/juice-shop-key.pem ec2-user@PUBLIC_IP
  ```
- [ ] Install Docker (run on the EC2 instance)
  ```bash
  sudo yum update -y && sudo yum install -y docker && sudo systemctl start docker && sudo systemctl enable docker && sudo usermod -aG docker ec2-user
  ```
- [ ] Log out and back in for docker group
  ```bash
  exit
  ```
  ```bash
  ssh -i secrets/juice-shop-key.pem ec2-user@PUBLIC_IP
  ```

### 5.6 Run Juice Shop
- [ ] Get your account ID (the IAM role gives EC2 automatic AWS access)
  ```bash
  export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
  ```
- [ ] Login to ECR
  ```bash
  aws ecr get-login-password --region eu-north-1 | docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.eu-north-1.amazonaws.com
  ```
- [ ] Pull and run Juice Shop
  ```bash
  docker run -d -p 3000:3000 --name juice-shop $AWS_ACCOUNT_ID.dkr.ecr.eu-north-1.amazonaws.com/juice-shop:latest
  ```
- [ ] Verify it's running
  ```bash
  docker ps
  ```
  ```bash
  curl -s localhost:3000 | head -5
  ```

### 5.7 Access via SSH Tunnel (from your Mac)

Since Juice Shop is intentionally vulnerable, we don't expose it publicly. Use SSH tunnel instead:

- [ ] Open SSH tunnel (run on your Mac, not EC2)
  ```bash
  ssh -i secrets/juice-shop-key.pem -L 3000:localhost:3000 ec2-user@PUBLIC_IP
  ```
- [ ] Visit http://localhost:3000 in your browser (traffic goes through encrypted SSH tunnel)

### 5.8 EC2 Cleanup (when done with lab)
- [ ] Stop instance (can restart later, saves money)
  ```bash
  aws ec2 stop-instances --instance-ids INSTANCE_ID --region eu-north-1
  ```
- [ ] Or terminate instance (permanent)
  ```bash
  aws ec2 terminate-instances --instance-ids INSTANCE_ID --region eu-north-1
  ```

### 5.6 (Alternative) Bottlerocket AMI
- [ ] Find Bottlerocket AMI
  ```bash
  aws ssm get-parameter --name /aws/service/bottlerocket/aws-k8s-1.28/x86_64/latest/image_id --query Parameter.Value --output text --region eu-north-1
  ```
- [ ] Note: Bottlerocket requires user-data for container config (more complex setup)

---

## Phase 6: AWS - EKS Deployment (Voting App)

### 6.1 Create EKS Cluster
- [ ] Create cluster with eksctl (takes 15-20 min)
  ```bash
  eksctl create cluster --name voting-app-cluster --region eu-north-1 --nodegroup-name standard-workers --node-type t3.medium --nodes 2 --nodes-min 1 --nodes-max 3
  ```

**Note:** eksctl automatically updates `~/.kube/config` and switches kubectl to use the new EKS cluster. To check or switch contexts:
```bash
kubectl config current-context              # See current context
kubectl config get-contexts                 # List all (minikube, EKS, etc.)
kubectl config use-context minikube         # Switch back to local
kubectl config use-context <eks-context>    # Switch to EKS
```

- [ ] Verify connection
  ```bash
  kubectl get nodes
  ```

### 6.2 Configure ECR Access
- [ ] Create IAM policy for ECR access (nodes should have this by default with eksctl)
- [ ] Verify you can pull images
  ```bash
  kubectl run test --image=$AWS_ACCOUNT_ID.dkr.ecr.eu-north-1.amazonaws.com/voting-app/vote:latest --rm -it --restart=Never -- echo "Success"
  ```

### 6.3 Deploy Voting App
- [ ] Create namespace
  ```bash
  kubectl create namespace voting-app
  ```
- [ ] Update manifests to use ECR images
  ```bash
  # Edit k8s-specifications/*.yaml to use ECR image URLs
  # Replace image: ... with $AWS_ACCOUNT_ID.dkr.ecr.eu-north-1.amazonaws.com/voting-app/...:latest
  ```
- [ ] Deploy
  ```bash
  kubectl apply -f k8s-specifications/ -n voting-app
  ```
- [ ] Expose services (LoadBalancer type for AWS)
  ```bash
  kubectl patch svc vote -n voting-app -p '{"spec": {"type": "LoadBalancer"}}'
  kubectl patch svc result -n voting-app -p '{"spec": {"type": "LoadBalancer"}}'

  # Get external URLs
  kubectl get svc -n voting-app
  ```

### 6.4 Apply Pod Security Standards
- [ ] Label namespace for PSS
  ```bash
  kubectl label namespace voting-app pod-security.kubernetes.io/enforce=baseline pod-security.kubernetes.io/warn=restricted
  ```

### 6.5 EKS Cleanup (When Done)
- [ ] Delete cluster
  ```bash
  eksctl delete cluster --name voting-app-cluster --region eu-north-1
  ```

---

## Phase 7: AWS - ECS/Fargate Deployment (Voting App)

**ECS vs Kubernetes Concepts:**
| Kubernetes | ECS/Fargate |
|------------|-------------|
| Pod | Task |
| Deployment YAML | Task Definition (JSON) |
| Service | ECS Service |
| Namespace | Cluster |
| kubectl | aws ecs CLI |

**What is Fargate?** Serverless compute for containers - you don't manage EC2 instances. AWS runs your containers on shared infrastructure but each task gets its own isolated kernel (better security than EKS where pods share a node's kernel).

**Key difference from K8s:** In ECS, services find each other via **Service Discovery** (AWS Cloud Map) which creates DNS names, not via ClusterIP services like Kubernetes.

### 7.1 Create IAM Role for ECS Tasks

ECS tasks need an "execution role" to pull images from ECR and write logs.

- [ ] Create the ECS task execution role
  ```bash
  aws iam create-role --role-name ecsTaskExecutionRole --assume-role-policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"ecs-tasks.amazonaws.com"},"Action":"sts:AssumeRole"}]}'
  ```
- [ ] Attach the required policy
  ```bash
  aws iam attach-role-policy --role-name ecsTaskExecutionRole --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
  ```

### 7.2 Create ECS Cluster with Service Discovery

- [ ] Create a Cloud Map namespace (for service discovery DNS)
  ```bash
  aws servicediscovery create-private-dns-namespace --name voting-app.local --vpc YOUR_VPC_ID --region eu-north-1
  ```
  Note: Get your VPC ID with: `aws ec2 describe-vpcs --query 'Vpcs[0].VpcId' --output text --region eu-north-1`

- [ ] Create cluster
  ```bash
  aws ecs create-cluster --cluster-name voting-app-fargate --region eu-north-1
  ```

### 7.3 Create Task Definitions

**What is a Task Definition?** A JSON file that defines:
- Which container image to run
- CPU/memory allocation
- Port mappings
- Environment variables
- IAM role for AWS API access

Task definition templates are in `config/`. The `sed` command replaces `AWS_ACCOUNT_ID` placeholder with your actual account ID.

- [ ] Process all task definitions (replaces AWS_ACCOUNT_ID placeholder)
  ```bash
  for svc in vote result worker redis db; do sed "s/AWS_ACCOUNT_ID/$AWS_ACCOUNT_ID/g" config/${svc}-task-def.json > secrets/${svc}-task-def.json; done
  ```

- [ ] Register all task definitions with ECS
  ```bash
  for svc in vote result worker redis db; do aws ecs register-task-definition --cli-input-json file://secrets/${svc}-task-def.json --region eu-north-1; done
  ```

- [ ] Verify task definitions are registered
  ```bash
  aws ecs list-task-definitions --region eu-north-1
  ```

### 7.4 Create Security Group for ECS Tasks

- [ ] Create security group
  ```bash
  aws ec2 create-security-group --group-name voting-app-ecs-sg --description "Security group for voting app ECS tasks" --region eu-north-1
  ```

- [ ] Allow internal traffic (tasks talking to each other)
  ```bash
  SG_ID=$(aws ec2 describe-security-groups --group-names voting-app-ecs-sg --query 'SecurityGroups[0].GroupId' --output text --region eu-north-1)
  aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 0-65535 --source-group $SG_ID --region eu-north-1
  ```

- [ ] (Optional) Allow inbound HTTP for vote and result - skip this to keep services private
  ```bash
  aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 80 --cidr 0.0.0.0/0 --region eu-north-1
  ```

### 7.5 Create ECS Services

Get your subnet IDs first:
```bash
aws ec2 describe-subnets --query 'Subnets[*].[SubnetId,AvailabilityZone]' --output table --region eu-north-1
```

Set your subnet ID (pick one from the list above):
```bash
export SUBNET_ID=subnet-xxxxxxxxxxxxxxxxx
```

- [ ] Create redis service (internal, no public IP needed)
  ```bash
  aws ecs create-service --cluster voting-app-fargate --service-name redis --task-definition redis --desired-count 1 --launch-type FARGATE --network-configuration "awsvpcConfiguration={subnets=[$SUBNET_ID],securityGroups=[$SG_ID],assignPublicIp=DISABLED}" --region eu-north-1
  ```

- [ ] Create db service (internal)
  ```bash
  aws ecs create-service --cluster voting-app-fargate --service-name db --task-definition db --desired-count 1 --launch-type FARGATE --network-configuration "awsvpcConfiguration={subnets=[$SUBNET_ID],securityGroups=[$SG_ID],assignPublicIp=DISABLED}" --region eu-north-1
  ```

- [ ] Create worker service (internal, connects to redis and db)
  ```bash
  aws ecs create-service --cluster voting-app-fargate --service-name worker --task-definition worker --desired-count 1 --launch-type FARGATE --network-configuration "awsvpcConfiguration={subnets=[$SUBNET_ID],securityGroups=[$SG_ID],assignPublicIp=DISABLED}" --region eu-north-1
  ```

- [ ] Create vote service (public facing)
  ```bash
  aws ecs create-service --cluster voting-app-fargate --service-name vote --task-definition vote --desired-count 1 --launch-type FARGATE --network-configuration "awsvpcConfiguration={subnets=[$SUBNET_ID],securityGroups=[$SG_ID],assignPublicIp=ENABLED}" --region eu-north-1
  ```

- [ ] Create result service (public facing)
  ```bash
  aws ecs create-service --cluster voting-app-fargate --service-name result --task-definition result --desired-count 1 --launch-type FARGATE --network-configuration "awsvpcConfiguration={subnets=[$SUBNET_ID],securityGroups=[$SG_ID],assignPublicIp=ENABLED}" --region eu-north-1
  ```

- [ ] Check service status
  ```bash
  aws ecs list-services --cluster voting-app-fargate --region eu-north-1
  aws ecs describe-services --cluster voting-app-fargate --services vote result redis db worker --region eu-north-1 --query 'services[*].[serviceName,runningCount,desiredCount]' --output table
  ```

### 7.6 Verify Services (Without Public Access)

You can verify services are running without exposing them publicly:

- [ ] List running tasks
  ```bash
  aws ecs list-tasks --cluster voting-app-fargate --region eu-north-1
  ```

- [ ] Check task health (replace TASK_ID from above)
  ```bash
  aws ecs describe-tasks --cluster voting-app-fargate --tasks TASK_ID --region eu-north-1 --query 'tasks[*].[taskDefinitionArn,lastStatus,healthStatus]' --output table
  ```

- [ ] View container logs (requires CloudWatch - logs go there automatically)
  ```bash
  aws logs describe-log-groups --log-group-name-prefix /ecs/vote --region eu-north-1
  aws logs tail /ecs/vote --region eu-north-1 --since 10m
  ```

- [ ] (Optional) Use ECS Exec to shell into a running task - like `kubectl exec`
  First enable it on the service:
  ```bash
  aws ecs update-service --cluster voting-app-fargate --service vote --enable-execute-command --region eu-north-1
  ```
  Then connect (requires SSM plugin installed):
  ```bash
  TASK_ID=$(aws ecs list-tasks --cluster voting-app-fargate --service-name vote --query 'taskArns[0]' --output text --region eu-north-1)
  aws ecs execute-command --cluster voting-app-fargate --task $TASK_ID --container vote --interactive --command "/bin/sh" --region eu-north-1
  ```

### 7.8 Fargate Security Advantages

Fargate is more secure by default than EKS/EC2:
- **No privileged containers** - can't be configured, always blocked
- **No host networking** - tasks are isolated
- **No hostPath volumes** - can't mount host filesystem
- **Kernel isolation** - each task gets its own kernel (micro-VM)
- **No SSH** - you can't SSH into a Fargate task (use ECS Exec instead)

This makes Fargate closer to "restricted" PSS by default - many container escape techniques don't apply.

### 7.9 ECS Cleanup (When Done)

- [ ] Delete all services
  ```bash
  for svc in vote result worker redis db; do aws ecs delete-service --cluster voting-app-fargate --service $svc --force --region eu-north-1; done
  ```

- [ ] Wait for services to drain, then delete cluster
  ```bash
  aws ecs delete-cluster --cluster voting-app-fargate --region eu-north-1
  ```

- [ ] Delete security group
  ```bash
  aws ec2 delete-security-group --group-name voting-app-ecs-sg --region eu-north-1
  ```

---

## Phase 8: AWS Inspector Setup

**Note:** ECR scanning was already enabled via Enhanced Scanning in Phase 4. Inspector is the backend for Enhanced Scanning and now shows all your container image findings.

### 8.1 Enable Inspector for EC2
- [ ] Enable Inspector for EC2 instances (ECR already enabled via Enhanced Scanning)
  ```bash
  aws inspector2 enable --resource-types EC2 --region eu-north-1
  ```
- [ ] Verify activation
  ```bash
  aws inspector2 batch-get-account-status --region eu-north-1
  ```

### 8.2 View Findings
- [ ] List all findings (ECR images + EC2 instances)
  ```bash
  aws inspector2 list-findings --region eu-north-1
  ```
- [ ] Filter by severity
  ```bash
  aws inspector2 list-findings --filter-criteria '{"severity":[{"comparison":"EQUALS","value":"CRITICAL"}]}' --region eu-north-1
  ```
- [ ] Filter by resource (Juice Shop EC2 - replace INSTANCE_ID)
  ```bash
  aws inspector2 list-findings --filter-criteria '{"resourceId":[{"comparison":"EQUALS","value":"INSTANCE_ID"}]}' --region eu-north-1
  ```

---

## Quick Reference

### Useful Commands
```bash
# Docker
docker ps                           # List running containers
docker logs <container>             # View logs
docker exec -it <container> sh      # Shell into container

# Kubernetes
kubectl get all -n <namespace>      # List all resources
kubectl describe pod <pod>          # Pod details
kubectl logs <pod>                  # Pod logs
kubectl exec -it <pod> -- sh        # Shell into pod

# Scanning
trivy image <image>                 # Scan image
grype <image>                       # Alternative scan
syft <image>                        # Generate SBOM

# AWS
aws ecr describe-images --repository-name <repo>  # List images
aws inspector2 list-findings                       # List vulnerabilities
```

### Architecture Diagram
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
│     juice-shop | voting-app/vote | voting-app/result | ...      │
├─────────────────────────────────────────────────────────────────┤
│                      AWS Inspector                               │
└─────────────────────────────────────────────────────────────────┘
```
