# Part 7: Ansible for Cloud and Containers

---

## 7.1 AWS Automation

### Prerequisites

```bash
pip install boto3 botocore
ansible-galaxy collection install amazon.aws community.aws
```

```yaml
# AWS authentication (set via env vars, IAM role, or vars)
# export AWS_ACCESS_KEY_ID=AKIA...
# export AWS_SECRET_ACCESS_KEY=...
# export AWS_DEFAULT_REGION=us-east-1
```

### EC2 Instance Management

```yaml
- name: Launch EC2 instances
  amazon.aws.ec2_instance:
    name: "web-{{ item }}"
    key_name: deploy-key
    instance_type: t3.medium
    image_id: ami-0abcdef1234567890
    security_groups:
      - web-sg
    vpc_subnet_id: subnet-12345
    network:
      assign_public_ip: false
    volumes:
      - device_name: /dev/sda1
        ebs:
          volume_size: 50
          volume_type: gp3
          encrypted: true
    tags:
      Environment: production
      Role: webserver
      ManagedBy: ansible
    state: running
    wait: true
  loop: "{{ range(1, 4) | list }}"
  register: ec2_instances

- name: Create Application Load Balancer
  amazon.aws.elb_application_lb:
    name: web-alb
    state: present
    scheme: internet-facing
    subnets:
      - subnet-12345
      - subnet-67890
    security_groups:
      - alb-sg
    listeners:
      - Protocol: HTTPS
        Port: 443
        SslPolicy: ELBSecurityPolicy-TLS13-1-2-2021-06
        Certificates:
          - CertificateArn: "arn:aws:acm:us-east-1:123456:certificate/abc"
        DefaultActions:
          - Type: forward
            TargetGroupName: web-tg
```

### S3, IAM, RDS

```yaml
- name: Create S3 bucket
  amazon.aws.s3_bucket:
    name: myapp-assets-production
    state: present
    versioning: true
    encryption: AES256
    public_access:
      block_public_acls: true
      block_public_policy: true
      ignore_public_acls: true
      restrict_public_buckets: true
    tags:
      Environment: production

- name: Create IAM role for EC2
  amazon.aws.iam_role:
    name: ec2-app-role
    assume_role_policy_document: "{{ lookup('file', 'policies/ec2-trust.json') }}"
    managed_policies:
      - arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
      - arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy
    state: present

- name: Create RDS instance
  amazon.aws.rds_instance:
    db_instance_identifier: myapp-production
    engine: postgres
    engine_version: "16.2"
    db_instance_class: db.r6g.large
    allocated_storage: 100
    storage_type: gp3
    master_username: admin
    master_user_password: "{{ vault_rds_password }}"
    vpc_security_group_ids:
      - sg-database
    db_subnet_group_name: database-subnets
    multi_az: true
    storage_encrypted: true
    backup_retention_period: 30
    tags:
      Environment: production
    state: present
    wait: true
```

---

## 7.2 Azure Automation

```bash
pip install azure-cli azure-identity azure-mgmt-resource
ansible-galaxy collection install azure.azcollection
```

```yaml
- name: Create resource group
  azure.azcollection.azure_rm_resourcegroup:
    name: myapp-production-rg
    location: eastus
    tags:
      Environment: production

- name: Create virtual network
  azure.azcollection.azure_rm_virtualnetwork:
    name: myapp-vnet
    resource_group: myapp-production-rg
    address_prefixes: "10.0.0.0/16"

- name: Create subnet
  azure.azcollection.azure_rm_subnet:
    name: web-subnet
    resource_group: myapp-production-rg
    virtual_network_name: myapp-vnet
    address_prefix: "10.0.1.0/24"

- name: Create VM
  azure.azcollection.azure_rm_virtualmachine:
    name: web-vm-01
    resource_group: myapp-production-rg
    vm_size: Standard_D2s_v5
    admin_username: azureuser
    ssh_password_enabled: false
    ssh_public_keys:
      - path: /home/azureuser/.ssh/authorized_keys
        key_data: "{{ lookup('file', '~/.ssh/id_ed25519.pub') }}"
    image:
      offer: 0001-com-ubuntu-server-jammy
      publisher: Canonical
      sku: 22_04-lts-gen2
      version: latest
    managed_disk_type: Premium_LRS
    os_disk_size_gb: 64

- name: Create AKS cluster
  azure.azcollection.azure_rm_aks:
    name: myapp-aks
    resource_group: myapp-production-rg
    location: eastus
    kubernetes_version: "1.30"
    dns_prefix: myapp-aks
    agent_pool_profiles:
      - name: default
        count: 3
        vm_size: Standard_D4s_v5
        os_disk_size_gb: 100
        mode: System
    network_profile:
      network_plugin: azure
      service_cidr: "10.96.0.0/16"
      dns_service_ip: "10.96.0.10"
    service_principal:
      client_id: "{{ azure_client_id }}"
      client_secret: "{{ vault_azure_client_secret }}"
```

