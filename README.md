# terraform-practice

Terraform provisions an AWS web server and automatically creates or updates
`inventory.ini` with the instance's public IP when you run `terraform apply`.
The inventory uses `/home/manju/.ssh/id_ed25519` as its SSH private key path.

Run `terraform init` once, then `terraform apply`. After the apply completes,
use `ansible-playbook -i inventory.ini apache.yml` to configure the server.

### Terraform EC2 Instance
![terraform_created_ec2_instance](https://github.com/user-attachments/assets/9e0d5679-9fd4-4c5d-8e30-3fd8612e66f4)

### Apache Webpage Output
![Apache_Webpage](https://github.com/user-attachments/assets/b6fb6cca-64bb-4fb0-b4b8-8d76469d294a)
