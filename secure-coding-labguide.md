# IBM Bob: Secure Coding with AI and Secret Governance Lab Guide

## Contents
1. [About this Lab](#1-about-this-lab)
2. [Pre-requisites](#2-pre-requisites)
3. [Overview](#3-overview)
4. [Lab Steps](#4-lab-steps)
    - 4.1 [Deploy and Configure HashiCorp Vault](#41-deploy-and-configure-hashicorp-vault)
    - 4.2 [Install Vault MCP Server from Bob Marketplace](#42-install-vault-mcp-server-from-bob-marketplace)
    - 4.3 [Create a Secure Custom Mode in IBM Bob](#43-create-a-secure-custom-mode-in-ibm-bob)
    - 4.4 [Scan and Remediate Hardcoded Secrets](#44-scan-and-remediate-hardcoded-secrets)
5. [Key Achievements](#5-key-achievements)
6. [Troubleshooting](#6-troubleshooting)

---

## 1. About this Lab
### Objective of this lab:
* Experience IBM Bob features and capabilities for secure coding enforcement.
* Understand Bob custom modes and MCP extensibility for enterprise governance.
* Explore Bob's secure-by-design workflow with AI-assisted secret management.

Modern enterprises are adopting AI coding assistants to accelerate development. However, this shift introduces new risks, such as hardcoded secrets, inconsistent security enforcement, and uncontrolled AI access to backend systems.

In this lab, we will demonstrate how to enforce secure coding at scale by combining:
* **IBM Bob custom modes** to embed enterprise security guardrails
* **HashiCorp Vault** for just-in-time secret management
* **Hashicorp Vault MCP Server** for published tool access

You will implement a secure-by-design workflow where AI agents follow enterprise guardrails, secrets are never hardcoded, and all access is governed and auditable.

> **Note:** This tutorial demonstrates enterprise-grade secure coding practices that can be extended to various compliance use cases and integrated into CI/CD pipelines.

---

## 2. Pre-requisites
### 2.1 IBM Bob IDE
Install and configure IBM Bob. Follow instructions from [https://bob.ibm.com/docs/ide/getting-started/install](https://bob.ibm.com/docs/ide/getting-started/install).

### 2.2 HashiCorp Vault
Install [HashiCorp Vault, free open source version](https://developer.hashicorp.com/vault/downloads).

### 2.3 Demo Application (Optional)
For testing purposes, you can use the provided [demo-app](./downloads/demo-app.zip) which contains hardcoded secrets. Alternatively, use any application with hardcoded secrets.

### 2.4 Secure Coding Mode
This Secure Coding mode is a purpose-built custom mode for identifying hardcoded secrets in application code, guiding their remediation, and integrating with HashiCorp Vault through the Vault MCP Server. It helps developers apply secure coding guardrails, move sensitive values into centralized secret storage, and update application code to use Vault-backed secret references in a controlled, auditable workflow.

We have already created a custom [Secure Coding mode](https://github.com/ibm-self-serve-assets/vault-secure-coding-mode) to complete this tutorial. You can further customize this mode to align with your enterprise best practices and guidelines.

### 2.5 Required Skills
* Basic understanding of secret management
* Familiarity with JSON configuration
* Basic understanding of AI coding workflows
* Basic Vault CLI usage

---

## 3. Overview
This lab showcases the complete journey from insecure hardcoded secrets to enterprise-grade secret management using **IBM Bob + HashiCorp Vault**.

### Architecture
This solution enforces enterprise secure coding through three primary components:

- **IBM Bob**: AI coding partner operating in a secure custom mode
- **HashiCorp Vault**: Secret management system for storing and retrieving secrets
- **Vault MCP Server**: Integration layer connecting Bob to Vault

### Flow
The architecture flow is:

1. Developer interacts with IBM Bob.
2. Bob runs in a secure custom mode enforcing enterprise policies.
3. Bob invokes Vault MCP Server tools to interact with Vault.
4. Vault stores secrets securely and logs all access.

This architecture ensures:

- No hardcoded secrets
- Centralized secret management
- Full auditability
- Secure secret retrieval

> **Note:** For enterprise deployments requiring additional governance layers, you can integrate IBM MCP Gateway between Bob and Vault MCP Server to enforce fine-grained tool access control and authentication policies.

---

## 4. Lab Setup

#### 4.1 Deploy and Configure HashiCorp Vault

1. **Deploy Vault:** Follow the [Vault installation guide](https://developer.hashicorp.com/vault/install) to install Vault locally.

2. **Start Vault in Dev Mode (for testing):**

   ```bash
   vault server -dev
   ```

   > **Note:** Dev mode is for testing only. For production, follow proper [Vault deployment guidelines](https://developer.hashicorp.com/vault/tutorials/getting-started/getting-started-deploy).

3. **Configure Environment Variables:**

   In a new terminal, set the Vault address and token:

   ```bash
   export VAULT_ADDR='http://127.0.0.1:8200'
   export VAULT_TOKEN='<your-root-token>'
   ```

4. **Enable KV Secrets Engine:**

   ```bash
   vault secrets enable -path=secret kv-v2
   ```

5. **Verify Vault is Running:**

   ```bash
   vault status
   ```

#### 4.2 Install Vault MCP Server from Bob Marketplace

1. **Open Bob IDE.**

2. **Open Bob Settings.**

   ![Bob Settings](images/bob-settings.png)

3. **Navigate to MCP Servers.**

4. **Browse MCP Marketplace:** Click on "Browse MCP Marketplace" or search for "Vault".

   ![MCP Marketplace](images/mcp-marketplace.png)

5. **Install Vault MCP Server:** Select the Vault MCP Server and click "Install".

6. **Configure Vault MCP Server:** provide the following configuration for your MCP Server:

   ![MCP Configuration](images/mcp-configuration.png)

   Replace `<your-vault-token>` with your actual Vault token.

7. **Save and Verify:** Save the configuration and verify that Vault MCP Server appears in the MCP Server list with a green status indicator.

Bob can now interact with Vault through the MCP Server.

#### 4.3 Configure Secure Coding Mode:

If you have successfully completed Secure Mode Installation by follwing the [Pre-requisite](#24-secure-coding-mode), it should be visible under the Modes section in Bob settings.

   ![Secure Mode](images/secure-coding-mode.png)


## 5. Lab Exercise: Secure Coding with IBM Bob

1. **Prepare Demo Application:**
   
   Use a demo application with hardcoded secrets. If you already have an application with hardcoded secrets, you can use it for this exercise. Otherwise, download the provided [demo-app](./downloads/demo-app.zip) to follow along.

   ![Example of Hardcoded Secret](images/example-code.png)

2. **Switch to Secure Coding Mode:** In Bob, switch to your Secure Coding mode.

   ![Secure Mode](images/secure-mode.png)

3. **Scan Repository:** Ask Bob to scan the repository:

   ```
   Scan the existing repo for secrets and replace them with vault secrets.
   ```

   ![Example Prompt](images/scan-prompt.png)

   Bob will:

   - **Detect secret patterns**

   ![Bob Code Scan](images/bob-code-scan.png)
  
   - **Identify overlooked secrets** (e.g., in `start-local.sh`, `application.properties`)

   ![Bob Code Scan Findings](images/scan-report.png)
  
   - **Suggest a Vault structure**

   ![Recommends Vault Secret Path](images/vault-secret-path.png)
  
   - **Prompt for remediation approval**

   ![Approval Request](images/approval-request.png)

4. **Review Remediation:** Upon approval:

   - **Mounts are created**

   ![Mount Creation](images/mount-created.png)  
  
   - **Secrets are stored in Vault**

   ![Secrets Stored in Vault](images/Secrets-stored-in-Vault.png)
  
   - **Hardcoded secrets are replaced** in code and the code modified appropriately

   ![Modified Code](images/example-code-updated.png)
  
   - **Validation confirms** successful creation

   ![Bob Validates](images/bob-validates.png)

This process keeps a **human-in-the-loop** while automating enforcement.

<url here>

---

## 6. Key Achievements
* **Zero Hardcoded Secrets:** All secrets moved to Vault with dynamic retrieval.
* **Direct Vault Integration:** Bob connects to Vault through MCP Server from marketplace.
* **Full Auditability:** All secret access logged in Vault.
* **Simplified Setup:** No additional governance layer required for local development.
* **Human-in-the-Loop:** Developer approval required for remediation actions.
* **Reusable Custom Mode:** Secure Coding mode can be shared across teams.

---

## 7. Troubleshooting

#### 7.1 Vault Not Running
If Vault connection fails:
- Verify Vault is running: `vault status`
- Check VAULT_ADDR is set correctly: `echo $VAULT_ADDR`
- Ensure VAULT_TOKEN is valid and has appropriate permissions
- For dev mode, make sure you're using the root token displayed at startup

#### 7.2 Vault MCP Server Not Connecting
Verify that:
- Vault MCP Server is installed from Bob marketplace
- Environment variables (VAULT_ADDR, VAULT_TOKEN) are correctly set in MCP Server configuration
- Vault is accessible at the configured address
- The MCP Server shows a green status indicator in Bob settings
- You have podman/docker installed locally and used the same in config file.

#### 7.3 Mode Writer Not Available
If Mode Writer is not visible:
- Restart Bob IDE
- Check that you have the latest version of Bob
- Verify Mode Writer is enabled in Settings > Modes

#### 7.4 KV Secrets Engine Not Enabled
If secret creation fails with "no handler for route":
```bash
vault secrets enable -path=secret kv-v2
```

#### 7.5 Secret Detection Not Working
If Bob doesn't detect secrets:
- Verify the custom mode rules are properly configured
- Check that secret detection patterns are defined in `.bob/rules-*` files
- Ensure the Secure Coding mode is active

#### 7.6 Vault Secret Creation Fails
If secrets cannot be created in Vault:
- Verify Vault token has write permissions
- Check that the KV secrets engine is enabled at the correct path
- Ensure the mount path exists: `vault secrets list`
- Verify Vault MCP Server has the correct VAULT_TOKEN configured

---

## Next Steps

After completing this lab, consider:

- Explore advanced Vault policy design for different environments
- Extend Bob modes for additional compliance use cases (PII detection, license scanning)
- Implement CI/CD pipeline integration with secret scanning
- Create organization-specific custom modes for different teams
- Set up centralized mode distribution via internal repositories
- For enterprise deployments, integrate IBM MCP Gateway for additional governance layers

---

## Summary

This lab demonstrated how to enforce enterprise secure coding using AI custom modes and Vault-based secret management with a simplified local setup. The approach enables:

- Faster development with embedded security
- Reduced secret sprawl across codebases
- Direct Vault integration through MCP marketplace
- Full auditability of all secret operations
- Easy local development setup

By combining IBM Bob and HashiCorp Vault through the Vault MCP Server, developers can achieve secure-by-design AI-assisted development with minimal setup complexity while maintaining enterprise security standards.

> **Enterprise Note:** For production deployments requiring additional governance, authentication, and fine-grained access control, consider integrating IBM MCP Gateway between Bob and Vault MCP Server to create a governed Virtual MCP Server layer.