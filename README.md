<<<<<<< HEAD
# Ansible Nginx Web Server Automation

Ansible playbooks that configure nginx web servers and secure them with free Let's Encrypt SSL certificates.

## Overview

- **Control node:** `master-01` (Ubuntu), where Ansible runs
- **Managed nodes:** `web01` and `web02` (nginx web servers)
- **Domains:**
  - `web01.ebowb.online`
  - `web02.ebowb.online`
- **Certificates:** issued by Let's Encrypt using Certbot

## Project Structure

```
ansible-doc/
├── ansible.cfg
├── inventory.ini
├── playbooks/
│   └── SSL_cert.yml
└── README.md
```

## What the Playbook Does

`playbooks/SSL_cert.yml`:

1. Installs nginx, Certbot and the nginx plugin
2. Creates the web root directory (`/var/www/html`)
3. Creates an nginx site configuration for each host's domain
4. Enables the site and reloads nginx
5. Requests a Let's Encrypt certificate for each host
6. Configures HTTPS

## Prerequisites

- Ansible installed on the control node
- SSH access from `master-01` to `web01` and `web02`
- A user with sudo privileges on the web servers
- DNS A records pointing to the servers:

  | Host | Record type | Points to |
  |------|-------------|-----------|
  | web01 | A | `18.119.172.52` |
  | web02 | A | `3.148.232.45` |

- Ports **80** and **443** open in the firewall and cloud security group

## Variables

Set in the `vars:` section of `SSL_cert.yml`:

| Variable | Description | Value |
|----------|-------------|-------|
| `base_domain` | Base domain | `ebowb.online` |
| `domain` | Per-host domain | `{{ inventory_hostname }}.{{ base_domain }}` |
| `web_root` | nginx document root | `/var/www/html` |
| `certbot_email` | Email for certificate notices | `ebowb07@gmail.com` |

## Usage

1. Clone the repository:

   ```bash
   git clone https://github.com/EbowB/Ansible_Nginx-webserver-automation.git
   cd Ansible_Nginx-webserver-automation
   ```

2. Check connectivity:

   ```bash
   ansible all -m ping
   ```

3. Run the playbook:

   ```bash
   ansible-playbook playbooks/SSL_cert.yml
   ```

## Verification

```bash
curl -I https://web01.ebowb.online
curl -I https://web02.ebowb.online
```

Both should return `200 OK` or a `301` redirect.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `'web_root' is undefined` | Add `web_root: "/var/www/html"` to `vars:` |
| Certbot validation fails | Check the DNS records and that port 80 is open |
| `curl` can't connect on port 443 | Open port 443 in the security group and firewall |
=======

## Documentation
>>>>>>> 21a3acf (Add README and AWS architecture diagram)

Full project documentation is available on Notion:
[Automated Nginx Web Server Deployment and SSL Configuration Using Ansible](https://app.notion.com/p/Automated-Nginx-Web-Server-Deployment-and-SSL-Configuration-Using-Ansible-438a08af91c38043b0c5ee0f4f8ca7e3)

<<<<<<< HEAD

## Author

EbowB
=======
## Documentation

Full project documentation is available on Notion:
[Automated Nginx Web Server Deployment and SSL Configuration Using Ansible](https://app.notion.com/p/Automated-Nginx-Web-Server-Deployment-and-SSL-Configuration-Using-Ansible-438a08af91c38043b0c5ee0f4f8ca7e3)
>>>>>>> 21a3acf (Add README and AWS architecture diagram)
