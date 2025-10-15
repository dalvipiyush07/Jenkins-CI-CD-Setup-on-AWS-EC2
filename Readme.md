# Jenkins CI/CD Setup on AWS EC2

**This project demonstrates setting up Jenkins on an AWS EC2 instance and automating directory creation and file deployment through Jenkins jobs.**

## Project Overview

**The setup involves:**

**AWS EC2 instance configurationC**

**Jenkins installation and setup**

**Automated directory creation via Jenkins**

**HTML file deployment using Jenkins pipelines**

![](./img/jenkins%20overview.png)

## Prerequisites

**AWS Account**

**EC2 Instance (Ubuntu)**

**Jenkins installed on EC2**

**Java JDK 17**

## Setup Steps

### 1. AWS EC2 Instance Configuration

**Instance Details:**

**Instance Name:** `new-jen`

**Instance ID:** `i-0e27705b473bf6250`

**Instance Type:** `t2.micro`

**Availability Zone:** `ap-south-1a`

**Public IPv4:** `13.233.125.176`

**Private IPv4:** `172.31.44.136`

![](./img/inctense.png)


### Security Group Configuration:

**SSH:** `Port 22`

**HTTP:** `Port 80`

**Custom TCP:** `Port 8080 (Jenkins)`
![](./img/sg.png)

### 2. System Initialization
```bash
# Set hostname
sudo hostnamectl set-hostname jenkins

# Update system packages
sudo apt update

# Install Java JDK 17
sudo apt install openjdk-17-jdk -y

# Apply changes
exec bash
```
### 3. Jenkins User Configuration

![](./img/conf.png)

**Added Jenkins user to sudoers with passwordless access:**
```bash
jenkins ALL=(ALL) NOPASSWD:ALL
```
### 4. Jenkins Jobs Configuration

**Job 1: Directory Creation**

**Job Name:** `dir-banav`

**Build Step:** `Execute Shell`

```bash
sudo mkdir /home/ubuntu/pahila-dir
```
![](./img/dir-done.png)

**Job 2: File Deployment**

**Job Name:** `dir-banav (updated configuration)`

**Build Step:** `Execute Shell`

```bash
sudo mkdir -p /home/ubuntu/pahila-dir
echo "Hello Jenkins" | sudo tee /home/ubuntu/pahila-dir/index.html
```
![](./img/code%20done.png)

### 5. Manual File Editing

**Accessed the created directory and verified the file:**

```bash
ubuntu@jenkins:~$ ls
pahila-dir

ubuntu@jenkins:~$ cd pahila-dir/
ubuntu@jenkins:~/pahila-dir$ ls
index.html

ubuntu@jenkins:~/pahila-dir$ sudo nano index.html
```
### File Content (`index.html`):

![](./img/code.png)

### System Information

**System Load:** `Normal`

**Disk Usage:**  `44.5% of 6.71GB`

**Memory Usage:**  `65%`

** Swap Usage:**  `0%`

**Users Logged In:** `1`

### Verification

**Directory Creation:** ` Verified through terminal commands`

**File Deployment:**  `Confirmed index.html file creation`

**Build Success:**  `Both Jenkins jobs completed successfully`

**Access Verification:**  `Able to navigate and edit created files`


##  Key Commands Used
```bash
# System commands
history
sudo hostnamectl set-hostname jenkins
sudo nano /etc/hosts
exec bash
sudo apt update
sudo apt install openjdk-17-jdk -y

# File system navigation
ls
cd pahila-dir/
sudo nano index.html
```
## Notes

**Jenkins is running on port 8080**

**Security group allows SSH, HTTP, and Jenkins access**

**Automated builds successfully create directories and deploy files**

**Manual verification confirms successful deployment**