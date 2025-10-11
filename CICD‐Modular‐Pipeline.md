Modular Azure CI/CD pipeline scaffold tailored for your enterprise-grade workflows, with audit logging, stored procedure integration, and Key Vault secrets—all optimized for traceability, reuse, and global deployment:

---

##  Modular Azure CI/CD Pipeline (YAML Scaffold)

```yaml
trigger:
  branches:
    include:
      - main

variables:
  - group: 'KeyVault-Secrets'  # Linked variable group from Azure Key Vault
  - name: environment
    value: 'Production'

stages:
  - stage: Build
    jobs:
      - job: BuildJob
        pool:
          vmImage: 'ubuntu-latest'
        steps:
          - task: UseDotNet@2
            inputs:
              packageType: 'sdk'
              version: '6.x'
          - script: dotnet build --configuration Release
            displayName: 'Build Solution'

  - stage: Test
    jobs:
      - job: TestJob
        pool:
          vmImage: 'ubuntu-latest'
        steps:
          - script: dotnet test --no-build --verbosity normal
            displayName: 'Run Unit Tests'

  - stage: Deploy
    jobs:
      - job: DeployJob
        pool:
          vmImage: 'ubuntu-latest'
        steps:
          - task: AzureKeyVault@2
            inputs:
              azureSubscription: 'Your-Service-Connection'
              KeyVaultName: 'YourKeyVaultName'
              SecretsFilter: '*'
              RunAsPreJob: true

          - task: SqlAzureDacpacDeployment@1
            inputs:
              azureSubscription: 'Your-Service-Connection'
              ServerName: 'your-sql-server.database.windows.net'
              DatabaseName: 'your-database'
              SqlUsername: '$(sqlUser)'
              SqlPassword: '$(sqlPassword)'
              DacpacFile: '$(System.DefaultWorkingDirectory)/your.dacpac'
              AdditionalArguments: '/p:BlockOnPossibleDataLoss=false'

          - script: |
              sqlcmd -S your-sql-server.database.windows.net -d your-database -U $(sqlUser) -P $(sqlPassword) -Q "EXEC usp_LogDeploymentAudit @BuildId='$(Build.BuildId)', @DeployedBy='$(Build.RequestedFor)'"
            displayName: 'Log Deployment Audit'

          - task: AzureWebApp@1
            inputs:
              azureSubscription: 'Your-Service-Connection'
              appType: 'webApp'
              appName: 'your-app-name'
              package: '$(System.DefaultWorkingDirectory)/drop/your-app.zip'
```

---

##  Highlights & Strategic Notes

- **Audit Logging**: Stored procedure `usp_LogDeploymentAudit` captures build ID and user for traceability.
- **Key Vault Integration**: Secrets are pulled securely before deployment, supporting RBAC and rotation.
- **Modular Stages**: Build, Test, and Deploy stages are cleanly separated for reuse and environment control.
- **Cross-Platform Ready**: Uses `ubuntu-latest` for flexibility; easily switch to Windows or macOS agents.
- **Global Mobility**: Ideal for hybrid teams and cloud-native deployments across APAC, US, EU, and Canada.

