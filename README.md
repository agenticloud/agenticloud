<p align="center">
  <img src="assets/terminal.svg" width="100%" alt="Duy Quang — backend engineer building with Claude" />
</p>

<p align="center">
  <a href="https://www.credly.com/badges/c0c112ec-c647-42c9-8c9a-d9ddfff4c3b7" title="Verify on Credly"><img src="https://img.shields.io/badge/Claude_Certified_Architect-Foundations-D97757?style=for-the-badge&logo=claude&logoColor=white" /></a>
  <a href="https://www.credly.com/badges/63885383-2b81-4202-8d68-08cefe5e9727" title="Verify on Credly"><img src="https://img.shields.io/badge/AWS_Certified-Cloud_Practitioner-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=FF9900" /></a>
</p>

### ✻ What I build with Claude

- **Claude Code plugins**: shared skills, agents and hooks so a whole team uses Claude Code the same way
- **Agent skills**: Terraform on AWS, deployment & rollback plans, technical blog publishing
- **MCP servers**: connect Claude to internal tools and content with OAuth
- **Multi-agent orchestration**: a coordinator splits work across worker agents, every result gets reviewed

### ☁️ Serverless on AWS, built with Terraform

<p align="center">
  <img src="assets/architecture.svg" width="100%" alt="Serverless AWS architecture built with Terraform" />
</p>

- CloudFront + WAF in front of S3 and Lambda, Auth0 sign-in, DynamoDB storage
- Event-driven rebuilds: SQS → dispatcher Lambda → CodeBuild
- `bootstrap` + `env/{dev,prod}` + modules, S3 state locking, tflint + checkov gates

### 🛠️ Stack

```text
ai       ▸ Claude API · Claude Code · MCP · Agent SDK
backend  ▸ TypeScript · Node.js · NestJS · MongoDB · Redis
cloud    ▸ AWS Serverless · Terraform · Docker
```
