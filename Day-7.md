#Day 07

CI (Continuous Integration)
 A development practice where developers frequently merge code changes into a shared
 repository. Each merge triggers automated builds and tests to detect issues early.
 🚀
 CD (Continuous Deployment / Continuous Delivery)
 Continuous Delivery Automatically prepares code for release to production but
 requires manual approval.
 Continuous Deployment Automatically releases every successful change to
 production without human intervention.
 🔄
 Pipeline
 A set of automated steps to build, test, and deploy code. It defines the flow from code
 commit to production deployment, often consisting of multiple stages (build → test →
 deploy).
 🐳
 Docker Hub
 A cloud-based registry service by Docker where users can find, share, store, and manage
 Docker container images.
 🔒
 Private Registries
 Docker image repositories that are not public. Organizations use them to securely store
 and distribute proprietary images (e.g., Amazon ECR, GitHub Container Registry, Harbor).
�
�📥
 Pushing and Pulling Images
 Push Upload a local Docker image to a remote registry.
 Pull Download a Docker image from a registry to your local machine.
 🏗
 Multi-Stage Builds
 A Dockerfile technique where multiple 
FROM instructions are used to create cleaner,
 smaller images by separating build and runtime environments. Great for optimizing image size and security.
 GitHub Actions Basics
 Workflows YAML files that define automated processes CI/CD.
 Jobs A group of steps that run in the same environment.
 Steps Individual tasks like checking out code, installing dependencies, or running
 tests.
 Triggers Events that initiate workflows, like 
Docker Deployment Methods
 push , 
pull_request , or 
schedule .
 Local Deployment Running Docker containers on your development machine or on
prem servers.
 Cloud Deployment Deploying containers on cloud platforms AWS, Azure, GCP
 using services like ECS, AKS, GKE, or AppRunner.
 🟢🔵
 Blue-Green Deployment
 Maintains two environments Blue and Green). One is live while the other is idle. You
 deploy to the idle one and switch traffic to it once verified, ensuring zero downtime.
 🐤
 Canary Deployment
Releases new updates to a small subset of users before rolling it out to everyone. It’s a
 way to test in production without impacting all users.
 🔁
 Rolling Deployment
 Updates instances in batches without downtime. Gradually replaces old versions with
 new ones, reducing risk while keeping the system available.
 ☁
 Cloud Provisioning Basics
 EC2 Elastic Compute Cloud) A virtual server in AWS used to run applications.
 Firewall Rules Security rules that control inbound/outbound traffic to instances.
 Ports Communication endpoints (e.g., port 80 for HTTP, 443 for HTTPS, 22 for SSH
 that must be open for specific services to work
