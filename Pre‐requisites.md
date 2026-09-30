Welcome to the hello-policy-app wiki!

****Prepare the Jenkins EC2 machine -****
The commands below assume Ubuntu. If the instance uses Amazon Linux, use the corresponding package manager.

sudo apt-get update

sudo apt-get install -y \
  ca-certificates \
  curl \
  gnupg \
  git \
  jq \
  unzip \
  python3 \
  python3-venv \
  python3-pip

sudo install -m 0755 -d /etc/apt/keyrings

curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update

sudo apt-get install -y docker-ce docker-ce-cli containerd.io

sudo usermod -aG docker jenkins
sudo systemctl enable docker
sudo systemctl restart docker
sudo systemctl restart jenkins

Sign out and reconnect if you are running Docker directly as your own Linux user.

****Install AWS CLI v2****

cd /tmp

curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" \
  -o awscliv2.zip

unzip -q awscliv2.zip

sudo ./aws/install --update

aws --version

****Install Conftest****

Pin a reviewed version rather than dynamically installing an unknown latest release:

CONFTEST_VERSION="0.45.0"

curl -L "https://github.com/open-policy-agent/conftest/releases/download/v${CONFTEST_VERSION}/conftest_${CONFTEST_VERSION}_Linux_x86_64.tar.gz" -o /tmp/conftest.tar.gz

sudo tar -xzf /tmp/conftest.tar.gz -C /usr/local/bin conftest

conftest --version


****Install Trivy****

Use Aqua Security’s supported installation method for your OS, then verify:
# Update package list
sudo apt update

# Install prerequisites
sudo apt install wget apt-transport-https gnupg lsb-release -y

# Add Aqua Security’s official Trivy repo
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | sudo apt-key add -
echo "deb https://aquasecurity.github.io/trivy-repo/deb $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/trivy.list

# Update again and install Trivy
sudo apt update
sudo apt install trivy -y

Verify -
trivy --version

****Verify Jenkins can use everything****

sudo -u jenkins git --version
sudo -u jenkins docker version
sudo -u jenkins aws --version
sudo -u jenkins conftest --version
sudo -u jenkins trivy --version
sudo -u jenkins python3 --version


****One-time AWS setup****

****Set your values:****

export AWS_REGION="ap-south-1"
export AWS_ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
export ECR_REPOSITORY="hello-policy-app"
export ECS_CLUSTER="hello-policy-cluster"
export ECS_SERVICE="hello-policy-service"
export TASK_FAMILY="hello-policy-app"

****Create ECR repository****

aws ecr create-repository \
--repository-name "${ECR_REPOSITORY}" \
--image-scanning-configuration scanOnPush=true \
--image-tag-mutability IMMUTABLE \
--region "${AWS_REGION}"


The ECR repository must exist before a normal image push unless an applicable repository creation template is configured.

****Create CloudWatch log group****

aws logs create-log-group \
--log-group-name "/ecs/hello-policy-app" \
--region "${AWS_REGION}"


If the log group already exists, AWS will return an ResourceAlreadyExistsException; no recreation is needed.

****Create ECS cluster****

aws ecs create-cluster \
--cluster-name "${ECS_CLUSTER}" \
--region "${AWS_REGION}"

Create the ECS task execution role

****Create ecs-task-trust-policy.json:****

{
"Version": "2012-10-17",
"Statement": [
{
"Effect": "Allow",
"Principal": {
"Service": "ecs-tasks.amazonaws.com"
},
"Action": "sts:AssumeRole"
}
]
}

****Create the role:****

aws iam create-role \
--role-name ecsTaskExecutionRole \
--assume-role-policy-document file://ecs-task-trust-policy.json


****Attach the AWS-managed execution policy:****

aws iam attach-role-policy \
--role-name ecsTaskExecutionRole \
--policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy


****Capture the ARN:****

export ECS_EXECUTION_ROLE_ARN="$(
aws iam get-role \
--role-name ecsTaskExecutionRole \
--query 'Role.Arn' \
--output text
)"

