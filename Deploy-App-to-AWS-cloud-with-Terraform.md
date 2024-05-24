### Diagram
- EC2 + RDS
![EC2_RDS_diagram](https://github.com/CHIHCHIEH-LAI/fastapi-authentication-service/blob/main/imgs/EC2_RDS_diagram.png)
- App Runner + RDS
- ECS + RDS
- EKS + RDS

### Command
To run infrastrature configuration
```
terraform init
terraform plan -var-file="secrets.tfvars"
terraform apply -var-file="secrets.tfvars"
ssh -o 'IdentitiesOnly yes' -i "tutorial_kp.pem" ubuntu@$(terraform output -raw web_public_dns)
```

### Resource
- [Using Terraform to Create EC2 and RDS Instances Inside a Custom VPC on AWS](https://medium.com/strategio/using-terraform-to-create-aws-vpc-ec2-and-rds-instances-c7f3aa416133)
- [AWS ECS Tutorial | Deploy a New Application from Scratch](https://www.youtube.com/watch?v=esISkPlnxL0&t=293s)