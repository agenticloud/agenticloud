<p align="center">
  <img src="assets/terminal.svg" width="100%" alt="Duy Quang — backend engineer building with Claude" />
</p>

<p align="center">
  <a href="https://www.credly.com/badges/c0c112ec-c647-42c9-8c9a-d9ddfff4c3b7" title="Verify on Credly"><img src="https://img.shields.io/badge/Claude_Certified_Architect-Foundations-D97757?style=for-the-badge&logo=claude&logoColor=white" /></a>
  <a href="https://www.credly.com/badges/63885383-2b81-4202-8d68-08cefe5e9727" title="Verify on Credly"><img src="https://img.shields.io/badge/AWS_Certified-Cloud_Practitioner-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=FF9900" /></a>
  <img src="https://img.shields.io/badge/Serverless-Terraform_on_AWS-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" />
</p>

<p align="center"><sub>🔎 Verify on Credly: <a href="https://www.credly.com/badges/c0c112ec-c647-42c9-8c9a-d9ddfff4c3b7">Claude Certified Architect – Foundations</a> · <a href="https://www.credly.com/badges/63885383-2b81-4202-8d68-08cefe5e9727">AWS Certified Cloud Practitioner</a></sub></p>

---

### `~/.claude/CLAUDE.md`

```markdown
# About Duy Quang

- Role:      Backend Engineer → AI Builder, based in Đà Nẵng, Việt Nam
- Education: Da Nang University of Science and Technology
- Focus:     Making Claude a reliable teammate for real engineering work

## Conventions
- Encode team knowledge as skills, not tribal memory
- Give agents narrow tools, clear briefs and a reviewer
- Infra is code, deploys have a plan, every change has a rollback
```

### ✻ What I build with Claude

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🧩 Claude Code plugins</h4>
      Plugin marketplaces that ship shared conventions, coding standards, skills, agents and hooks, so a whole team uses Claude Code the same way on every project.
    </td>
    <td width="50%" valign="top">
      <h4>📚 Agent skills</h4>
      Reusable skills for real workflows: scaffolding Terraform on AWS, writing deployment &amp; rollback plans, drafting and publishing technical blog posts.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h4>🔌 MCP servers</h4>
      Model Context Protocol servers that connect Claude to internal tools and content, with OAuth sign-in, so agents act on real data instead of copy-paste.
    </td>
    <td valign="top">
      <h4>🤖 Multi-agent orchestration</h4>
      A coordinator agent that splits work into scoped tasks, hands them to worker agents in isolated worktrees, and gates every result behind an independent review.
    </td>
  </tr>
</table>

### ☁️ Cloud Architecture: serverless on AWS, 100% Terraform

<p align="center">
  <img src="assets/architecture.svg" width="100%" alt="Serverless AWS architecture built with Terraform" />
</p>

I designed and built this stack end to end, from the first `terraform init` to production:

- **Serverless, pay-per-use**: CloudFront in front of S3 for the site and media, `/api/*` routed to Lambda through Origin Access Control. No servers to patch, near-zero cost when idle.
- **Secure by default**: WAF at the edge, Auth0 sign-in with JWT verified in Lambda, least-privilege IAM per function, and secrets kept in SSM SecureString.
- **Event-driven rebuilds**: content changes go to DynamoDB, an SQS event wakes a dispatcher Lambda, and a CodeBuild CI runner rebuilds and redeploys the frontend.
- **Infrastructure as code**: `bootstrap` + `env/{dev,prod}` + reusable modules, per-environment S3 state with native locking, tfvars synced through SSM, and `tflint` + `checkov` gates before every plan.

### 🏗️ Stack

```text
ai        ▸ Claude API · Claude Code · Agent SDK · MCP · Skills · Hooks
backend   ▸ TypeScript · Node.js · NestJS · Express · Prisma · Java · PHP
data      ▸ MongoDB · Redis · MySQL · PostgreSQL
cloud     ▸ AWS (Lambda · S3 · CloudFront · WAF · DynamoDB · SQS · CodeBuild · SSM · IAM) · Docker
iac       ▸ Terraform · tflint · checkov · Auth0 provider
```

### 🚀 Projects

| Project | What it is | Built with |
|---|---|---|
| [ticket-booking](https://github.com/duyquang2301/ticket-booking) | Microservices concert ticket booking system | NestJS · MongoDB · Redis |
| [Hospital-Management-System](https://github.com/duyquang2301/Hospital-Management-System_Backend-API) | Backend API for hospital management | Node.js · TypeScript |
| [E_Commerce_Backend](https://github.com/duyquang2301/E_Commerce_Backend) | E-commerce backend service | Node.js |
| [Nestjs](https://github.com/duyquang2301/Nestjs) | REST API with JWT auth and e2e tests | NestJS · Prisma · Pactum |

### 📊 Activity

<p align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=duyquang2301&show_icons=true&hide_border=true&bg_color=1f1e1d&title_color=d97757&icon_color=d97757&text_color=e8e4dc" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=duyquang2301&layout=compact&hide_border=true&bg_color=1f1e1d&title_color=d97757&text_color=e8e4dc" />
</p>

<p align="center"><sub>✻ <i>Thinking… then shipping.</i></sub></p>
