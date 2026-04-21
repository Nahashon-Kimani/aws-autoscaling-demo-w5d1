
# Hosting a Website on AWS EC2 with Apache2

## Prerequisites
- AWS account with EC2 access
- SSH client installed
- A website ready to deploy

## Steps

### 1. Launch an EC2 Instance
- Go to AWS Console → EC2 → Instances
- Click "Launch Instances"
- Select **Ubuntu 22.04 LTS** (free tier eligible)
- Choose **t3.micro** instance type
- Configure security group: Allow HTTP (80), HTTPS (443) and SSH (22)
- Create/select a key pair and download the `.pem` file
- Click Launch instance. 

### 2. Connect to Instance
```bash
chmod 400 your-key.pem
ssh -i your-key.pem ubuntu@your-instance-public_ip
```

### 3. Install Apache2
```bash
sudo apt update
sudo apt install apache2 unzip -y
sudo systemctl start apache2
sudo systemctl enable apache2
```

### 4. Deploy Your Website
```bash
cd /var/www/html
sudo rm index.html
# upload the zip file to EC2 using scp from local. 

```

Upload files directly:
```bash
scp -i your-key.pem -r ./website-files.zip ubuntu@your-instance-public_ip:/home/ubuntu
sudo mv /home/ubuntu/website-files.zip /var/www/html/
cd /var/www/html
sudo unzip website-files.zip
sudo mv website-files-folder/* .
```
Ensure that after unzipping, your website files (e.g., index.html) are directly inside `/var/www/html` and not in a subfolder.

### 5. Set Permissions
```bash
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html
```

### 6. Access Your Website
Visit `http://your-instance-public-ip` in your browser



### 7. Create and Tag an AMI (Amazon Machine Image)

- In the AWS Console, go to **EC2 → Instances**.
- Select your running instance.
- Click **Actions → Image and templates → Create image**.
- Enter a name and description for your AMI.
- Add tags by clicking **Add tag** (Key: `Name`, Value: `ASGAndALBClass`).
- Click **Create image**.
- To view your AMI, go to **EC2 → AMIs** in the left sidebar.