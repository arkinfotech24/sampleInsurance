# Ensurify – Sample Insurance Deployment (AAP Practice Project)

This is a practice Ansible Automation Platform (AAP) project for deploying a
fictional insurance company web application called **Ensurify**.

The project demonstrates:
- Inventory management
- Role-based automation
- Application deployment workflow
- AAP-compatible project structure

## Playbooks
- playbooks/install_dependencies.yml
- playbooks/deploy_app.yml
- playbooks/verify_app.yml

## How to Run (CLI)
ansible-playbook -i inventories/dev/hosts.ini playbooks/deploy_app.yml

## How to Use in AAP
1. Push this project to GitHub.
2. Create a Project in AAP pointing to your repo.
3. Create a Job Template using `playbooks/deploy_app.yml`.
4. Run the job.