---

## 7.3 Terraform Integration

Ansible and Terraform are complementary — Terraform provisions infrastructure, Ansible configures it.

```yaml
# Run Terraform from Ansible
- name: Apply Terraform
  community.general.terraform:
    project_path: /opt/infrastructure/terraform/production
    state: present
    force_init: true
    variables:
      environment: production
      instance_count: 3
  register: terraform_output

- name: Use Terraform outputs
  ansible.builtin.debug:
    msg: "Database endpoint: {{ terraform_output.outputs.rds_endpoint.value }}"

# Dynamic inventory from Terraform state
# Use terraform-inventory or parse terraform output
- name: Get Terraform output
  ansible.builtin.command:
    cmd: terraform output -json
    chdir: /opt/infrastructure/terraform/production
  register: tf_output
  changed_when: false
  delegate_to: localhost

- name: Add hosts from Terraform
  ansible.builtin.add_host:
    name: "{{ item.tags.Name }}"
    ansible_host: "{{ item.private_ip }}"
    groups: "{{ item.tags.Role }}"
  loop: "{{ (tf_output.stdout | from_json).instances.value }}"
```

---

## 7.4 Docker and Container Orchestration

```yaml
# Install Docker
- name: Install Docker
  ansible.builtin.include_role:
    name: geerlingguy.docker
  vars:
    docker_users:
      - deploy

# Deploy multi-container application
- name: Create Docker network
  community.docker.docker_network:
    name: app_network
    driver: bridge

- name: Deploy PostgreSQL
  community.docker.docker_container:
    name: postgres
    image: postgres:16-alpine
    state: started
    restart_policy: unless-stopped
    networks:
      - name: app_network
    env:
      POSTGRES_DB: myapp
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: "{{ vault_db_password }}"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U admin"]
      interval: 10s
      timeout: 5s
      retries: 5

- name: Deploy application
  community.docker.docker_container:
    name: myapp
    image: "registry.example.com/myapp:{{ app_version }}"
    state: started
    restart_policy: unless-stopped
    networks:
      - name: app_network
    ports:
      - "8080:8080"
    env:
      DATABASE_URL: "postgresql://admin:{{ vault_db_password }}@postgres:5432/myapp"
      LOG_LEVEL: info
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3
```

---

## 7.5 Kubernetes Deployment Patterns

```yaml
# Full application deployment to Kubernetes
- name: Deploy application to Kubernetes
  hosts: localhost
  connection: local
  gather_facts: false
  vars:
    namespace: production
    app_version: "2.1.0"

  tasks:
    - name: Create namespace
      kubernetes.core.k8s:
        state: present
        definition:
          apiVersion: v1
          kind: Namespace
          metadata:
            name: "{{ namespace }}"
            labels:
              environment: production

    - name: Deploy ConfigMap
      kubernetes.core.k8s:
        state: present
        definition:
          apiVersion: v1
          kind: ConfigMap
          metadata:
            name: app-config
            namespace: "{{ namespace }}"
          data:
            LOG_LEVEL: "info"
            FEATURE_FLAGS: "{{ feature_flags | to_json }}"

    - name: Deploy application
      kubernetes.core.k8s:
        state: present
        template: templates/k8s/deployment.yml.j2
        wait: true
        wait_timeout: 300
        wait_condition:
          type: Available
          status: "True"

    - name: Deploy Helm chart
      kubernetes.core.helm:
        name: monitoring
        chart_ref: prometheus-community/kube-prometheus-stack
        release_namespace: monitoring
        create_namespace: true
        values_files:
          - values/monitoring-production.yml
        wait: true
```

---

*Next: [Part 8 — Testing and CI/CD](08-testing-and-cicd.md)*
