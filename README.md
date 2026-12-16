# terraform-practice

Terraform provisions an AWS web server and automatically creates or updates
`inventory.ini` with the instance's public IP when you run `terraform apply`.
The inventory uses `/home/manju/.ssh/id_ed25519` as its SSH private key path.

Run `terraform init` once, then `terraform apply`. After the apply completes,
use `ansible-playbook -i inventory.ini apache.yml` to configure the server.
