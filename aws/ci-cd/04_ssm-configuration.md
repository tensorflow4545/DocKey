# 04 – SSM Agent Configuration

## 1. Purpose
GitHub Actions uses Systems Manager Run Command to execute the deployment script on the single EC2 instance. The instance must be a managed node and show as **Online**.

## 2. Verify SSM Agent on Ubuntu
Connect to the instance using the approved access method and run:
```bash
snap list amazon-ssm-agent
snap services amazon-ssm-agent
```

If installed as a snap, the service may not be named `amazon-ssm-agent.service` in systemd. Do not assume that a missing systemd unit means the agent is absent.

For a systemd installation:
```bash
sudo systemctl status amazon-ssm-agent
```

## 3. Install SSM Agent if missing
Use the current AWS Systems Manager Agent installation instructions for the instance's Ubuntu version and architecture. Example for Ubuntu x86_64 in ap-south-1:
```bash
cd /tmp
curl -o amazon-ssm-agent.deb \
  https://s3.ap-south-1.amazonaws.com/amazon-ssm-ap-south-1/latest/debian_amd64/amazon-ssm-agent.deb
sudo dpkg -i amazon-ssm-agent.deb
sudo systemctl enable amazon-ssm-agent
sudo systemctl start amazon-ssm-agent
sudo systemctl status amazon-ssm-agent
```
If the instance is ARM64, use the ARM64 package instead. Confirm the current package URL and installation method against AWS documentation before running.

## 4. Network requirements
The instance needs outbound HTTPS connectivity to Systems Manager endpoints and ECR/S3 image-layer endpoints. No inbound SSH is required for SSM itself. For private subnets, configure the required VPC endpoints or NAT egress.

## 5. Verify in AWS Console
1. Open **Systems Manager → Fleet Manager → Managed nodes**.
2. Select the instance.
3. Confirm ping status is **Online**.

CLI check:
```bash
aws ssm describe-instance-information \
  --region ap-south-1 \
  --filters Key=InstanceIds,Values=<EC2_INSTANCE_ID> \
  --query 'InstanceInformationList[].[InstanceId,PingStatus,PlatformName,AgentVersion]' \
  --output table
```

## 6. Test Run Command
```bash
aws ssm send-command \
  --region ap-south-1 \
  --instance-ids <EC2_INSTANCE_ID> \
  --document-name "AWS-RunShellScript" \
  --parameters 'commands=["whoami","hostname","docker --version"]'
```
Capture the returned `CommandId`, then:
```bash
aws ssm get-command-invocation \
  --region ap-south-1 \
  --command-id <COMMAND_ID> \
  --instance-id <EC2_INSTANCE_ID>
```

SSM RunShellScript normally executes as root on Linux. Deployment script permissions and ownership should account for this.
