# 🚀 Ansible EC2 Automation - Nginx Deployment with Passwordless SSH

## 📌 Project Overview

This project demonstrates how to automate software installation and service management on remote AWS EC2 instances using Ansible.

The automation includes:

- Configuring passwordless SSH authentication
- Managing remote Ubuntu EC2 instances
- Installing Nginx using Ansible
- Starting and enabling the Nginx service
- Verifying deployment remotely

---

## 🏗️ Architecture

```text
+-------------------+
|  Control Node     |
|  Ubuntu EC2       |
|  (Ansible Master) |
+---------+---------+
          |
          | SSH Key Authentication
          |
          v
+-------------------+
| Managed Node      |
| Ubuntu EC2        |
| Nginx Installed   |
+-------------------+
```

---

## 🛠️ Technologies Used

- AWS EC2
- Ubuntu Linux
- Ansible
- SSH
- Nginx

---

## 🔑 Passwordless SSH Authentication

### Generate SSH Key

On the Ansible Control Node:

```bash
ssh-keygen -t rsa -b 4096
```

### Copy Public Key to Managed Node

```bash
ssh-copy-id ubuntu@<TARGET_PRIVATE_IP>
```

Verify SSH login:

```bash
ssh ubuntu@<TARGET_PRIVATE_IP>
```

If login works without asking for a password, passwordless authentication is configured successfully.

---

## 📂 Project Structure

```text
Ansible-ec2-automation/
│
├── inventory
├── first-playbook.yml
├── README.md
```

---

## 📄 Inventory File

```ini
[webservers]
172.31.xx.xx ansible_user=ubuntu
```

---

## 📄 Ansible Playbook

```yaml
---
- name: Install and Start nginx
  hosts: webservers
  become: yes

  tasks:

    - name: Install nginx
      apt:
        name: nginx
        state: present
        update_cache: yes

    - name: Start nginx
      service:
        name: nginx
        state: started
        enabled: yes
```

---

## ▶️ Running the Playbook

Execute the playbook from the control node:

```bash
ansible-playbook -i inventory first-playbook.yml
```

---

## ✅ Deployment Result

The playbook successfully:

- Connected to the remote EC2 instance
- Installed Nginx
- Started the Nginx service
- Enabled Nginx to start automatically on boot

### Playbook Execution Output

```text
PLAY [Install and Start nginx]

TASK [Gathering Facts]
ok: [172.31.44.190]

TASK [Install nginx]
changed: [172.31.44.190]

TASK [Start nginx]
ok: [172.31.44.190]

PLAY RECAP
172.31.44.190 : ok=3 changed=1 unreachable=0 failed=0
```

---

## 🔍 Verification

Check Nginx status on the managed node:

```bash
sudo systemctl status nginx
```

Expected output:

```text
Active: active (running)
Loaded: loaded
enabled
```

---

## 🎯 Key Learnings

- Infrastructure as Code (IaC)
- Configuration Management using Ansible
- Passwordless SSH Authentication
- AWS EC2 Administration
- Service Management on Linux
- Automated Server Provisioning

---

## 🚀 Future Enhancements

- Use Ansible Roles
- Manage multiple EC2 instances
- Deploy custom web applications
- Integrate with Terraform
- Automate deployment using GitHub Actions
- Configure monitoring using Prometheus and Grafana

---

## 👨‍💻 Author

Ninad Tawde

GitHub: https://github.com/Ninad60

---