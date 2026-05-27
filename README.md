# IBM Bob Secure Coding with AI and Secret Governance Lab

## Overview

This repository contains a comprehensive hands-on lab demonstrating how to enforce enterprise-grade secure coding practices using IBM Bob AI-assisted development combined with HashiCorp Vault for secret management. Learn how to eliminate hardcoded secrets, implement governance guardrails, and achieve secure-by-design AI-assisted development.

## What You'll Learn

This lab showcases the powerful combination of:
- **IBM Bob**: AI-powered development assistant with custom modes for security enforcement
- **HashiCorp Vault**: Industry-leading secret management platform for secure credential storage
- **Vault MCP Server**: Integration layer connecting Bob to Vault through the Model Context Protocol

## Lab Highlights

- Create custom secure coding modes in IBM Bob with enterprise guardrails
- Install and configure Vault MCP Server from Bob Marketplace
- Automatically detect and remediate hardcoded secrets in codebases
- Store secrets securely in HashiCorp Vault with full auditability
- Implement human-in-the-loop approval workflows for secret remediation
- Export and share custom modes across development teams

## Getting Started

📖 **[Access the Complete Lab Guide](secure-coding-labguide.md)**

The lab guide provides step-by-step instructions for:
1. Deploying and configuring HashiCorp Vault
2. Installing Vault MCP Server from Bob Marketplace
3. Creating a secure custom mode in IBM Bob
4. Scanning and remediating hardcoded secrets in applications
5. Validating secret storage and code modifications

## Demo Application

📦 **[Download Demo App](downloads/demo-app.zip)** - Sample application with hardcoded secrets for testing

## Strategic Value

### Competitive Positioning

This lab asset demonstrates IBM's differentiated approach to **AI-assisted secure development** and should be leveraged to showcase:

- **Secure-by-Design AI Development**: Embed enterprise security guardrails directly into AI coding workflows, preventing security issues before they occur
- **Zero Hardcoded Secrets**: Automated detection and remediation of hardcoded credentials with centralized secret management
- **Full Auditability**: Complete audit trail of all secret access and modifications through Vault integration
- **Extensible Governance**: Custom modes enable organization-specific security policies and compliance requirements
- **Simplified Enterprise Adoption**: Direct MCP marketplace integration reduces setup complexity while maintaining security standards

Use this demonstration to showcase how IBM Bob enables secure AI-assisted development at enterprise scale, addressing the critical security challenges introduced by AI coding assistants.

## Prerequisites

- IBM Bob IDE installed and configured
- HashiCorp Vault (free open source version)
- Basic understanding of secret management and JSON configuration
- Basic Vault CLI usage knowledge
- (Optional) Kubernetes v1.26+ for demo app deployment

## Key Achievements

✅ **Zero Hardcoded Secrets** - All secrets moved to Vault with dynamic retrieval  
✅ **Direct Vault Integration** - Bob connects to Vault through MCP Server from marketplace  
✅ **Full Auditability** - All secret access logged in Vault  
✅ **Human-in-the-Loop** - Developer approval required for remediation actions  
✅ **Reusable Custom Mode** - Secure Coding mode can be shared across teams  
✅ **Simplified Setup** - No additional governance layer required for local development

## Architecture

The solution enforces enterprise secure coding through three primary components:

- **IBM Bob**: AI coding partner operating in a secure custom mode
- **HashiCorp Vault**: Secret management system for storing and retrieving secrets
- **Vault MCP Server**: Integration layer connecting Bob to Vault

This architecture ensures no hardcoded secrets, centralized secret management, full auditability, and secure secret retrieval.

## Next Steps

After completing this lab, consider:

- Explore advanced Vault policy design for different environments
- Extend Bob modes for additional compliance use cases (PII detection, license scanning)
- Implement CI/CD pipeline integration with secret scanning
- Create organization-specific custom modes for different teams
- Set up centralized mode distribution via internal repositories
- For enterprise deployments, integrate IBM MCP Gateway for additional governance layers

## Contributors

- **Sahith R Shetty** (sahith.r.shetty@ibm.com)

## Support

For questions or issues with this lab, please refer to the [lab guide](secure-coding-labguide.md) or contact the WW Service Engineering Lab team.

---

**Version**: 1.0  
**Last Updated**: May 27, 2026  
**Maintained by**: WW Service Engineering Lab