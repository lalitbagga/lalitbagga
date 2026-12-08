<!-- PROFILE:START -->
### Software Engineer · Cloud & Full Stack

I am a software engineer who works across the whole stack, from the interface a user sees to the cloud infrastructure it runs on. I have spent 8+ years building production applications with **React, TypeScript and Node.js**, and the last few years going deep on **AWS, Kubernetes and Terraform**.

I like both sides of the work. Knowing how an application is built makes me better at designing the platform under it, and running things in production makes me a better developer. That mix is what I write about here: practical notes on cloud, DevOps and software engineering, shared as I learn.

**What I work with**

- **Software Engineering:** TypeScript, React, Next.js, React Native, Node.js, GraphQL
- **Cloud & Infrastructure:** AWS, Terraform, Kubernetes, EKS, Docker, Helm, CloudFront, WAF, IAM / OIDC
- **CI/CD & Observability:** GitHub Actions, ECR, GitOps, Prometheus, Grafana, Tailscale

**Certifications**

- ✅ Solutions Architect Associate (Amazon Web Services · SAA-C03)
- ✅ Cloud Practitioner (Amazon Web Services · CLF-C02)
- ⏳ Terraform Associate (HashiCorp)

**Currently**

- Building and running cloud platforms on **AWS and Kubernetes**
- Deepening Kubernetes operations, networking, and Python skills
- Studying for the **HashiCorp Terraform Associate** certification
- Writing about cloud and DevOps here on [the blog](https://blog.lalitbagga.com/)

[Blog](https://blog.lalitbagga.com) · [LinkedIn](https://www.linkedin.com/in/lbagga/) · [dev.to](https://dev.to/lbagga)
<!-- PROFILE:END -->

## 🚀 Featured projects

### [blog-events](https://github.com/lalitbagga/blog-events) · Event-driven serverless pipeline on AWS
Running in production behind [my blog](https://blog.lalitbagga.com). Publishing a post sends one signed event that fans out to separate consumers: a push notification to my phone and a double opt-in email subscription flow.

- **API Gateway → Lambda → SNS → SQS** with dead-letter queues, CloudWatch alarms and DynamoDB idempotency
- **No stored AWS keys:** Vercel OIDC trades a short-lived token for temporary credentials
- **Terraform** for everything, 69 unit tests, CI on every push
- README covers the trade-offs, failure tests (with the ones not done yet) and postmortems

`AWS` `Terraform` `Lambda` `SNS` `SQS` `API Gateway` `DynamoDB` `SES` `Python`

### [Three-Tier-Infra](https://github.com/lalitbagga/Three-Tier-Infra) · Three-tier architecture on AWS with Terraform
VPC, ECS Fargate, ALB, RDS, bastion host and Prometheus/Grafana monitoring.

### [terraform-drift-aws](https://github.com/lalitbagga/terraform-drift-aws) · Terraform drift detection
CodeBuild, SNS, SQS and Lambda to detect infrastructure drift and classify it by severity.
