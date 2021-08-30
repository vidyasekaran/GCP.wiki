Follow below to create compute engine using terraform

https://youtu.be/5_DHR5wVVRo

Reference 

https://registry.terraform.io/providers/hashicorp/google/latest/docs

https://cloud.google.com/community/tutorials/managing-gcp-projects-with-terraform

Exercise to create a compute engine in GCP using Terraform

1. From GCP Cloud Shell installed terraform using
   wget https://releases.hashicorp.com/terraform/1.0.5/terraform_1.0.5_linux_amd64.zip

2. Create a service account with "owner" permission and generate key file and store it in home location

3. Below is the main.tf and key.json is the  key generated while creating service account.

4. execute > terraform init, plan and then apply

provider "google" {
  credentials = file("key.json")
  project = "youtube-demo-255723"
  region  = "us-central1"
  zone    = "us-central1-c"
}

resource "google_compute_instance" "appserver" {
  name = "secondary-application-server"
  machine_type = "f1-micro"

  boot_disk {
   initialize_params {
     image = "debian-cloud/debian-9"
   }
}
 network_interface {
   network = "default"
}
}


