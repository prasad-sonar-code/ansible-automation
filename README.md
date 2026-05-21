# ⚙️ Ansible Infrastructure Automation

Automated infrastructure setup and Docker management using Ansible playbooks.

## 📜 Playbooks

| Playbook | Description |
|---|---|
| `site.yml` | Sets up DevOps environment — directories, packages, config files |
| `docker-playbook.yml` | Manages Docker — pulls images, lists containers |

## 🚀 Features
- Automated package installation
- Directory and config file creation
- Docker image management
- System health check script generation
- Deployment logging

## 🛠️ Tech Stack
- Ansible
- Linux/Ubuntu
- Docker
- YAML

## ⚙️ Run
```bash
# Install Ansible
sudo apt install ansible -y

# Run main playbook
ansible-playbook -i inventory.ini site.yml

# Run Docker playbook
ansible-playbook -i inventory.ini docker-playbook.yml
```

## 👤 Author
Prasad Sonar — [GitHub](https://github.com/prasad-sonar-code)
