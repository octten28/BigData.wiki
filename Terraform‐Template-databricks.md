**modular Terraform module scaffold** for deploying **Azure Databricks with Key Vault integration and audit logging**, tailored for  enterprise-grade pipeline architecture:

---

###  Folder: `modules/databricks/`

```
modules/databricks/
├── main.tf
├── variables.tf
├── outputs.tf
```

---

###  `main.tf`

```hcl
resource "azurerm_databricks_workspace" "main" {
  name                = var.workspace_name
  resource_group_name = var.resource_group_name
  location            = var.location
  sku                 = var.sku
  managed_resource_group_name = "${var.resource_group_name}-databricks-managed"
  tags                = var.tags
}

resource "azurerm_key_vault_access_policy" "databricks" {
  key_vault_id = var.key_vault_id
  tenant_id    = var.tenant_id
  object_id    = var.databricks_object_id

  secret_permissions = ["get", "list"]
}

resource "azurerm_monitor_diagnostic_setting" "audit_logs" {
  name                       = "${var.workspace_name}-audit"
  target_resource_id         = azurerm_databricks_workspace.main.id
  log_analytics_workspace_id = var.log_analytics_workspace_id

  log {
    category = "AuditLogs"
    enabled  = true

    retention_policy {
      enabled = true
      days    = 30
    }
  }
}
```

---

###  `variables.tf`

```hcl
variable "workspace_name" {
  type        = string
  description = "Name of the Databricks workspace"
}

variable "resource_group_name" {
  type        = string
  description = "Azure resource group name"
}

variable "location" {
  type        = string
  description = "Azure region"
}

variable "sku" {
  type        = string
  default     = "premium"
  description = "Databricks SKU tier"
}

variable "tags" {
  type        = map(string)
  default     = {}
}

variable "key_vault_id" {
  type        = string
  description = "ID of the Azure Key Vault"
}

variable "tenant_id" {
  type        = string
  description = "Azure AD tenant ID"
}

variable "databricks_object_id" {
  type        = string
  description = "Object ID of the Databricks workspace identity"
}

variable "log_analytics_workspace_id" {
  type        = string
  description = "ID of the Log Analytics workspace for audit logs"
}
```

---

###  `outputs.tf`

```hcl
output "workspace_id" {
  value = azurerm_databricks_workspace.main.id
}

output "workspace_url" {
  value = azurerm_databricks_workspace.main.workspace_url
}
```

---

This module supports:
- **Key Vault integration** for secure secrets access
- **Audit logging** via Log Analytics
- **Modular reuse** across environments
