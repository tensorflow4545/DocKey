# Step-1 Instance Creation


## In this doc we will go through steps to create an ec2 instance as a starter from start to running, and will follow standard procedures to select instance type, operating system, and storage type and size, this also covers the scope of inbound rule permissions to be given at the time of instance creation.


### Step-1-Navigate to EC2 service from the aws console, you land on dashboard.

### Step-2-Click on the instances option from the sidebar, upon landing on the instance page on the top right you will get option to launch instance, click on it.

### Step-3-In Named and tags option add name of the instance, you can also add tags as per your requirement but it is not mandatory field to launch instance.

### Step-4-In Application and OS Images
- Select you AMI(Amazon Machine Image)-go with ubuntu for better flexibility.
- Select Architecture type from the list, possibly go with default one.

### Step-5-In Instance type 
- Select instance type
- Different instance types have different CPU, Memory, and on Demand pricing, compare based upon these matrics before selecting the instance type.
- We mostly go with t3.small for lightweight applications, and t3.medium or t3.large for medium to heavy application, the options are or wide varity so select as per you use case.

### Step-6-In Key Pair- These are the key to your instance out side of your aws account, it is s a set of cryptographic security credentials
- Click on create new key pair-try keeping different key pair for different instances.
- Give unique name to the key pair.
- Select key pair type, possible options are - RSA/ED25519 - we mostly go with RSA as selected by default.
- Select private key file type- pem/ppk - we mostly go with pem

### Step-7-In Network Settings 
- For Firewall(Security Group)- keep Create new Security group selected unless you already have a custom security group created for this instance or you intent to re-use a already created Security group.
- Click the Checkbox for the option of Allow SSH traffic from - keep ip whitelist to 0.0.0.0 that is all networks if you wish to access your server from anywhere or restrict to your ip address only-default port 22
- Click the Checkbox for the option Allow HTTPS traffic from the internet - keep ip whitelist to 0.0.0.0 as we need to allow https requests to your instance, if you want to restrict the request for certain ips you can set that too- default port 443.
- Click the Checkbox for the option Allow HTTP traffic from the internet - keep ip whitelist to 0.0.0.0 as we need to allow http requests to your instance, if you want to restrict the request for certain ips you can set that too- default port 80
- Keep all other options as default.

### Step-8-In Configure storage 
- Set the total Gib storage you need and the storage type.
- By default we have option of gp3, that serves our purpose.

### Step-9-Advanced Settings
- Try not touching that as we do not mostly need to make changes to it.

### Step-10-Launch Instance
- On the right side of the screen you will find option to **Launch Instance**.
- Verify the configuration for the instance before clicking on **Launch Instance**