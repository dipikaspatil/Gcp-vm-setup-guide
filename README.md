# GCP VM Setup Guide for Data Engineering Projects (DE Zoomcamp 1.4.1)

This repository provides a step-by-step guide to set up a Google Cloud Platform (GCP) virtual machine, enable secure SSH access, run Jupyter notebooks remotely, and prepare the environment for Terraform-based infrastructure provisioning. Inspired by [DataTalksClub's DE Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp).

---

## 🧰 Tools Used

* GCP (Google Compute Engine)
* SSH (with key-based auth)
* Docker & Docker Compose
* Python, Pip
* Jupyter Notebook
* Terraform
* Google Cloud CLI

---

## 📁 Project Structure

```
gcp-vm-setup-guide/
├── README.md
├── ssh-config-example
├── upload-data.ipynb
├── terraform/
│   ├── main.tf
│   └── variables.tf
└── scripts/
    ├── vm-setup.sh
    └── install-terraform.sh
```

---

## ⚙️ 1. Generate SSH Keys

```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

Leave the default path (`~/.ssh/id_rsa`).

---

## ☁️ 2. Upload Public Key to GCP

* Go to **Compute Engine > Metadata > SSH Keys**
* Paste contents of `~/.ssh/id_rsa.pub`

---

## 🖥️ 3. Create GCP VM

* OS: Ubuntu 22.04 LTS
* Machine: `e2-medium`
* Disk: 30GB
* Enable HTTP/HTTPS firewall if needed

---

## 🔐 4. SSH into VM

```bash
ssh <your-user>@<vm-external-ip>
```

Or use config:

```
# ~/.ssh/config
Host de-vm
    HostName <vm-ip>
    User <your-user>
    IdentityFile ~/.ssh/id_rsa
```

Then:

```bash
ssh de-vm
```

---

## 🐍 5. Install Software on VM

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install python3-pip docker.io docker-compose git unzip wget -y
sudo usermod -aG docker $USER
pip3 install pandas sqlalchemy psycopg2-binary jupyter notebook
```

Logout and re-login to refresh group membership.

---

## 📓 6. Run Jupyter Notebook

```bash
jupyter notebook --ip=0.0.0.0 --port=8888 --no-browser
```

On local machine:

```bash
ssh -L 8888:localhost:8888 de-vm
```

Access at: [http://localhost:8888](http://localhost:8888)

---

## 🌍 7. Install Terraform on VM

```bash
curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo apt-key add -
sudo apt-add-repository "deb [arch=amd64] https://apt.releases.hashicorp.com $(lsb_release -cs) main"
sudo apt update && sudo apt install terraform -y
```

---

## 🔐 8. Upload Google Credentials to VM

```bash
scp ~/.gc/your-creds.json de-vm:~/
```

---

## ☁️ 9. Install and Configure Google Cloud CLI

```bash
curl -O https://dl.google.com/dl/cloudsdk/channels/rapid/downloads/google-cloud-cli-*.tar.gz
# extract and run ./install.sh
./google-cloud-sdk/install.sh
gcloud init
```

---

## 🏗️ 10. Use Terraform

```bash
cd terraform
terraform init
terraform apply
```

---

## 💰 GCP Cost Tips

* Stop VM when not in use:

```bash
gcloud compute instances stop de-vm --zone=<your-zone>
```

* Start again:

```bash
gcloud compute instances start de-vm --zone=<your-zone>
```

* Delete if done:

```bash
gcloud compute instances delete de-vm --zone=<your-zone>
```

---

## 📌 Notes

* This repo **does not include** large data files or secrets
* You can use `.gitignore` to ignore sensitive files like `credentials.json`, or large CSVs

---

## 🧼 Cleanup

```bash
# On GCP
Delete VM & disk from Compute Engine

# On local
rm ~/.ssh/id_rsa ~/.ssh/id_rsa.pub
```

---

## 📎 Resources

* [DataTalksClub DE Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp)
* [Terraform GCP Provider](https://registry.terraform.io/providers/hashicorp/google/latest/docs)
* [GCP Free Tier](https://cloud.google.com/free)

---
