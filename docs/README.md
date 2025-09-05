# Cloud-Native Gauntlet

> ⚔️ **Project Overview**
>
> This project is a full-stack, cloud-native challenge running 100% offline. It includes a Rust backend, Postgres, Keycloak, K3s, GitOps, and more—all orchestrated with Terraform, Ansible, and Kubernetes.
>
> **Day 1: Cluster Setup**
>
> 1. Provision VMs with Vagrant (or Multipass)
> 2. Use Terraform for infra as code
> 3. Configure and install K3s with Ansible
> 4. Set up a local container registry
>
> **Directory Structure**
> - backend/: Rust API
> - infra/: Infra as code (Vagrant, Terraform, Ansible)
> - manifests/: Kubernetes YAMLs
> - gitops/: Gitea, ArgoCD, CI/CD
> - docs/: Documentation
>
> **Getting Started**
>
> ```powershell
> # On Windows, run in PowerShell
> vagrant up
> # (Or use Multipass for lightweight VMs)
> # SSH into VMs and run Ansible playbook
> ansible-playbook -i inventory infra/ansible/install_k3s.yml
> ```
>
> **Next Steps:**
> - Expand infra/main.tf for more automation
> - Add inventory file for Ansible
> - Continue to backend setup (Day 2)