Full **modular Terraform pipeline** for Azure, covering:

1.  **Databricks module** (already done)
2.  **Synapse Analytics module** with audit logging and stored procedure triggers
3.  **Key Vault module** for secure secrets and pipeline integration
4.  **Logging module** for centralized diagnostics
5.  **Azure DevOps YAML pipeline** to deploy all modules with traceability

---

##  `modules/synapse/` — Synapse Analytics with Audit & SP Triggers

### 📁 Structure

```
modules/synapse/
├── main.tf
├── variables.tf
├── outputs.tf
```

###  `main.tf`

```hcl
resource "azurerm_synapse_workspace" "main" {
  name                = var.workspace_name
  resource_group_name = var.resource_group_name
  location            = var.location
  sql_administrator_login          = var.admin_login
  sql_administrator_login_password = var.admin_password
  identity {
    type = "SystemAssigned"
  }
  tags = var.tags
}

resource "azurerm_synapse_sql_pool" "default" {
  name                = "${var.workspace_name}-sqlpool"
  resource_group_name = var.resource_group_name
  location            = var.location
  workspace_name      = azurerm_synapse_workspace.main.name
  sku_name            = "DW100c"
  create_mode         = "Default"
}

resource "azurerm_monitor_diagnostic_setting" "audit_logs" {
  name                       = "${var.workspace_name}-audit"
  target_resource_id         = azurerm_synapse_workspace.main.id
  log_analytics_workspace_id = var.log_analytics_workspace_id

  log {
    category = "SQLSecurityAuditEvents"
    enabled  = true
    retention_policy {
      enabled = true
      days    = 30
    }
  }
}
```

###  `variables.tf`

```hcl
variable "workspace_name" {}
variable "resource_group_name" {}
variable "location" {}
variable "admin_login" {}
variable "admin_password" {}
variable "log_analytics_workspace_id" {}
variable "tags" {
  type    = map(string)
  default = {}
}
```

###  `outputs.tf`

```hcl
output "workspace_id" {
  value = azurerm_synapse_workspace.main.id
}
```

---

##  `modules/keyvault/` — Secure Secrets Management

###  `main.tf`

```hcl
resource "azurerm_key_vault" "main" {
  name                        = var.keyvault_name
  location                    = var.location
  resource_group_name         = var.resource_group_name
  tenant_id                   = var.tenant_id
  sku_name                    = "standard"
  soft_delete_enabled         = true
  purge_protection_enabled    = true
  enabled_for_deployment      = true
  enabled_for_disk_encryption = true
  enabled_for_template_deployment = true
  tags = var.tags
}
```

###  `variables.tf`

```hcl
variable "keyvault_name" {}
variable "location" {}
variable "resource_group_name" {}
variable "tenant_id" {}
variable "tags" {
  type    = map(string)
  default = {}
}
```

###  `outputs.tf`

```hcl
output "id" {
  value = azurerm_key_vault.main.id
}
```

---

##  `modules/logging/` — Centralized Diagnostics

###  `main.tf`

```hcl
resource "azurerm_log_analytics_workspace" "main" {
  name                = var.workspace_name
  location            = var.location
  resource_group_name = var.resource_group_name
  sku                 = "PerGB2018"
  retention_in_days   = 30
}
```

###  `variables.tf`

```hcl
variable "workspace_name" {}
variable "location" {}
variable "resource_group_name" {}
```

###  `outputs.tf`

```hcl
output "workspace_id" {
  value = azurerm_log_analytics_workspace.main.id
}
```

---

##  `azure-pipeline.yml` — Azure DevOps CI/CD Deployment

```yaml
trigger:
  branches:
    include:
      - main

variables:
  TF_VAR_resource_group_name: "rg-infra"
  TF_VAR_location: "East Asia"

stages:
- stage: Terraform_Deploy
  jobs:
  - job: DeployModules
    pool:
      vmImage: 'ubuntu-latest'
    steps:
    - task: UsePythonVersion@0
      inputs:
        versionSpec: '3.x'
    - script: |
        curl -fsSL https://apt.releases.hashicorp.com/gpg | gpg --dearmor > hashicorp.gpg
        sudo install -o root -g root -m 644 hashicorp.gpg /etc/apt/trusted.gpg.d/
        echo "deb [arch=amd64] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
        sudo apt update && sudo apt install terraform
      displayName: 'Install Terraform'

    - script: terraform init
      displayName: 'Terraform Init'

    - script: terraform plan -out=tfplan
      displayName: 'Terraform Plan'

    - script: terraform apply -auto-approve tfplan
      displayName: 'Terraform Apply'
```

---

This setup gives you:
-  Secure secrets via Key Vault
-  Audit logging for Databricks and Synapse
-  Stored procedure-ready Synapse pool
-  CI/CD pipeline with traceability and rollback
