
# Ansible Configuration Management Project

## Project Overview
This project demonstrates configuration management and infrastructure automation using Ansible on Ubuntu Linux.

## Technologies Used
- Ansible
- Ubuntu Linux
- Nginx
- YAML
- HTML and CSS
- Git and GitHub

## Project Structure

```text
ansible-automation-project/
├── inventory.ini
├── playbook.yml
├── index.html
└── README.md
```

## Tasks Automated
1. Updated Ubuntu package cache.
2. Installed Nginx web server.
3. Started and enabled the Nginx service.
4. Deployed a custom HTML website.
5. Configured website file ownership and permissions.

## How to Run

Clone the repository and enter the project folder.

```bash
ansible -i inventory.ini local -m ping
ansible-playbook -i inventory.ini playbook.yml -K
```

## Verification

Open the browser and visit:

http://localhost

## Learning Outcomes
- Understanding Ansible inventory files.
- Writing and executing YAML playbooks.
- Automating Linux package installation.
- Managing Linux services.
- Deploying websites using Ansible.
