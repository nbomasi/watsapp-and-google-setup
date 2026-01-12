# CodeDeploy Setup Checklist - Manual Steps in Order

## Understanding CodeDeploy Architecture First

**CodeDeploy has TWO parts:**

1. **CodeDeploy Service** (AWS Cloud)
   - Runs in AWS (you don't manage this)
   - Coordinates deployments
   - Tells agents what to do
   - Stores deployment history

2. **CodeDeploy Agent** (On Your EC2 Instance)
   - Runs on your EC2 instance
   - Listens for deployment commands
   - Downloads ZIP from S3
   - Extracts files
   - Runs your scripts
   - Reports back to the service

**Think of it like:**
- Service = "The Boss" (in the cloud, gives orders)
- Agent = "The Worker" (on EC2, does the actual work)

Everything that touches your files happens ON the EC2 instance via the agent.

---

## Prerequisites Checklist

Before starting, ensure you have:
- [ ] EC2 instance running (Amazon Linux 2 or Ubuntu)
- [ ] EC2 instance has SSH access
- [ ] Your application code in a Git repository
- [ ] CodeBuild has created an artifact ZIP in S3 (or you have a ZIP file ready)
- [ ] AWS Console access with appropriate permissions

---

## Step-by-Step Manual Setup (In Order)

### STEP 1: Create IAM Role for EC2 Instance

**What:** Give your EC2 instance permissions to download from S3 and write logs

**Where:** IAM Console → Roles

**Steps:**
1. Go to **IAM** → **Roles** → **Create role**
2. Select **AWS service** → **EC2** → **Next**
3. Click **Create policy** (opens in new tab/window)
   - Click **JSON** tab
   - Paste contents of `ec2-codedeploy-policy.json`
   - Click **Next**
   - Policy name: `EC2CodeDeployPolicy`
   - Description: `Allows EC2 to read S3 artifacts and write CodeDeploy logs`
   - Click **Create policy**
4. Go back to the role creation tab
5. Search for and select:
   - `EC2CodeDeployPolicy` (the one you just created)
   - `AmazonEC2RoleforAWSCodeDeploy` (AWS managed policy - search for it)
6. Click **Next**
7. Role name: `EC2CodeDeployRole`
8. Description: `IAM role for EC2 instance to work with CodeDeploy`
9. Click **Create role**
10. **Attach role to EC2 instance:**
    - Go to **EC2** → **Instances**
    - Select your EC2 instance
    - Click **Actions** → **Security** → **Modify IAM role**
    - Select `EC2CodeDeployRole`
    - Click **Update IAM role**

**✅ Checkpoint:** EC2 instance now has permissions

---

### STEP 2: Install CodeDeploy Agent on EC2

**What:** Install the agent that will execute deployments on your EC2 instance

**Where:** SSH into your EC2 instance

**Steps:**
1. SSH into your EC2 instance
2. Upload `scripts/install-codedeploy-agent.sh` to the instance, or clone your repo
3. Make it executable and run:
   ```bash
   chmod +x scripts/install-codedeploy-agent.sh
   # Replace us-east-1 with your AWS region
   sudo bash scripts/install-codedeploy-agent.sh us-east-1
   ```
4. Verify agent is running:
   ```bash
   sudo service codedeploy-agent status
   ```
   You should see: `The AWS CodeDeploy agent is running`

**Alternative (Quick Install):**
```bash
# For Amazon Linux 2 / RHEL
sudo yum update -y
sudo yum install -y ruby
sudo yum install -y wget
cd /home/ec2-user
wget https://aws-codedeploy-REGION.s3.REGION.amazonaws.com/latest/install
chmod +x ./install
sudo ./install auto
sudo service codedeploy-agent start

# For Ubuntu
sudo apt-get update
sudo apt-get install -y ruby
sudo apt-get install -y wget
cd /home/ubuntu
wget https://aws-codedeploy-REGION.s3.REGION.amazonaws.com/latest/install
chmod +x ./install
sudo ./install auto
sudo service codedeploy-agent start
```
Replace `REGION` with your AWS region (e.g., `us-east-1`, `eu-west-1`)

**✅ Checkpoint:** CodeDeploy agent is running on EC2

---

### STEP 3: Install Node.js on EC2 (If Not Already Installed)

**What:** Your app needs Node.js to run

**Where:** SSH into your EC2 instance

**Steps:**
```bash
# For Amazon Linux 2
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
source ~/.bashrc
nvm install 18
nvm use 18

# OR using yum (Amazon Linux 2)
sudo yum install -y nodejs npm

# For Ubuntu
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs
```

Verify:
```bash
node --version  # Should show v18.x.x
npm --version
```

**✅ Checkpoint:** Node.js 18 is installed

---

### STEP 4: Create Application Directory on EC2

**What:** Create the directory where your app will be deployed

**Where:** SSH into your EC2 instance

**Steps:**
```bash
sudo mkdir -p /var/www/abraham-training
sudo chown ec2-user:ec2-user /var/www/abraham-training
# Or for Ubuntu:
# sudo chown ubuntu:ubuntu /var/www/abraham-training
```

**✅ Checkpoint:** Directory exists and has correct permissions

---

### STEP 5: Create CodeDeploy Service Role

**What:** Role that CodeDeploy service uses to access AWS resources (S3, etc.)

**Where:** IAM Console → Roles

**Steps:**
1. Go to **IAM** → **Roles** → **Create role**
2. Select **AWS service** → **CodeDeploy** → **Next**
3. You'll see a policy: `AWSCodeDeployRole` - this is what we need
4. Click **Next**
5. Role name: `CodeDeployServiceRole` (or use default if it suggests one)
6. Click **Create role**

**Note:** AWS often pre-creates this role. Check if `AWSCodeDeployRole` already exists in your account.

**✅ Checkpoint:** Service role exists (or was already created)

---

### STEP 6: Create CodeDeploy Application

**What:** Container that holds your deployment groups and deployments

**Where:** CodeDeploy Console → Applications

**Steps:**
1. Go to **CodeDeploy** (search in AWS Console)
2. Make sure you're in the correct region (top-right corner)
3. Click **Applications** (left sidebar)
4. Click **Create application**
5. Fill in:
   - **Application name:** `abraham-training-app`
   - **Compute platform:** Select **EC2/On-premises**
6. Click **Create application**

**✅ Checkpoint:** Application created (you'll be taken to application page)

---

### STEP 7: Create Deployment Group

**What:** Defines which EC2 instances to deploy to and deployment settings

**Where:** CodeDeploy Console → Applications → Your Application

**Steps:**
1. You should be on the application page (after Step 6)
2. Click **Create deployment group**
3. Fill in:
   - **Deployment group name:** `abraham-training-dg`
   - **Service role:** Select `CodeDeployServiceRole` (or `AWSCodeDeployRole`)
4. **Deployment type:** Select **In-place deployment**
5. **Environment configuration:** Select **Amazon EC2 instances**
6. Under **Tags:**
   - **Key:** `Name`
   - **Value:** Your EC2 instance name (or use Instance IDs instead)
   - Click **Add tag**
   
   **OR use Instance IDs:**
   - Select **Instance IDs**
   - Click **Add instance ID**
   - Select your EC2 instance from the list
7. **Agent configuration:** Select **Never** (agent runs continuously)
8. **Deployment settings:** Select **CodeDeployDefault.AllAtOnce`
   - This deploys to all instances at once
9. **Load balancer:** Leave unchecked (unless you have one)
10. Click **Create deployment group**

**✅ Checkpoint:** Deployment group created

---

### STEP 8: Prepare Your Artifact (ZIP file) in S3

**What:** Ensure your deployment ZIP exists in S3

**Where:** S3 Console (or already done by CodeBuild)

**Options:**

**Option A: If CodeBuild already created it:**
1. Go to **S3** → Your bucket: `abraham-training-artifcodebuild-artifact1-1767952380`
2. Navigate to: `abraham-training-build/[build-id]/deployment.zip`
3. Note the full S3 path (you'll need it in Step 9)

**Option B: Manual upload:**
1. Create ZIP locally:
   ```bash
   zip -r deployment.zip . -x "node_modules/*" ".git/*" "*.md" ".env*" "buildspec.yml"
   ```
2. Go to **S3** → Your bucket
3. Click **Upload**
4. Select `deployment.zip`
5. Click **Upload**
6. Note the full S3 path: `s3://bucket-name/path/to/deployment.zip`

**✅ Checkpoint:** ZIP file exists in S3, know the full path

---

### STEP 9: Create Deployment

**What:** Actually trigger the deployment

**Where:** CodeDeploy Console → Applications → Your Application → Deployment Groups

**Steps:**
1. Go to **CodeDeploy** → **Applications** → `abraham-training-app`
2. Click on deployment group: `abraham-training-dg`
3. Click **Create deployment** (button at top)
4. Fill in:
   - **Revision type:** Select **My application is stored in Amazon S3**
   - **S3 location:**
     - **Bucket:** Select your bucket: `abraham-training-artifcodebuild-artifact1-1767952380`
     - **Key:** Navigate to your ZIP file (or paste the key path)
     - **Version:** Leave blank (or select specific version if using versioning)
   - **Deployment description:** `Initial deployment` (optional)
5. Click **Create deployment**

**✅ Checkpoint:** Deployment is running!

---

### STEP 10: Monitor Deployment

**What:** Watch the deployment progress

**Where:** CodeDeploy Console → Deployments

**Steps:**
1. You'll be redirected to the deployment page
2. Watch the **Deployment status** (refreshes automatically)
3. Check the progress:
   - **Pending** → **In Progress** → **Succeeded** or **Failed**
4. Click on individual steps to see logs:
   - **BeforeInstall** → `application_stop.sh`
   - **AfterInstall** → `install.sh`
   - **ApplicationStart** → `application_start.sh`
   - **ValidateService** → `validate_service.sh`
5. If it fails, click on the failed step to see error logs

**✅ Checkpoint:** Deployment completed (success or failure with logs)

---

## Quick Reference: Order Summary

```
1. Create EC2 IAM Role & Attach to Instance
   ↓
2. Install CodeDeploy Agent on EC2
   ↓
3. Install Node.js on EC2
   ↓
4. Create Application Directory on EC2
   ↓
5. Create CodeDeploy Service Role (or use existing)
   ↓
6. Create CodeDeploy Application
   ↓
7. Create Deployment Group
   ↓
8. Ensure Artifact ZIP exists in S3
   ↓
9. Create Deployment
   ↓
10. Monitor Deployment
```

---

## Where Things Happen

### On AWS Cloud (CodeDeploy Service):
- ✅ Stores deployment configuration
- ✅ Coordinates deployments
- ✅ Stores deployment history
- ✅ Manages deployment status
- ✅ Sends commands to agents

### On Your EC2 Instance (CodeDeploy Agent):
- ✅ Downloads ZIP from S3
- ✅ Extracts files to `/var/www/abraham-training`
- ✅ Runs `application_stop.sh`
- ✅ Runs `install.sh` (npm install)
- ✅ Runs `application_start.sh`
- ✅ Runs `validate_service.sh`
- ✅ Reports status back to service

**Everything that touches your files happens ON the EC2 instance!**

---

## Troubleshooting

### Agent Not Running
```bash
sudo service codedeploy-agent status
sudo service codedeploy-agent start
sudo service codedeploy-agent restart
```

### Check Agent Logs
```bash
# Amazon Linux 2 / RHEL
sudo tail -f /var/log/aws/codedeploy-agent/codedeploy-agent.log

# Ubuntu
sudo tail -f /var/log/aws/codedeploy-agent/codedeploy-agent.log
```

### Deployment Fails
1. Check deployment logs in CodeDeploy Console
2. Check agent logs on EC2
3. Verify IAM roles are attached correctly
4. Verify S3 bucket permissions
5. Verify scripts are executable and paths are correct
6. Check application directory permissions

### Can't Find EC2 Instance in Deployment Group
- Verify instance has the IAM role attached
- Verify agent is running: `sudo service codedeploy-agent status`
- Verify tags/instance IDs match what you specified
- Check that instance is in the same region as CodeDeploy application

---

## Next Steps After Successful Deployment

1. **Test your application:**
   ```bash
   curl http://localhost:3000/api/health
   ```

2. **Set up automatic deployments:**
   - Add CodeBuild post-build step to trigger CodeDeploy
   - Or set up CodePipeline

3. **Monitor your application:**
   - Set up CloudWatch alarms
   - Monitor application logs

4. **Future deployments:**
   - Just create a new deployment (Step 9)
   - Point to new ZIP file in S3
   - CodeDeploy handles the rest!
