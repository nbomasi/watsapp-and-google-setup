# Setting Up Automatic Builds for CodeCommit

## Important: CodeCommit vs GitHub

**CodeCommit does NOT support CodeBuild webhooks/event triggers** like GitHub does. The "Create trigger" button in CodeBuild is for GitHub/Bitbucket webhooks, NOT for CodeCommit.

For CodeCommit, you have **two options**:

---

## Option 1: Use CodePipeline (Recommended - Full CI/CD)

CodePipeline provides automatic builds on CodeCommit pushes:

1. **Go to CodePipeline Console**
2. **Create pipeline**
3. **Configure:**
   - **Source stage**: CodeCommit → `nodejs-app` → `main` branch
   - **Build stage**: CodeBuild → `codebuid-project`
   - **Deploy stage**: CodeDeploy → Your application and deployment group
4. **Save**

**Result**: Every push to CodeCommit automatically triggers CodeBuild → CodeDeploy

---

## Option 2: Use CloudWatch Events (EventBridge) - Build Only

Set up a CloudWatch Events rule to trigger CodeBuild on CodeCommit pushes:

### Using AWS Console:

1. **Go to CloudWatch Events (EventBridge) Console**
2. **Create rule**
3. **Configure:**
   - **Event source**: **Event pattern**
   - **Service name**: **CodeCommit**
   - **Event type**: **CodeCommit Repository State Change**
   - **Specific resource**: Select `nodejs-app` repository
   - **Specific branch**: `main`
4. **Add target**:
   - **Target type**: **CodeBuild project**
   - **Project**: `codebuid-project`
5. **Configure permissions** (create new role or use existing)
6. **Create rule**

### Using AWS CLI:

```bash
# Get repository ARN
REPO_ARN=$(aws codecommit get-repository --repository-name nodejs-app --region eu-west-1 --query 'repositoryMetadata.arn' --output text)

# Create EventBridge rule
aws events put-rule \
  --name codebuild-nodejs-app-trigger \
  --event-pattern "{\"source\":[\"aws.codecommit\"],\"detail-type\":[\"CodeCommit Repository State Change\"],\"detail\":{\"referenceType\":[\"branch\"],\"referenceName\":[\"main\"]},\"resources\":[\"$REPO_ARN\"]}" \
  --region eu-west-1 \
  --state ENABLED

# Add CodeBuild as target
PROJECT_ARN=$(aws codebuild batch-get-projects --names codebuid-project --region eu-west-1 --query 'projects[0].arn' --output text)
ROLE_ARN=$(aws iam get-role --role-name CodeBuildServiceRole --query 'Role.Arn' --output text)

aws events put-targets \
  --rule codebuild-nodejs-app-trigger \
  --targets "Id=1,Arn=$PROJECT_ARN,RoleArn=$ROLE_ARN" \
  --region eu-west-1
```

---

## Option 3: Manual Trigger (Current Setup)

Currently, you need to manually trigger builds:
- Go to CodeBuild Console
- Select `codebuid-project`
- Click **Start build**

---

## Recommendation: Use CodePipeline

For automated CodeCommit → CodeBuild → CodeDeploy, **CodePipeline is the best solution**:

### Benefits:
- ✅ Automatic builds on push
- ✅ Automatic deployments after build
- ✅ Visual pipeline view
- ✅ Easy to set up
- ✅ Full CI/CD automation

### Setup Steps:
1. **CodePipeline Console** → **Create pipeline**
2. **Source**: CodeCommit → `nodejs-app` → `main`
3. **Build**: CodeBuild → `codebuid-project`
4. **Deploy**: CodeDeploy → Your application/deployment group
5. **Save**

**Result**: Complete automation from git push to deployment!

---

## Current Configuration

- **CodeCommit Repository**: `nodejs-app`
- **Default Branch**: `main`
- **CodeBuild Project**: `codebuid-project`
- **Region**: `eu-west-1`

---

## Summary

- **CodeCommit + CodeBuild**: Use **CodePipeline** or **CloudWatch Events**
- **GitHub + CodeBuild**: Use **Event triggers** (webhooks)
- **Recommendation**: Use **CodePipeline** for full automation
