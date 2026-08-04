# Terraform Hands-On Guide

A step-by-step walkthrough of installing Terraform and working through common patterns: local resources, providers, variables, resource attributes, outputs, AWS provisioning, and debugging.

## Table of Contents

- [Installing Terraform](#installing-terraform)
- [Creating Your First Resource](#creating-your-first-resource)
- [Updating & Destroying Resources](#updating--destroying-resources)
- [Using Multiple Providers](#using-multiple-providers)
- [Using Variables](#using-variables)
- [Getting Input from Users](#getting-input-from-users)
- [Using Resource Attributes](#using-resource-attributes)
- [Using Output Variables](#using-output-variables)
- [Working with AWS](#working-with-aws)
- [Setting up NiFi with Terraform](#setting-up-nifi-with-terraform)
- [Troubleshooting & Debugging](#troubleshooting--debugging)

---

## Installing Terraform

Install Terraform on a Debian/Ubuntu system using HashiCorp's official APT repository.

```bash
sudo apt update

# Add HashiCorp's GPG key
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

# Add the HashiCorp repository
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list

# Install Terraform
sudo apt update && sudo apt install terraform

# Verify installation
terraform -help
```

---

## Creating Your First Resource

```bash
mkdir test1
cd test1
nano main.tf
```

```hcl
resource "local_file" "hello" {
  filename = "hello.txt"
  content  = "Hello World"
}
```

Run the standard Terraform workflow:

```bash
terraform init      # Initialize the working directory, download providers
terraform fmt        # Auto-format the configuration files
terraform validate   # Check syntax and internal consistency
terraform plan        # Preview the changes Terraform will make
terraform apply        # Apply the changes to create the resource
```

---

## Updating & Destroying Resources

Update `main.tf` to add a new attribute:

```hcl
resource "local_file" "hello" {
  filename         = "hello.txt"
  content          = "Hello World"
  file_permission  = "0700"
}
```

Apply the change and inspect the result:

```bash
terraform plan
terraform apply
ls -l
```

Tear down everything Terraform created:

```bash
terraform destroy
```

---

## Using Multiple Providers

Add a resource from the `random` provider alongside `local_file`:

```hcl
resource "random_password" "password" {
  length  = 16
  special = true
}
```

```bash
terraform init     # Downloads the random provider
terraform plan
terraform apply
```

---

## Using Variables

```bash
cd
mkdir test2
cd test2
nano variables.tf
```

```hcl
variable "filename" {
  default = "hello.txt"
}

variable "content" {
  default = "Hello World"
}

variable "length" {
  default = "16"
}

variable "special" {
  default = "true"
}
```

```bash
nano main.tf
```

```hcl
resource "local_file" "hello" {
  filename = var.filename
  content  = var.content
}

resource "random_password" "password" {
  length  = var.length
  special = var.special
}
```

```bash
terraform init
terraform plan
terraform apply
```

---

## Getting Input from Users

Remove the `default` values so Terraform prompts for input interactively when you run `apply`:

```hcl
variable "filename" {
}

variable "content" {
}

variable "length" {
}

variable "special" {
}
```

```bash
terraform apply
```

Terraform will prompt for each variable's value at the command line since no defaults are set.

---

## Using Resource Attributes

Reference an attribute from one resource inside another using interpolation syntax.

```bash
mkdir test3
cd test3
nano main.tf
```

```hcl
resource "local_file" "hello" {
  filename = "hello.txt"
  content  = "Password generated is ${random_password.password.result}"
}

resource "random_password" "password" {
  length = 9
}
```

> **Note:** Use `length = 9`, not `09`. Terraform's HCL does not use C-style octal literals, so a leading zero can cause a parsing issue on some versions — plain integers are the safe choice.

```bash
terraform init
terraform plan
terraform apply
```

---

## Using Output Variables

Extend the configuration to also generate a random ID and expose it as an output.

```hcl
resource "local_file" "hello" {
  filename = "hello.txt"
  content  = "Password generated is ${random_password.password.result}"
}

resource "random_password" "password" {
  length = 9
}

resource "random_id" "myid" {
  byte_length = 8
}

output "id" {
  value = random_id.myid.id
}
```

```bash
terraform plan
terraform apply     # Look for the output value printed at the end
terraform output    # Re-display all output values at any time
```

---

## Working with AWS

Install and configure the AWS CLI with valid credentials (`aws configure`) before running this section.

```bash
mkdir aws-test
cd aws-test
nano main.tf
```

```hcl
provider "aws" {
  region = "us-east-2"
  # access_key = ""
  # secret_key = ""
}

resource "aws_instance" "my-instance" {
  ami                    = "ami-05fb0b8c1424f266b"
  instance_type          = "t2.micro"
  availability_zone      = "us-east-2a"
  key_name               = "ohio1"
  vpc_security_group_ids = ["sg-075e564816af00f1d"]
}
```

> **Security tip:** Avoid hardcoding `access_key` / `secret_key` in `.tf` files. Prefer the AWS CLI's shared credentials file, environment variables, or an IAM role. Never commit real access keys to version control.

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

---

## Setting up NiFi with Terraform

Provision an EC2 instance that bootstraps Apache NiFi via a `user_data` script.

```bash
mkdir nifi-test
cd nifi-test
nano main.tf
```

```hcl
provider "aws" {
  region = "us-east-2"
}

resource "aws_instance" "nifi" {
  ami                    = "ami-05fb0b8c1424f266b"
  instance_type          = "t2.medium"
  availability_zone      = "us-east-2a"
  key_name               = "ohio1"
  vpc_security_group_ids = ["sg-075e564816af00f1d"]

  user_data = <<-EOF
    #!/bin/bash
    sudo apt update
    sudo apt install openjdk-8-jdk openjdk-8-jre -y
    wget https://archive.apache.org/dist/nifi/1.9.0/nifi-1.9.0-bin.tar.gz
    tar -xzf nifi-1.9.0-bin.tar.gz -C /opt
    ln -s /opt/nifi-1.9.0 /opt/nifi
    /opt/nifi/bin/nifi.sh start
  EOF
}

output "publicip" {
  value = aws_instance.nifi.public_ip
}
```

> **Note:** The output attribute is `aws_instance.nifi.public_ip`, not `public.public_ip`. Double-check attribute names against the [Terraform AWS provider docs](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance) when referencing resource outputs.

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

---

## Troubleshooting & Debugging

Enable detailed logging to diagnose issues with providers, state, or plan/apply behavior.

```bash
export TF_LOG=TRACE
# Supported levels: TRACE, DEBUG, INFO, WARN, ERROR

export TF_LOG_PATH=/tmp/terraform.log
```

With both variables set, Terraform writes verbose logs at the chosen level to the specified file for every subsequent command, which is useful when filing bug reports or diagnosing provider/state issues.

---

## Requirements

- A Debian/Ubuntu-based Linux system (or adapt install steps for your OS)
- Terraform CLI
- AWS CLI + configured credentials (for the AWS sections)
- An existing AWS key pair (`ohio1`) and security group (`sg-075e564816af00f1d`) if reusing the AWS examples as-is

## License

Feel free to use and adapt this guide for your own learning or documentation purposes.
