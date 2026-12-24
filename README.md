# Automated Nginx Web Server Deployment and SSL Configuration Using Ansible

## 1. Project Overview

- Project name: Automated Nginx Web Server Deployment and SSL Configuration Using Ansible
- Author: EbowB
- GitHub repo: https://github.com/EbowB/Ansible_Nginx-webserver-automation
- Status: Completed. All planned objectives were achieved.
- Summary: Ansible automates nginx installation and Let’s Encrypt SSL setup on two webservers (nodes) from a single control node (master).

## 2. Purpose

- Remove manual, error-prone server setup.
- Get consistent, repeatable deployments.
- Secure web traffic with free, trusted SSL certificates.
- Practice infrastructure as code

## 3. Scope

**In scope**

- Install and configure nginx on web01 and web02
- Issue Let's Encrypt certificates for `web01.ebowb.online` and `web02.ebowb.online`
- Enable HTTPS
- Version control on GitHub

**Out of scope**

- Load balancer
- Apex (`ebowb.online`) and `www` domains
- Application deployment and database setup
- Monitoring and automatic backups

## 4. Architecture
<img width="951" height="682" alt="image" src="https://github.com/user-attachments/assets/da1262ce-111c-445c-910e-0f75ef0bbef4" />

| Node | Role | Hostname | IP |
| --- | --- | --- | --- |
| master-01 | Ansible control node | master-01 | 3.133.79.207 |
| node01 | nginx web server | web01.ebowb.online | 18.119.172.52 |
| node02 | nginx web server | web02.ebowb.online | 3.148.232.45 |

<img width="1908" height="313" alt="image" src="https://github.com/user-attachments/assets/8d31c932-acf3-41b6-88ef-156ae9c0f445" />

## 5. Prerequisites

- Ubuntu servers with SSH access from `master-01`
- Ansible installed on the control node
- A sudo-enabled user (`ubuntu`, or the `autoadmin` service account)
- Registered domain (`ebowb.online`) with DNS A records for `web01` and `web02` on Namecheap
- Ports 22, 80 and 443 open in the security group and firewall
- GitHub account and a Personal Access Token

## **6. Tools and Technologies**

| Tool | Purpose |
| --- | --- |
| Ansible | Automation |
| nginx | Web server |
| Certbot / Let's Encrypt | SSL certificates |
| Namecheap | DNS |
| AWS EC2 | Hosting [confirm] |
| Git / GitHub | Version control |
| VS Code (Remote-SSH) | Editing |

## Project Structure

```
ansible-doc/
├── ansible.cfg
├── inventory.ini
├── playbooks/
│   └── SSL_cert.yml
└── README.md
```

8. Implementation Steps
<img width="1908" height="313" alt="image" src="https://github.com/user-attachments/assets/6cf9f5f1-acdb-4e67-9352-3cf635b56c0d" />

On the master-01 server which will be our dedicated Ansible server, run the following commands to to install python3 and all it dependencies which is required for ansible to function

sudo apt install pipx -y
pipx ensurepath

<img width="1360" height="841" alt="image" src="https://github.com/user-attachments/assets/58d251a4-7e64-4682-a324-efdba086d9e7" />
<img width="1492" height="256" alt="image" src="https://github.com/user-attachments/assets/47a015f8-7286-47d5-b11e-7da510d88c44" />

Run the following command to install ansible and it dependencies
sudo apt install ansible-core
<img width="1555" height="858" alt="image" src="https://github.com/user-attachments/assets/0cb8a108-06a9-4f19-917d-27460d10a200" />

Verify outcome and versions installed:
ansible --version
<img width="1561" height="412" alt="image" src="https://github.com/user-attachments/assets/aed109ab-0985-410b-8432-71c9e4cc9d07" />
Next create a directory which will contain all the ansible configuration files and docs.
<img width="1279" height="157" alt="image" src="https://github.com/user-attachments/assets/4a5afb86-38e7-40f5-a6c1-d197586d032f" />

Afterwards, we can now begin to create our config files. First will be our Inventory file which houses our servers and their IP addresses.

We now create our inventory file
nano inventory.ini

