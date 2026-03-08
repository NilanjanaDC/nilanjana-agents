# Nilanjana Agents

A zero-infrastructure, Git-native system for orchestrating specialized AI agents to build enterprise-grade, multi-region cloud infrastructure and applications.

## 🚀 What This Is

Rather than using external servers or MCP, **Nilanjana Agents** uses a hub-and-spoke architecture where:

- **Orchestrator Agent** (.github/agents/mr-agent.md) - Makes strategic architectural decisions
- **Specialized Subagents** (.github/agents/) - Execute infrastructure and code generation tasks
- **Architectural Skills** (.github/skills/) - Reusable blueprints for patterns and standards

Everything lives in your Git repository and can be version-controlled, audited, and extended.

## 📁 Repository Structure

```
nilanjana-agents/
├── .github/
│   ├── agents/                          # Agent personas
│   │   ├── mr-agent.md                  # Multi-Region Orchestrator
│   │   ├── infra-agent.md               # Infrastructure generation
│   │   └── code-agent.md                # Application code generation
│   │
│   ├── skills/                          # Architectural blueprints
│   │   ├── tf-multiregion/SKILL.md     # Terraform multi-region patterns
│   │   ├── eu-compliance/SKILL.md      # GDPR & EU compliance
│   │   └── identity-auth/SKILL.md      # Authentication & authorization
│   │
│   └── ARCHITECTURE.md                  # System overview & documentation
│
├── README.md                            # This file
├── LICENSE                              # MIT License
└── .gitignore                           # Git configuration
```

## 🎯 How It Works

### 1. **Developer Makes Request**
```
"Create a GDPR-compliant multi-region API in EU-West and US-East"
```

### 2. **Orchestrator Analyzes**
Multi-Region Agent determines:
- Required regions and compliance needs
- Which patterns and skills to apply
- Which subagents to spawn

### 3. **Delegation**
```
→ Spawn infra-agent with tf-multiregion + eu-compliance skills
→ Spawn code-agent with identity-auth skill
```

### 4. **Parallel Execution**
Both subagents work independently, generating:
- Infrastructure-as-Code (Terraform)
- Application scaffold (REST API, auth, tests)
- Documentation (setup guides, architecture docs)

### 5. **Consolidation**
Orchestrator reviews and delivers complete, production-ready system.

## 🧠 Agents

### Multi-Region Agent (Orchestrator)
**Location:** `.github/agents/mr-agent.md`

Makes high-level architectural decisions and orchestrates specialized teams.

**Capabilities:**
- Intent analysis from user requirements
- Regional constraint identification (GDPR, HIPAA, compliance)
- Skill selection and subagent spawning
- Output review and consolidation

### Infrastructure Subagent
**Location:** `.github/agents/infra-agent.md`

Generates production-grade Infrastructure-as-Code.

**Generates:**
- Modular Terraform configurations
- Multi-region AWS deployments
- Encryption and security controls
- Monitoring and logging infrastructure

**Skills Used:**
- `tf-multiregion` - Terraform standards
- `eu-compliance` - GDPR/encryption when needed

### Code Boilerplate Subagent
**Location:** `.github/agents/code-agent.md`

Generates application scaffolding and business logic.

**Generates:**
- REST API controllers and services
- Authentication middleware
- Data models and database schemas
- Test suites (unit & integration)
- Configuration management

**Skills Used:**
- `identity-auth` - Auth patterns and RBAC
- `code-standards` - Code quality guidelines

## 🛠️ Skills

### Terraform Multi-Region Skill
**Location:** `.github/skills/tf-multiregion/SKILL.md`

Provides standards for AWS infrastructure deployment:
- Project structure conventions
- Naming and tagging standards (mandatory tags on all resources)
- Module patterns (VPC, RDS, networking, compute)
- Multi-region provider configuration
- Remote state management with S3 + DynamoDB locking
- Encryption and security best practices

### EU Compliance Skill
**Location:** `.github/skills/eu-compliance/SKILL.md`

Ensures GDPR, ePrivacy Directive, and EU data protection compliance:
- Data residency enforcement (EU regions only)
- Encryption requirements (at rest with KMS, in transit with TLS 1.2+)
- Data subject rights implementation (access, deletion, portability)
- Audit logging for all data operations
- Consent management patterns
- Breach notification procedures (72-hour requirement)
- Backup and recovery policies

### Identity & Auth Skill
**Location:** `.github/skills/identity-auth/SKILL.md`

Standardizes secure authentication and authorization:
- JWT token generation and validation
- Secure cookie configuration (httpOnly, SameSite)
- OAuth2 flows (authorization code, implicit, etc.)
- Role-Based Access Control (RBAC)
- Password hashing with bcrypt (cost factor 12+)
- Multi-Factor Authentication (MFA/TOTP)
- Session management and hijacking prevention
- Security headers (HSTS, CSP, X-Frame-Options)

## 📚 Architecture Documentation

**Full system documentation:** `.github/ARCHITECTURE.md`

Includes:
- Complete system overview
- Workflow examples
- When to use each agent
- How to extend with new skills
- Security and compliance notes
- Quick reference guide

## 🚀 Getting Started

