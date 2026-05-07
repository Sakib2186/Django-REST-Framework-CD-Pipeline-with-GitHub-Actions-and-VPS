# CD Pipeline for Django REST Framework Project Deployment on a VPS/Cloud Server

This guide explains how to set up a **Continuous Deployment (CD)** pipeline for a Django REST Framework project using **GitHub Actions** and a VPS/cloud server.

## Assumptions

For this example:

- The project is already located on the VPS.
- The project directory name is:

```bash
project1
```

- The full project path on the VPS is:

```bash
/root/project1
```

- The project has a virtual environment inside it:

```bash
/root/project1/venv
```

- The entire project was pulled into the directory using Git.
- The deployment branch is:

```bash
production
```

- The Django app is served using `systemd` and `nginx`.
- The systemd service/socket names are:

```bash
project1.service
project1.socket
```

---

# On Your VPS / Cloud Server

## Step 1: Generate a Deploy Key on the VPS

This key allows **GitHub Actions** to SSH into your VPS.

Run:

```bash
ssh-keygen -t ed25519 -C "github-actions-deploy-project1" -f ~/.ssh/github_deploy_project1_key
```

This key is repository-specific.

So, for every repository that you want to automate, you should generate a separate deploy key.

---

## Step 2: Add the Public Deploy Key to `authorized_keys`

Run:

```bash
cat ~/.ssh/github_deploy_project1_key.pub >> ~/.ssh/authorized_keys
```

This allows GitHub Actions to connect to your VPS using the private key.

---

## Step 3: Copy the Private Deploy Key

Run:

```bash
cat ~/.ssh/github_deploy_project1_key
```

Copy the entire output, including the beginning and ending lines:

```text
-----BEGIN OPENSSH PRIVATE KEY-----
...
-----END OPENSSH PRIVATE KEY-----
```

You will add this private key later as a GitHub repository secret.

---

## Step 4: Generate a GitHub Pull Key on the VPS

This key allows your VPS to pull code from GitHub.

Run:

```bash
ssh-keygen -t ed25519 -C "vps-deploy" -f ~/.ssh/id_ed25519
```

You only need to generate this key once and add it to your GitHub profile's SSH keys.

---

## Step 5: Copy the Public GitHub Pull Key

Run:

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the output.

Then go to GitHub and add it to your GitHub profile:

```text
GitHub → Settings → SSH and GPG keys → New SSH key
```

Paste the copied key and save it.

---

## Step 6: Allow Passwordless Restart for Required Services

Run:

```bash
sudo visudo
```

In the editor, scroll to the bottom and add the following line:

```bash
root ALL=(ALL) NOPASSWD: /bin/systemctl restart project1.socket project1.service nginx
```

Save and exit.

If you are using `nano`, use:

```text
Ctrl + X → Y → Enter
```

This allows the deployment script to restart the required services without asking for a password.

---

## Step 7: Go to the Project Directory on the VPS

Run:

```bash
cd /root/project1
```

---

## Step 8: Set the Git Remote URL to SSH

Run:

```bash
git remote set-url origin git@github.com:organization/project1.git
```

Replace this with your actual GitHub SSH repository URL.

You can copy the SSH URL from your GitHub repository:

```text
GitHub Repository → Code → SSH
```

Example:

```bash
git remote set-url origin git@github.com:your-organization/project1.git
```

---

# On GitHub

## Step 9: Add Repository Secrets

Go to your GitHub repository:

```text
Repo → Settings → Secrets and variables → Actions → New repository secret
```

Add the following secrets:

| Secret Name | Value |
|---|---|
| `VPS_HOST` | Your VPS IP address |
| `VPS_USER` | `root` |
| `VPS_SSH_KEY` | Output of `cat ~/.ssh/github_deploy_project1_key` |
| `VPS_PORT` | `22` |

Example:

```text
VPS_HOST=123.123.123.123
VPS_USER=root
VPS_PORT=22
```

For `VPS_SSH_KEY`, paste the full private key including:

```text
-----BEGIN OPENSSH PRIVATE KEY-----
...
-----END OPENSSH PRIVATE KEY-----
```

---

# In Your Local Project Directory

## Step 10: Create the GitHub Actions Workflow File

Inside your local `project1` root directory, create the following file:

```bash
.github/workflows/deploy.yml
```

If the directories do not exist, create them:

```bash
mkdir -p .github/workflows
touch .github/workflows/deploy.yml
```

---

