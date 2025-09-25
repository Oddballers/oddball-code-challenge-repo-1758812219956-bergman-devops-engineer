# oddball-code-challenge-repo-1758812219956-bergman-devops-engineer

# Coding Challenge

## Problem Description
Josh, for the Devops Engineer position, you'll be tasked with creating an automated infrastructure setup using Ansible and AWS. This challenge is designed to assess your skills at an intermediate level, so please ensure you follow the requirements closely.

## Requirements
- Create an Ansible playbook that provisions an EC2 instance on AWS.
- Use a security group that allows SSH access.
- Install a web server (Apache or Nginx) on the EC2 instance.
- Ensure the web server serves a simple HTML page.
- Implement error handling in your playbook.
- Document your code with comments.

## Technical Specifications  
- You must use Ansible version 2.9 or later.
- The playbook should be idempotent.
- All resources must be created in a specified AWS region (us-west-2).
- Use YAML for the playbook format.
- Ensure that sensitive data such as AWS credentials are handled securely and not hard-coded.

## Starter Files

### File 1: `inventory.ini`
```ini
[webservers]
ec2-instance ansible_host=127.0.0.1 ansible_user=ubuntu

[all:vars]
ansible_ssh_private_key_file=~/.ssh/my_key.pem
```

### File 2: `provision.yml`
```yaml
---
- name: Provision EC2 Instance
  hosts: webservers
  become: yes
  tasks:
    - name: Launch EC2 Instance
      ec2:
        key_name: my_key
        instance_type: t2.micro
        image: ami-12345678
        wait: yes
        region: us-west-2
        group: web-sg
        count: 1
      register: ec2

    - name: Add new instance to host group
      add_host:
        hostname: "{{ item.public_ip }}"
        groupname: webservers
      with_items: "{{ ec2.instances }}"

    - name: Install web server
      yum:
        name: httpd
        state: latest

    - name: Start web server
      service:
        name: httpd
        state: started
        enabled: yes

    - name: Create index.html
      copy:
        content: "<h1>Welcome to my web server!</h1>"
        dest: /var/www/html/index.html

    - name: Restart web server
      service:
        name: httpd
        state: restarted
```

### File 3: `variables.yml`
```yaml
---
aws_access_key: "YOUR_ACCESS_KEY"
aws_secret_key: "YOUR_SECRET_KEY"
aws_region: "us-west-2"
instance_type: "t2.micro"
ami_id: "ami-12345678"
security_group: "web-sg"
```

## Sample Data (if applicable)
N/A

## Evaluation Criteria
- Correctness of the Ansible playbook and its ability to provision the infrastructure.
- Code quality, including readability and documentation.
- Proper error handling and idempotency of the playbook.
- Security practices around handling sensitive data.

## Submission Instructions
Please submit your completed files as a ZIP archive containing the `inventory.ini`, `provision.yml`, and `variables.yml` files. Ensure that your code is executable and properly documented. Submit the ZIP file via the provided link in your application portal.