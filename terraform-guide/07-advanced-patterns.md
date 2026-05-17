# Part 7: Advanced Patterns

---

## 7.1 Data-Driven Infrastructure

```hcl
# Define environments as data
locals {
  environments = {
    dev = {
      instance_type  = "t3.small"
      instance_count = 1
      multi_az       = false
      db_class       = "db.t3.medium"
    }
    staging = {
      instance_type  = "t3.medium"
      instance_count = 2
      multi_az       = false
      db_class       = "db.r6g.large"
    }
    production = {
      instance_type  = "t3.large"
      instance_count = 3
      multi_az       = true
      db_class       = "db.r6g.xlarge"
    }
  }
  
  env = local.environments[var.environment]
}

resource "aws_instance" "web" {
  count         = local.env.instance_count
  instance_type = local.env.instance_type
  ami           = data.aws_ami.ubuntu.id
}

resource "aws_db_instance" "main" {
  instance_class = local.env.db_class
  multi_az       = local.env.multi_az
}
```

---

## 7.2 Multi-Region and Provider Aliases

```hcl
provider "aws" {
  region = "us-east-1"
  alias  = "primary"
}

provider "aws" {
  region = "eu-west-1"
  alias  = "dr"
}

module "primary_infra" {
  source = "./modules/infra"
  providers = {
    aws = aws.primary
  }
  environment = "production"
}

module "dr_infra" {
  source = "./modules/infra"
  providers = {
    aws = aws.dr
  }
  environment = "production-dr"
}

# Cross-region replication
resource "aws_s3_bucket_replication_configuration" "replication" {
  provider = aws.primary
  bucket   = module.primary_infra.bucket_id
  role     = aws_iam_role.replication.arn
  
  rule {
    id     = "replicate-all"
    status = "Enabled"
    destination {
      bucket        = module.dr_infra.bucket_arn
      storage_class = "STANDARD_IA"
    }
  }
}
```

---

## 7.3 Patterns with for_each

### Map of Objects Pattern

```hcl
variable "services" {
  type = map(object({
    port        = number
    cpu         = number
    memory      = number
    min_count   = number
    max_count   = number
    health_path = string
  }))
  default = {
    api = {
      port        = 8080
      cpu         = 512
      memory      = 1024
      min_count   = 2
      max_count   = 10
      health_path = "/health"
    }
    worker = {
      port        = 9090
      cpu         = 1024
      memory      = 2048
      min_count   = 1
      max_count   = 5
      health_path = "/status"
    }
  }
}

resource "aws_ecs_service" "services" {
  for_each = var.services
  
  name            = each.key
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.services[each.key].arn
  desired_count   = each.value.min_count
}

resource "aws_appautoscaling_target" "services" {
  for_each = var.services
  
  max_capacity       = each.value.max_count
  min_capacity       = each.value.min_count
  resource_id        = "service/${aws_ecs_cluster.main.name}/${each.key}"
  scalable_dimension = "ecs:service:DesiredCount"
  service_namespace  = "ecs"
}
```

---

## 7.4 Custom Validation and Conditions

```hcl
# Check conditions (Terraform 1.2+)
resource "aws_instance" "web" {
  instance_type = var.instance_type
  ami           = data.aws_ami.ubuntu.id
  
  lifecycle {
    precondition {
      condition     = data.aws_ami.ubuntu.architecture == "x86_64"
      error_message = "AMI must be x86_64 architecture for this instance type."
    }
    
    postcondition {
      condition     = self.public_ip != null
      error_message = "Instance must have a public IP assigned."
    }
  }
}

# Check on data sources
data "aws_vpc" "existing" {
  id = var.vpc_id
  
  lifecycle {
    postcondition {
      condition     = self.enable_dns_hostnames == true
      error_message = "VPC must have DNS hostnames enabled."
    }
  }
}

# Check on outputs
output "api_endpoint" {
  value = aws_lb.api.dns_name
  
  precondition {
    condition     = aws_ecs_service.api.desired_count > 0
    error_message = "API service must have at least one task running."
  }
}
```

---

## 7.5 Provisioners (Use Sparingly)

Provisioners are a last resort. Prefer cloud-init, user data, Ansible, or Packer.

```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.medium"
  key_name      = aws_key_pair.deploy.key_name
  
  user_data = templatefile("${path.module}/templates/user_data.sh", {
    hostname = "web-${count.index + 1}"
  })
  
  # Only when absolutely necessary
  provisioner "remote-exec" {
    inline = [
      "sudo apt-get update",
      "sudo apt-get install -y nginx"
    ]
    
    connection {
      type        = "ssh"
      user        = "ubuntu"
      private_key = file("~/.ssh/deploy_key")
      host        = self.public_ip
    }
  }
  
  provisioner "local-exec" {
    command = "ansible-playbook -i '${self.public_ip},' configure.yml"
  }
  
  # Run on destroy
  provisioner "local-exec" {
    when    = destroy
    command = "deregister-dns.sh ${self.private_ip}"
  }
}
```

---

## 7.6 Terraform Functions (Provider-Defined, 1.8+)

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 5.40.0"
    }
  }
}

# Use provider-defined functions
locals {
  decoded_arn = provider::aws::arn_parse("arn:aws:s3:::my-bucket")
  # Returns: { partition: "aws", service: "s3", region: "", account: "", resource: "my-bucket" }
}
```

---

## 7.7 Ephemeral Resources (Terraform 1.10+)

Resources that are never stored in state — useful for temporary credentials, one-time tokens.

```hcl
ephemeral "aws_secretsmanager_secret_version" "db_password" {
  secret_id = aws_secretsmanager_secret.db_password.id
}

resource "aws_db_instance" "main" {
  password = ephemeral.aws_secretsmanager_secret_version.db_password.secret_string
}
```

---

*Next: [Part 8 — Testing and Validation](08-testing.md)*