## Step 11: Add the Deployment Workflow

Paste the following code into:

```bash
.github/workflows/deploy.yml
```

```yaml
name: Deploy to Production

on:
  push:
    branches:
      - production # Change this branch name if you want to trigger deployment from a different branch

jobs:
  deploy:
    name: SSH Deploy to VPS
    runs-on: ubuntu-latest

    steps:
      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1.0.3 # Pre-defined GitHub Action that helps set up SSH connection easily
        with:
          host: ${{ secrets.VPS_HOST }}
          username: ${{ secrets.VPS_USER }}
          key: ${{ secrets.VPS_SSH_KEY }}
          port: ${{ secrets.VPS_PORT }}
          script_stop: true
          script: |
            set -e

            cd /root/project1

            git pull origin production

            source venv/bin/activate

            pip install -r requirements.txt --quiet

            python3 manage.py makemigrations
            python3 manage.py migrate
            python3 manage.py collectstatic --noinput

            sudo systemctl restart project1.service project1.socket nginx

            # Optional: Restart Celery workers if your project uses Celery
            # supervisorctl restart celery-worker celery-beat

            echo "Deployment complete!"
```

---

## Step 12: Commit and Push to the Production Branch

Commit your workflow file:

```bash
git add .github/workflows/deploy.yml
git commit -m "Add production deployment workflow"
```

Push to the `production` branch:

```bash
git push origin production
```

After pushing, go to your GitHub repository and open:

```text
Actions
```

You should see the deployment workflow running.

---

# Full Deployment Flow

Once this setup is complete, the deployment flow will be:

1. You push code to the `production` branch.
2. GitHub Actions starts the workflow.
3. GitHub Actions connects to your VPS using SSH.
4. The VPS pulls the latest code from the `production` branch.
5. The virtual environment is activated.
6. Python dependencies are installed.
7. Django migrations are created and applied.
8. Static files are collected.
9. `project1.service`, `project1.socket`, and `nginx` are restarted.
10. Deployment completes.

---

# Notes

## Repository-Specific Deploy Key

The key generated with:

```bash
ssh-keygen -t ed25519 -C "github-actions-deploy-project1" -f ~/.ssh/github_deploy_project1_key
```

is specific to this repository/deployment setup.

If you have another project, generate another deploy key for that project.

---

## GitHub Pull Key

The key generated with:

```bash
ssh-keygen -t ed25519 -C "vps-deploy" -f ~/.ssh/id_ed25519
```

allows your VPS to pull code from GitHub.

This key should be added to your GitHub profile SSH keys.

---

## Optional Celery Restart

If your project uses Celery with Supervisor, uncomment this line in the workflow:

```bash
supervisorctl restart celery-worker celery-beat
```

If you do not use Celery, leave it commented or remove it.

---

## Important

Make sure your VPS can successfully pull from GitHub before running the GitHub Actions deployment.

You can test this manually on the VPS:

```bash
cd /root/project1
git pull origin production
```

If this works, GitHub Actions should also be able to deploy successfully.

## Improvement

Sometimes the VPS may fail to pull the codes from the repository due to poor network.

You can update the intructions in the job to try for 3 times with 10 mintues interval

```yaml
name: Deploy to Production

on:
  push:
    branches:
      - production

jobs:
  deploy:
    name: SSH Deploy to VPS
    runs-on: ubuntu-latest

    steps:
      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.VPS_HOST }}
          username: ${{ secrets.VPS_USER }}
          key: ${{ secrets.VPS_SSH_KEY }}
          port: ${{ secrets.VPS_PORT }}
          script_stop: true
          script: |
            set -e

            MAX_RETRIES=3
            RETRY_DELAY=600
            ATTEMPT=0

            deploy() {
              cd /root/project1
              git pull origin production
              source venv/bin/activate
              pip install -r requirements.txt --quiet
              python3 manage.py makemigrations
              python3 manage.py migrate
              sudo systemctl restart projec1.socket project1.service nginx
              supervisorctl restart celery-worker celery-beat
              echo "Deployment complete!"
            }

            until deploy; do
              ATTEMPT=$((ATTEMPT + 1))
              if [ "$ATTEMPT" -ge "$MAX_RETRIES" ]; then
                echo "All $MAX_RETRIES attempts failed. Deployment aborted."
                exit 1
              fi
              echo "Attempt $ATTEMPT failed. Retrying in 10 minutes..."
              sleep $RETRY_DELAY
            done
```
