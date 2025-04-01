terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "5.93.0"
    }
  }
}

provider "aws" {
  region     = "us-east-1"
  access_key = ""
  secret_key = ""
}

resource "aws_instance" "Linux-server-1" {
  instance_type     = "t2.micro"
  ami               = "ami-071226ecf16aa7d96"
  key_name          = "Terraform_Key"
  associate_public_ip_address = "true"
  vpc_security_group_ids = [data.aws_security_group.existing_sg.id]
  tags = {
    Env  = "Automation"
    Name = "Linux-Test-Server"
  }
}

data "aws_security_group" "existing_sg" {
  name = "Web-Server"
}
