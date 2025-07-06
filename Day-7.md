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
 smaller images by separating build and runtime environments. Great for optimizing imag