At this point we can conveniently upload our private key pair inside our local system into the master node. This will be the key which the public keys contained inside the peer nodes during provisioning, will connect to for a handshake to be established before receiving resources from the master node.
<img width="1660" height="685" alt="image" src="https://github.com/user-attachments/assets/345dc86e-114d-4f4c-9aaa-e2595169cd9b" />

<img width="975" height="402" alt="image" src="https://github.com/user-attachments/assets/7aab927f-9f86-482e-a392-fd7f560889cd" />
Next step is to configure our ansible.cfg which will also point to the location where the private key is located, among other relevant information.
<img width="1054" height="382" alt="image" src="https://github.com/user-attachments/assets/bb50b586-19b4-42ae-a258-d71edf536a92" />
<img width="1180" height="421" alt="image" src="https://github.com/user-attachments/assets/1c040f5b-567b-477d-b0f1-de2440f24330" />

Remember to change the permission on the private key.
<img width="738" height="96" alt="image" src="https://github.com/user-attachments/assets/323d0b78-fe07-46dc-9ac2-9b3f485683a0" />

Now we can run some adhoc ansible commands to test connectivity among the 3 servers.
<img width="1138" height="553" alt="image" src="https://github.com/user-attachments/assets/abd973ae-b87e-45e4-b6d1-fa896d20b1b4" />

Successful outcome, now we can proceed to generate our playbook which is a compilation of the tasks we want to achieve.
<img width="1155" height="460" alt="image" src="https://github.com/user-attachments/assets/0e7a427b-77b8-4002-89a4-44333627a7c4" />
<img width="1072" height="751" alt="image" src="https://github.com/user-attachments/assets/3ff382aa-b44b-4cda-b08d-7cadec26fc4c" />

<img width="1179" height="291" alt="image" src="https://github.com/user-attachments/assets/4447c5fb-3821-4d1d-ae59-6ded5816c367" />

Next, let’s confirm Nginx is not already running inside the two nodes:
<img width="1090" height="189" alt="image" src="https://github.com/user-attachments/assets/f82e3534-15b1-41b1-8623-3c8bbb43015d" />
<img width="1072" height="177" alt="image" src="https://github.com/user-attachments/assets/bb394375-061f-4ccb-b3d7-23b6dbfdaed2" />

This is good time to pause and register a domain for the two nodes. We use Namecheap for the domain registry.
<img width="1510" height="856" alt="image" src="https://github.com/user-attachments/assets/04d1bd22-f597-46d2-94ca-6405b29d0f8a" />

Trigger the playbook:
ansible-playbook playbooks/nginx-installation.yml
<img width="1135" height="913" alt="image" src="https://github.com/user-attachments/assets/87d1e3c5-e67f-4c9b-b335-29da0b04ed90" />

<img width="1093" height="306" alt="image" src="https://github.com/user-attachments/assets/3e2e4d53-2ccd-4538-bb4a-4359996c678e" />

Results on the web UI:
Node-01 UI
<img width="1890" height="978" alt="image" src="https://github.com/user-attachments/assets/ffea1377-2b58-478e-9cba-68d983cb194d" />
<img width="1890" height="978" alt="image" src="https://github.com/user-attachments/assets/6fd29a01-a50e-4b7e-a5f1-78a61de66688" />

Node-02 UI
<img width="1861" height="892" alt="image" src="https://github.com/user-attachments/assets/76eb6d68-fe89-4962-85db-f5d8a69941ab" />

<img width="1848" height="921" alt="image" src="https://github.com/user-attachments/assets/4501e93e-a1bb-4bdb-b717-32ef83beee32" />

Finally, let’s use Ansible to install and configure Let’s Encrypt to secure the website via SSL certificate
<img width="820" height="921" alt="image" src="https://github.com/user-attachments/assets/dc7e58fe-40d4-4ff8-ac31-51e3bc37ac82" />

Trigger the playbook :
ansible-playbook playbooks/SSL_cert.yml

<img width="1357" height="800" alt="image" src="https://github.com/user-attachments/assets/fc2d74ad-ff9a-488f-954d-8a610dd48724" />
<img width="823" height="243" alt="image" src="https://github.com/user-attachments/assets/a12ea31a-ed7f-48e5-b896-b2845476317b" />

Successful outcome.