### 1. Clone This Repository
```bash
git clone https://github.com/yourusername/nilanjana-agents.git
cd nilanjana-agents
```

### 2. Review the Architecture
```bash
cat .github/ARCHITECTURE.md
```

### 3. Understand Each Agent
```bash
cat .github/agents/mr-agent.md        # Orchestrator
cat .github/agents/infra-agent.md     # Infrastructure
cat .github/agents/code-agent.md      # Code generation
```

### 4. Review Available Skills
```bash
cat .github/skills/tf-multiregion/SKILL.md      # Terraform patterns
cat .github/skills/eu-compliance/SKILL.md       # GDPR compliance
cat .github/skills/identity-auth/SKILL.md       # Authentication
```

## 💡 Example Usage

### Scenario: Multi-Region API with GDPR Compliance

**Request to Orchestrator:**
```
"Create a multi-region REST API in EU-West and US-East with GDPR compliance, 
user authentication, and database replication."
```

**Orchestrator Decision:**
1. EU-West requires GDPR → Load eu-compliance skill
2. Need infrastructure → Spawn infra-agent
3. Need API with auth → Spawn code-agent with identity-auth skill
4. Need Terraform → Load tf-multiregion skill

**Infrastructure Agent Generates:**
- `terraform/` directory with multi-region AWS configuration
- S3 backend with DynamoDB locking
- VPCs and networking for both regions
- RDS with encryption and automated backups
- KMS keys for encryption
- CloudWatch for audit logging

**Code Agent Generates:**
- `application/` directory with Express.js REST API
- User management endpoints
- JWT authentication with refresh tokens
- RBAC middleware
- Password hashing (bcrypt)
- Unit and integration tests
- Complete API documentation

**Developer Receives:**
- ✅ Production-ready Terraform (deploy with `terraform apply`)
- ✅ GDPR-compliant infrastructure with encryption
- ✅ REST API with secure authentication
- ✅ Complete documentation and setup guides
- ✅ Test suite for validation

## 🔒 Security Features

- **No External Servers**: Everything in Git, no MCP required
- **GDPR Compliance**: Built-in data protection patterns
- **Encryption**: KMS for customer-managed keys, TLS 1.2+ for transit
- **Authentication**: JWT, OAuth2, MFA support
- **Authorization**: Role-Based Access Control (RBAC)
- **Audit Logging**: Comprehensive tracking of all operations
- **Secure Patterns**: Bcrypt password hashing, secure cookies, HSTS

## 🧩 Extending Nilanjana Agents

### Add a New Skill

1. Create folder: `.github/skills/{skill-name}/`
2. Create `SKILL.md` with detailed patterns

Example structure:
```markdown
---
name: api-design
description: REST API design standards and patterns
category: architecture
---

# API Design Patterns Skill

## Standards
- RESTful conventions
- API versioning
- Rate limiting
- ...
```

3. Reference in agent personas
4. Commit and push to repository

### Add a New Subagent

1. Create `.github/agents/{agent-name}.md`
2. Define role, capabilities, and skill dependencies
3. Reference in orchestrator's routing logic
4. Document usage in ARCHITECTURE.md

## 📖 Documentation

- **[System Architecture](.github/ARCHITECTURE.md)** - Complete system overview
- **[Orchestrator Agent](.github/agents/mr-agent.md)** - Decision-making logic
- **[Infrastructure Agent](.github/agents/infra-agent.md)** - Infrastructure generation
- **[Code Agent](.github/agents/code-agent.md)** - Application generation
- **[Terraform Skill](.github/skills/tf-multiregion/SKILL.md)** - Infrastructure standards
- **[Compliance Skill](.github/skills/eu-compliance/SKILL.md)** - GDPR compliance
- **[Auth Skill](.github/skills/identity-auth/SKILL.md)** - Authentication patterns

## 📋 Key Features

| Feature | Benefit |
|---------|---------|
| **Git-Native** | Everything version-controlled, no external servers |
| **Modular Skills** | Reusable blueprints for consistent patterns |
| **Parallel Execution** | Multiple subagents work independently |
| **Auditability** | Every file traced to generating agent and skill |
| **Compliance-Ready** | GDPR, encryption, and security built-in |
| **Production-Grade** | Enterprise standards throughout |
| **Extensible** | Add skills and subagents easily |

## 🤝 Contributing

Contributions are welcome! Areas for enhancement:

1. **New Skills**: Create patterns for your domain expertise
2. **Better Examples**: Improve documentation with use cases
3. **Extended Compliance**: Add support for HIPAA, SOC2, etc.
4. **Additional Patterns**: Serverless, Kubernetes, microservices
5. **Language Support**: Go, Python, Java, Rust code generation

Please submit pull requests with improvements.

## 📄 License

MIT License - See [LICENSE](LICENSE) file for details

## 🎯 Vision

Nilanjana Agents demonstrates that powerful AI-driven system generation doesn't require complex infrastructure. By combining Git version control with well-structured agent personas and reusable skill libraries, teams can efficiently generate enterprise-grade systems with consistency, security, and full auditability.

---

**Start building with Nilanjana Agents**: Review the [architecture documentation](.github/ARCHITECTURE.md) and give the orchestrator your first request!
