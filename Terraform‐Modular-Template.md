**modular Terraform starter template** tailored for Azure environments, especially useful for goals around audit logging, stored procedures, and scalable cloud-native infrastructure:

---

###  Folder Structure

```
azure-terraform-template/
├── main.tf
├── variables.tf
├── outputs.tf
├── backend.tf
├── modules/
│   ├── databricks/
│   ├── synapse/
│   ├── keyvault/
│   └── logging/
```

---

###  `main.tf` (Core Resources)

```hcl
provider "azurerm" {
  features {}
}

module "keyvault" {
  source              = "./modules/keyvault"
  resource_group_name = var.resource_group_name
  location            = var.location
}

module "databricks" {
  source              = "./modules/databricks"
  resource_group_name = var.resource_group_name
  location            = var.location
  key_vault_id        = module.keyvault.id
}

module "synapse" {
  source              = "./modules/synapse"
  resource_group_name = var.resource_group_name
  location            = var.location
  databricks_id       = module.databricks.id
}

module "logging" {
  source              = "./modules/logging"
  resource_group_name = var.resource_group_name
  location            = var.location
}
```

---

###  `backend.tf` (Remote State)

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "tfstate-rg"
    storage_account_name = "tfstateaccount"
    container_name       = "tfstate"
    key                  = "terraform.tfstate"
  }
}
```

---

###  `variables.tf` (Inputs)

```hcl
variable "resource_group_name" {
  type        = string
  description = "Name of the resource group"
}

variable "location" {
  type        = string
  description = "Azure region for deployment"
}
```

---

###  `outputs.tf` (Exposed Values)

```hcl
output "keyvault_id" {
  value = module.keyvault.id
}

output "databricks_workspace_url" {
  value = module.databricks.workspace_url
}
```

---