Now we can verify the SSL certificate on the nodes:

‘https’ achieved for Node-01 (web01)
<img width="1665" height="804" alt="image" src="https://github.com/user-attachments/assets/ac3572b6-4286-454d-aaed-8a7f618dc1cd" />

‘https’ achieved for Node-02 (web02)
<img width="1737" height="859" alt="image" src="https://github.com/user-attachments/assets/f49c30b2-a11b-45dd-82bf-008a57988919" />

## 9. Challenges and Solutions

| Challenge | Cause | Solution |
| --- | --- | --- |
| syntax errors | indentation misconfiguration | fixed the faulty indentations |
| Port 443 connection failed | No certificate yet, or the port was blocked | Ran the playbook and opened the ports |
| Git push failed (src refspec main) | Committed before staging | Ran git add ., then committed and pushed |

## 10. Security Considerations

- Key-based SSH, no passwords
- No secrets committed to GitHub
- Certificates auto-renew through Certbot

## 11. Future Improvements

- Add a load balancer
- Use Ansible roles
- Use Ansible Vault for secrets
- Add monitoring and a CI/CD pipeline

# 12. Conclusion

The project successfully achieved its objectives by automating the deployment and configuration of Nginx web servers using Ansible. The implementation demonstrated the effectiveness of Infrastructure as Code (IaC) principles in simplifying server administration, improving deployment consistency, and reducing manual configuration efforts.

# Key Achievements

Centralized Automation: Successfully configured a single Ansible control node (master-01) to remotely manage and automate deployments across two web servers.

Automated Nginx Installation: Used Ansible playbooks to install and configure Nginx on both target servers, eliminating the need for repetitive manual installations.

HTTPS Implementation: Successfully obtained and configured free Let's Encrypt SSL/TLS certificates using Certbot to enable secure HTTPS communication.

Successful Web Server Deployment: Both web01.ebowb.online and web02.ebowb.online were successfully configured to serve web traffic over HTTPS.

SSH-Based Remote Management: Gained practical experience configuring SSH key-based authentication to establish secure communication between the Ansible control node and managed servers.

DNS Configuration: Configured domain name resolution to ensure both web server hostnames correctly resolved to their respective servers.

Consistent and Repeatable Deployments: Demonstrated how Ansible playbooks standardize server configurations and enable deployments to be reproduced across multiple systems.

Reduced Manual Intervention: Minimized repetitive administrative tasks and the potential for human error through automated installation and configuration.

Troubleshooting and Debugging: Strengthened troubleshooting skills by identifying and resolving issues related to Ansible playbooks, SSH connectivity, DNS resolution, and SSL certificate configuration.

Version Control Integration: Gained hands-on experience using Git to track configuration changes, manage automation scripts, and maintain project documentation.

# Key Lessons Learned

Infrastructure as Code (IaC): Developed a stronger understanding of how infrastructure configuration can be defined, managed, and maintained through code rather than manual processes.

Configuration Management: Learned how Ansible simplifies the administration of multiple servers from a centralized control node.

Security Best Practices: Reinforced the importance of SSH key-based authentication, SSL/TLS certificates, and HTTPS in securing web infrastructure.

Automation Efficiency: Demonstrated how automation improves deployment speed, consistency, reliability, and operational efficiency.

Scalability: Established a reusable automation approach that can be extended to additional web servers with minimal configuration changes.

Real-World DevOps Experience: Strengthened practical skills in Linux administration, Ansible, Nginx, DNS, Certbot, Git, and automated infrastructure deployment.

# Final Outcome
Successfully deployed and configured two Nginx web servers using a centralized Ansible control node.
Enabled HTTPS connectivity on both web servers using Let's Encrypt SSL/TLS certificates.
Established a repeatable, automated deployment process that reduces manual configuration and improves consistency.
Built a practical foundation for more advanced DevOps, Infrastructure as Code, configuration management, and cloud automation projects.

Overall, this project demonstrated how Ansible can transform traditional manual server administration into a more efficient, secure, scalable, and repeatable infrastructure management process.

## **13. References**

- Ansible docs: https://docs.ansible.com
- Certbot: https://certbot.eff.org
- nginx docs: https://nginx.org/en/docs/


## Author

Ebow Biney














