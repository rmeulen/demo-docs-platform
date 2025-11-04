# Infrastructure as Code

## What is Infrastructure as Code?

Infrastructure as Code (IaC) is the practice of managing and provisioning infrastructure through machine-readable definition files, rather than physical hardware configuration or interactive configuration tools.

## Benefits

- **Version Control**: Track all infrastructure changes
- **Consistency**: Eliminate configuration drift
- **Reproducibility**: Recreate environments easily
- **Documentation**: Code is documentation
- **Testing**: Test infrastructure before deployment
- **Speed**: Automated provisioning
- **Disaster Recovery**: Rebuild quickly from code

## IaC Tools

### Terraform
Declarative, cloud-agnostic infrastructure provisioning

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"
  
  tags = {
    Name = "web-server"
    Environment = "production"
  }
}
```

### CloudFormation
AWS-native infrastructure as code

```yaml
Resources:
  WebServer:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-0c55b159cbfafe1f0
      InstanceType: t3.micro
      Tags:
        - Key: Name
          Value: web-server
```

### Pulumi
Infrastructure as code using programming languages

```typescript
import * as aws from "@pulumi/aws";

const server = new aws.ec2.Instance("web", {
    ami: "ami-0c55b159cbfafe1f0",
    instanceType: "t3.micro",
    tags: { Name: "web-server" }
});
```

## Best Practices

### 1. Version Control Everything
```bash
git add terraform/
git commit -m "Add production VPC configuration"
git push
```

### 2. Use Modules for Reusability
```hcl
module "vpc" {
  source = "./modules/vpc"
  
  cidr_block = "10.0.0.0/16"
  environment = "production"
}
```

### 3. Separate Environments
```
infrastructure/
├── modules/
├── environments/
│   ├── dev/
│   ├── staging/
│   └── prod/
```

### 4. Use Remote State
```hcl
terraform {
  backend "s3" {
    bucket = "terraform-state"
    key    = "prod/terraform.tfstate"
    region = "us-east-1"
  }
}
```

### 5. Implement State Locking
Prevent concurrent modifications

### 6. Use Variables and Outputs
```hcl
variable "instance_type" {
  default = "t3.micro"
}

output "public_ip" {
  value = aws_instance.web.public_ip
}
```

## Next Steps

- [Monitoring and Observability](monitoring-observability.md)
- [DevSecOps](devsecops.md)
- [Platform Engineering](../platform-engineering/index.md)
