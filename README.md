# 🏗️ Terraform Advanced Interview Questions & Scenarios

> **Production-Grade | Real-World | Enterprise-Level**
>
> A comprehensive collection of Terraform interview questions, troubleshooting challenges, architecture discussions, incident simulations, and practical hands-on tasks designed for DevOps Engineers, Platform Engineers, SREs, Infrastructure Engineers, Cloud Engineers, and Terraform Administrators.

---

## 📋 Table of Contents

- [Target Audience](#target-audience)
- [Question Categories Overview](#question-categories-overview)
- [Beginner Level Questions](#-beginner-level-questions)
- [Intermediate Level Questions](#-intermediate-level-questions)
- [Advanced Level Questions](#-advanced-level-questions)
- [Expert Level Questions](#-expert-level-questions)
- [Scenario-Based MCQs](#-scenario-based-mcqs)
- [Architecture Whiteboard Discussions](#-architecture-whiteboard-discussions)
- [Hands-On Lab Tasks](#-hands-on-lab-tasks)
- [CI/CD Pipeline Scenarios](#-cicd-pipeline-scenarios)
- [Security & Compliance Scenarios](#-security--compliance-scenarios)
- [Incident Response Simulations](#-incident-response-simulations)
- [Enterprise Governance Scenarios](#-enterprise-governance-scenarios)
- [Multi-Cloud & Hybrid-Cloud Scenarios](#-multi-cloud--hybrid-cloud-scenarios)
- [Terraform Cloud & Enterprise Scenarios](#-terraform-cloud--enterprise-scenarios)
- [Sentinel & Policy-as-Code Scenarios](#-sentinel--policy-as-code-scenarios)
- [Cost Optimization Scenarios](#-cost-optimization-scenarios)
- [Disaster Recovery & Rollback Scenarios](#-disaster-recovery--rollback-scenarios)

---

## 🎯 Target Audience

| Role | Use Case |
|------|----------|
| DevOps Engineers | Interview preparation & hands-on labs |
| Platform Engineers | Enterprise infrastructure workshops |
| SREs | Practice labs & incident simulations |
| Infrastructure Engineers | Technical assessments |
| Cloud Engineers | Certification preparation |
| Terraform Administrators | Governance training |
| Engineering Managers | Team assessment & hiring |
| Bootcamp Instructors | Training curriculum |

---

## 📊 Question Categories Overview

| Level | Count | Focus Areas |
|-------|-------|-------------|
| Beginner | 10+ | Basics, workflow, variables, state fundamentals |
| Intermediate | 20+ | Modules, backends, CI/CD, debugging, dynamic blocks |
| Advanced | 30+ | Enterprise scale, drift, state recovery, multi-region |
| Expert | 20+ | Policy as Code, Sentinel, incident response, migration |

---

## 🟢 Beginner Level Questions

### Terraform Fundamentals

1. You are joining a new team that uses Terraform to manage AWS infrastructure. Your team lead asks you to explain what Terraform is and how it differs from other configuration management tools like Ansible or Chef. How would you explain the core concept of Infrastructure as Code (IaC) and where Terraform fits in the ecosystem?

2. A junior engineer on your team asks why Terraform uses a declarative approach instead of an imperative one. How would you explain the difference between declarative and imperative IaC, and what are the practical advantages of Terraform's declarative model in a production environment?

3. You are setting up Terraform for the first time on a new developer workstation. Walk through the complete installation and initial configuration process, including how you would verify the installation, configure provider credentials, and run your first `terraform init` on a basic AWS project.

4. Your team is onboarding a new cloud engineer who has never used Terraform before. They ask you to explain the standard Terraform workflow. Describe each phase of the `init → plan → apply → destroy` workflow and explain what happens internally during each step.

5. A new team member is confused about the difference between `terraform.tfvars`, `*.auto.tfvars`, and environment variables for passing variable values. How would you explain the variable precedence order in Terraform and when to use each method?

6. You are reviewing a pull request from a junior engineer who has hardcoded all resource configurations directly in `main.tf` without using any variables. What feedback would you give them, and how would you explain the purpose and benefits of using input variables in Terraform configurations?

7. A developer asks you what a Terraform state file is and why it is important. They are concerned about accidentally deleting it. How would you explain the role of the state file, what information it contains, and what would happen if it were lost or corrupted?

8. Your team is provisioning a simple EC2 instance on AWS using Terraform. A junior engineer asks what the difference is between a `resource` block and a `data` block. How would you explain when to use each, and provide a real-world example of using a data source to look up an existing AMI?

9. A new infrastructure engineer asks about the purpose of the `.terraform.lock.hcl` file that appears after running `terraform init`. They want to know if it should be committed to version control and why. How would you explain provider dependency locking and its importance in team environments?

10. You are explaining Terraform outputs to a junior engineer who is building their first module. They want to understand why outputs are needed and how they differ from simply reading values from the state file. How would you explain the purpose of outputs and when to use them?

---

## 🟡 Intermediate Level Questions

### HCL & Configuration

11. Your team is managing multiple environments (dev, staging, production) using Terraform. A colleague suggests using `terraform.workspace` to differentiate environments, while another suggests separate directories with separate state files. What are the trade-offs of each approach, and which would you recommend for an enterprise setup with strict environment isolation requirements?

12. You are reviewing a Terraform configuration that uses a large number of repetitive resource blocks to create multiple similar AWS S3 buckets with slightly different names and tags. How would you refactor this using `count`, `for_each`, or dynamic blocks? What are the trade-offs between `count` and `for_each` in production environments?

13. A team member is struggling to understand when to use `locals` versus `variables` in Terraform. They have a configuration with complex expressions being repeated multiple times. How would you explain the difference, and how would you use `locals` to simplify the configuration?

14. Your infrastructure team needs to conditionally create a NAT Gateway only in production environments. How would you implement conditional resource creation in Terraform, and what are the edge cases you need to be aware of when using conditional expressions with resource counts?

15. You are building a Terraform module that needs to create a variable number of security group rules based on a list of CIDR blocks provided as input. How would you implement this using dynamic blocks, and what are the limitations of dynamic blocks you should be aware of?

### Remote Backends & State Management

16. Your team is currently using local state files for Terraform and is experiencing issues with team members overwriting each other's changes. You have been asked to migrate to a remote backend using AWS S3 and DynamoDB. Walk through the complete migration process, including the steps to move existing state to the remote backend without losing any infrastructure data.

17. A colleague accidentally ran `terraform apply` without acquiring the state lock, and now two engineers have conflicting state files. How would you diagnose this situation, and what steps would you take to reconcile the state and prevent this from happening again?

18. Your team uses Terraform with an S3 remote backend. During a `terraform plan`, you receive an error stating that the state lock cannot be acquired. The engineer who last ran Terraform is unavailable. How would you safely investigate and resolve the state lock issue without risking state corruption?

19. You are designing the remote backend strategy for a large enterprise with 50+ Terraform workspaces across multiple AWS accounts. What factors would you consider when designing the backend architecture, and how would you organize state files to ensure proper isolation, access control, and auditability?

20. A production deployment failed midway through a `terraform apply`, leaving some resources created and others not. The state file is now in an inconsistent state. How would you approach diagnosing and recovering from this partial apply scenario?

### Modules & Reusability

21. Your organization wants to create a reusable Terraform module for provisioning standardized VPCs across multiple AWS accounts and regions. What are the key design principles you would follow, what inputs and outputs would you expose, and how would you handle the varying requirements of different teams while maintaining standardization?

22. A team is using a public Terraform module from the Terraform Registry but needs to customize one specific resource within the module that cannot be configured through the module's input variables. What options do you have, and what are the trade-offs of each approach?

23. You are managing a Terraform module that is used by 15 different teams across your organization. You need to release a breaking change to the module. How would you version the module, communicate the change, and manage the migration of all consuming teams without causing production outages?

24. Your team is building a module registry for internal use. A junior engineer asks about the difference between using a Git source, a local path, and the Terraform Registry as module sources. How would you explain each option and when to use them in an enterprise context?

25. You are reviewing a Terraform module that has deeply nested module calls (modules calling modules calling modules). What are the risks of this pattern, and how would you refactor it to improve maintainability and reduce complexity?

### Resource Dependencies & Lifecycle

26. A Terraform deployment is failing because resources are being created in the wrong order. The error indicates that a security group is being referenced before it is created. How would you diagnose dependency issues in Terraform, and what mechanisms does Terraform provide for managing both implicit and explicit dependencies?

27. Your team needs to replace an RDS instance without destroying it first (blue-green style). How would you use Terraform lifecycle rules to achieve this, and what are the risks and considerations when using `create_before_destroy` on stateful resources like databases?

28. A colleague wants to prevent a production database from being accidentally destroyed via Terraform. How would you implement protection against accidental deletion, and what are the limitations of each approach (lifecycle `prevent_destroy`, IAM policies, etc.)?

29. You are managing an EC2 instance that has a user data script. Every time you update the user data, Terraform wants to replace the instance. How would you use lifecycle `ignore_changes` to prevent this, and what are the risks of ignoring changes in production?

30. Your team is using provisioners in Terraform to run configuration scripts on newly created EC2 instances. A senior engineer says provisioners are an anti-pattern. How would you explain the problems with provisioners, and what alternatives would you recommend?

### Terraform Debugging & Troubleshooting

31. A `terraform plan` is taking an unusually long time (over 30 minutes) for a configuration that manages 200 resources. How would you diagnose the performance issue, and what steps would you take to optimize the plan execution time?

32. You receive a cryptic error message during `terraform apply` that says "Error: Provider produced inconsistent result after apply." How would you investigate this error, what are the common causes, and how would you resolve it?

33. A team member reports that `terraform plan` shows no changes, but the actual infrastructure in AWS has been manually modified. How would you explain this situation, and what does it reveal about how Terraform detects drift?

---

## 🔴 Advanced Level Questions

### Enterprise-Scale Infrastructure

34. Your organization is scaling from managing 500 resources to 5,000 resources across 20 AWS accounts using Terraform. The current monolithic Terraform configuration is becoming unmanageable. How would you redesign the infrastructure architecture to support this scale, and what patterns (e.g., Terragrunt, workspaces, account-per-environment) would you consider?

35. You are the lead infrastructure engineer for a platform team supporting 30 application teams. Each team needs isolated AWS environments but must comply with organizational security and networking standards. How would you design a Terraform-based platform that gives teams autonomy while enforcing guardrails?

36. Your company is adopting a multi-account AWS strategy using AWS Organizations. How would you structure your Terraform code to manage resources across multiple accounts, handle cross-account IAM roles, and ensure that each account's state is properly isolated?

37. A large financial services company needs to provision identical infrastructure stacks across 15 AWS regions for data residency compliance. How would you design a Terraform architecture that supports this multi-region deployment while minimizing code duplication and operational overhead?

38. Your platform team needs to implement a self-service infrastructure provisioning system where application teams can request infrastructure through a standardized interface without writing Terraform code directly. How would you design this system using Terraform modules, CI/CD pipelines, and approval workflows?

### Drift Detection & Remediation

39. Your production AWS environment has accumulated significant infrastructure drift over six months due to manual changes made during incidents. You have been tasked with reconciling the Terraform state with the actual infrastructure. How would you approach this systematically without causing downtime?

40. A critical production resource was modified manually during an incident, and the Terraform state no longer reflects reality. The next `terraform plan` shows that Terraform wants to revert the manual change, which would cause another outage. How would you handle this situation, and what process would you put in place to prevent it in the future?

41. Your organization wants to implement continuous drift detection for all Terraform-managed infrastructure. How would you design and implement a drift detection pipeline that alerts on unauthorized changes, generates reports, and integrates with your incident management system?

42. During a routine `terraform plan` in your CI/CD pipeline, you discover that 47 resources show unexpected changes that were not part of any recent deployments. How would you investigate the root cause of this mass drift, and what immediate actions would you take?

43. A team member used `terraform state rm` to remove a resource from the state file without destroying the actual resource. Now the resource exists in AWS but is not managed by Terraform. How would you bring this resource back under Terraform management, and what are the risks involved?

### State Corruption & Recovery

44. Your Terraform state file stored in S3 has been corrupted due to a failed write operation. The backup from S3 versioning is 2 hours old, and significant infrastructure changes were made in that time. How would you approach recovering the state file and reconciling it with the actual infrastructure?

45. A team member accidentally ran `terraform destroy` on a production environment, destroying 150 resources. The S3 state backend has versioning enabled. Walk through the complete disaster recovery process, including how you would restore the state, re-import resources, and validate the recovery.

46. During a Terraform upgrade from version 0.14 to 1.x, the state file format changed and the migration failed halfway through. The state file is now in an unknown format. How would you diagnose and recover from this state migration failure?

47. Your team is using Terraform workspaces, and a developer accidentally applied changes to the production workspace instead of the staging workspace. The production state now contains incorrect resource configurations. How would you identify the scope of the damage and recover?

48. A `terraform state push` command was run with an outdated local state file, overwriting the current remote state with stale data. How would you detect this has happened, assess the impact, and recover the correct state?

### Advanced Module Design

49. You are designing a Terraform module for a complex three-tier web application (load balancer, application servers, database) that needs to support multiple cloud providers (AWS, Azure, GCP). How would you design the module interface to be provider-agnostic while still leveraging provider-specific features?

50. Your organization's Terraform module library has grown to 200+ modules, and teams are struggling to discover and understand available modules. How would you design a module governance system including documentation standards, versioning policies, deprecation workflows, and a searchable module catalog?

51. A team is building a Terraform module that needs to create different sets of resources based on a complex set of input conditions (e.g., different resource configurations for different compliance tiers). How would you design the module to handle this complexity without becoming unmaintainable?

52. You are reviewing a Terraform module that accepts sensitive data (database passwords, API keys) as input variables. The module passes these values to multiple child resources. How would you redesign the module to handle sensitive data securely, and what are the limitations of Terraform's `sensitive` variable attribute?

53. Your team wants to implement module composition patterns where multiple small, focused modules are combined to create larger infrastructure patterns. How would you design the composition layer, manage inter-module dependencies, and ensure that composed modules remain testable and maintainable?

### Provider Management & Conflicts

54. Your Terraform configuration uses three different providers (AWS, Kubernetes, Helm), and after upgrading the AWS provider from 3.x to 4.x, several resources are showing breaking changes. How would you manage this provider upgrade in a production environment with zero downtime?

55. A team is experiencing intermittent failures during `terraform apply` where the AWS provider returns rate limiting errors (HTTP 429). The infrastructure has 500+ resources and the apply takes over an hour. How would you diagnose and resolve provider throttling issues?

56. You are managing a Terraform configuration that uses both the `aws` provider and the `kubernetes` provider. The Kubernetes cluster is created by Terraform using the AWS provider, and the Kubernetes resources depend on the cluster being ready. How would you handle this provider dependency ordering issue?

57. Your organization uses a custom internal provider for managing company-specific resources. After a provider update, several resources are showing plan diffs even though nothing has changed. How would you diagnose whether this is a provider bug or a legitimate configuration drift?

58. A team is using multiple instances of the same provider (e.g., two AWS providers for different regions) in a single Terraform configuration. They are experiencing issues with provider aliases and resource targeting. How would you explain provider aliases and help them resolve the configuration issues?

### Multi-Region Deployments

59. You need to deploy a globally distributed application across 5 AWS regions with identical infrastructure in each region, but with region-specific configurations (e.g., different AMIs, different capacity). How would you structure the Terraform code to manage this multi-region deployment efficiently?

60. Your organization has a primary AWS region (us-east-1) and a disaster recovery region (us-west-2). The DR infrastructure needs to be kept in sync with production but should not be active. How would you manage this with Terraform, including handling the differences between active and passive configurations?

61. A multi-region Terraform deployment is failing because resources in region B depend on outputs from resources in region A, but Terraform is trying to create them in parallel. How would you structure the configuration to enforce the correct creation order across regions?

62. You are managing Route 53 health checks and failover routing across multiple AWS regions using Terraform. A region failover event occurred, and the Terraform state now reflects the failover configuration. How would you manage the state reconciliation when the primary region recovers?

63. Your team needs to implement a blue-green deployment strategy across multiple AWS regions using Terraform. How would you design the Terraform configuration to support traffic shifting, rollback capabilities, and state management for this deployment pattern?

### Terraform Testing

64. Your organization wants to implement a comprehensive testing strategy for Terraform modules. What testing approaches would you implement (unit tests, integration tests, end-to-end tests), what tools would you use (Terratest, terraform test, checkov), and how would you integrate testing into the CI/CD pipeline?

65. A Terraform module has been in production for two years without any automated tests. You have been asked to add a test suite. How would you approach adding tests to an existing module without disrupting production deployments?

66. Your team is using Terratest to test Terraform modules, but the tests are taking 45 minutes to run because they provision real infrastructure. How would you optimize the test suite to reduce execution time while maintaining test coverage?

67. You are implementing contract testing for Terraform modules to ensure that module interfaces remain stable across versions. How would you design the contract tests, and how would you integrate them into the module release process?

---

## 🔵 Expert Level Questions

### Policy as Code & Sentinel

68. Your organization needs to enforce that all AWS resources created by Terraform must have specific mandatory tags (environment, owner, cost-center, project). How would you implement this as a Sentinel policy in Terraform Enterprise, and how would you handle exceptions for resources that cannot be tagged?

69. A security audit has revealed that several Terraform deployments have created S3 buckets with public access enabled. You need to implement a Sentinel policy that prevents this from happening in the future while also providing a remediation path for existing non-compliant resources. How would you design this policy and the associated workflow?

70. Your organization uses Terraform Cloud with Sentinel policies. A new compliance requirement mandates that all production infrastructure changes must be reviewed by at least two senior engineers before being applied. How would you implement this approval workflow using Sentinel and Terraform Cloud's run tasks?

71. You are designing a Sentinel policy framework for a large enterprise with multiple business units, each with different compliance requirements. How would you structure the policies to handle organization-wide mandatory policies, business-unit-specific policies, and team-level overrides?

72. A Sentinel policy is blocking a legitimate infrastructure change because it incorrectly identifies a compliant resource as non-compliant. The policy is in enforcement mode and is blocking a critical production deployment. How would you handle this incident, and what process would you put in place to prevent false positives?

73. Your organization wants to implement cost governance using Sentinel policies in Terraform Cloud. How would you design policies that enforce cost limits per workspace, alert on expensive resource types, and require approval for changes above a certain cost threshold?

74. You need to implement a Sentinel policy that validates Terraform configurations against your organization's network security standards (e.g., no security groups with 0.0.0.0/0 ingress on port 22, all resources must be in approved VPCs). How would you write and test this policy?

### Infrastructure Security Hardening

75. Your security team has identified that Terraform state files stored in S3 contain sensitive data including database passwords and API keys in plaintext. How would you redesign the secrets management strategy to eliminate sensitive data from state files while maintaining operational functionality?

76. A penetration test has revealed that your Terraform CI/CD pipeline has overly permissive IAM roles that could allow privilege escalation. How would you redesign the IAM strategy for Terraform automation using least-privilege principles?

77. Your organization needs to implement a zero-trust security model for Terraform operations. How would you design the authentication, authorization, and audit logging architecture for Terraform in an enterprise environment?

78. A security incident has revealed that a developer committed AWS credentials to a Git repository that was used in a Terraform configuration. How would you respond to this incident, and how would you redesign the credential management strategy to prevent this in the future?

79. Your organization needs to ensure that all Terraform-managed infrastructure complies with CIS benchmarks. How would you implement automated compliance checking as part of the Terraform workflow, and how would you handle resources that cannot be made compliant without significant rework?

80. You are designing a Terraform security scanning pipeline that checks for misconfigurations before infrastructure is deployed. What tools would you integrate (tfsec, Checkov, Terrascan), how would you configure them, and how would you handle false positives without blocking legitimate deployments?

### Incident Response Simulations

81. **INCIDENT:** At 2:47 AM, your monitoring system alerts that 80% of your production EC2 instances have been terminated. Investigation reveals that a Terraform `destroy` was run against the production workspace. The on-call engineer has limited Terraform experience. Walk through the complete incident response process, from initial triage to full recovery.

82. **INCIDENT:** A `terraform apply` in production has been running for 4 hours and appears to be stuck. The state lock is held, preventing any other operations. The deployment was for a critical security patch. How would you investigate the stuck apply, decide whether to force-unlock, and safely complete or roll back the deployment?

83. **INCIDENT:** Your Terraform Cloud workspace is showing that the last successful apply was 3 days ago, but your monitoring shows that infrastructure changes occurred yesterday. Investigation suggests someone may have made changes outside of Terraform. How would you conduct a forensic investigation of unauthorized infrastructure changes?

84. **INCIDENT:** A misconfigured Terraform module was deployed to production, creating security groups that allow unrestricted inbound access to all ports from the internet. The deployment affected 200 EC2 instances. How would you respond to this security incident, including immediate containment, remediation, and post-incident review?

85. **INCIDENT:** During a major release, a Terraform apply failed after creating 50 new resources but before completing the configuration of existing resources. The application is now in a broken state with mixed old and new infrastructure. How would you assess the situation and decide between rolling forward and rolling back?

86. **INCIDENT:** Your organization's Terraform state backend (S3 bucket) has been accidentally deleted by a junior engineer. The bucket contained state files for 30 production workspaces. How would you respond to this critical incident, and what recovery options are available?

87. **INCIDENT:** A provider version was automatically updated in a CI/CD pipeline (due to a missing version constraint), and the new provider version has a breaking change that caused 15 production resources to be replaced during an automated nightly apply. How would you respond and prevent this from happening again?

### Enterprise Migration Strategies

88. Your organization is migrating from manually managed AWS infrastructure (created via console and CLI) to Terraform-managed infrastructure. There are 500+ existing resources across 10 AWS accounts. How would you design and execute this migration strategy without causing downtime or data loss?

89. A large enterprise is migrating from Terraform 0.12 to Terraform 1.x across 200 workspaces managed by 15 different teams. How would you plan and execute this migration, including handling breaking changes, testing, and coordinating across teams?

90. Your organization is migrating from a self-hosted Terraform backend (S3 + DynamoDB) to Terraform Cloud. There are 50 workspaces with complex variable configurations and team access controls. How would you plan and execute this migration with minimal disruption?

91. A company is migrating from AWS to a multi-cloud strategy, adding Azure and GCP alongside existing AWS infrastructure. How would you redesign the Terraform architecture to support multi-cloud operations while maintaining consistent governance, security, and operational practices?

92. Your team is migrating from Terragrunt to native Terraform with workspaces. The current Terragrunt setup has 100+ configurations with complex dependency chains. How would you approach this migration, and what are the key risks and mitigation strategies?

### Scalability Optimization

93. Your Terraform configuration manages 2,000 resources, and `terraform plan` takes 45 minutes to complete. This is blocking your CI/CD pipeline. How would you diagnose the performance bottleneck and implement optimizations to reduce plan time to under 5 minutes?

94. A team is experiencing Terraform state file size issues — the state file has grown to 500MB and is causing performance problems with all state operations. How would you diagnose the root cause and implement a strategy to reduce state file size and improve performance?

95. Your organization runs 500 concurrent Terraform plans across multiple CI/CD pipelines, and you are experiencing API rate limiting from AWS. How would you design a rate limiting and queuing strategy for Terraform operations at enterprise scale?

96. You are designing a Terraform architecture for a platform that needs to provision infrastructure for 1,000 customers, each with isolated environments. How would you design the automation, state management, and operational workflows to manage this scale efficiently?

97. Your team's Terraform modules have grown to include hundreds of resources, and the dependency graph has become extremely complex, causing long plan times and difficult debugging. How would you decompose the monolithic configuration into smaller, independently manageable units?

### Complex State Recovery

98. A `terraform import` operation was run incorrectly, importing a resource with the wrong resource address. This has caused the state to have duplicate entries for the same physical resource. How would you diagnose and fix this state corruption?

99. Your team needs to split a large Terraform state file into multiple smaller state files to improve manageability. The state contains 300 resources with complex interdependencies. How would you plan and execute this state split without causing resource recreation?

100. A state file contains references to resources that no longer exist in the cloud provider (orphaned state entries). Running `terraform plan` produces hundreds of errors. How would you systematically clean up the orphaned state entries while ensuring you don't accidentally remove entries for resources that do exist?

101. You need to move resources between Terraform workspaces (e.g., moving a shared database from a team workspace to a shared services workspace) without destroying and recreating the resources. How would you execute this state migration?

102. A team has been managing the same physical infrastructure with two different Terraform configurations (due to a miscommunication), resulting in duplicate state entries. How would you identify and resolve this state conflict?

### Multi-Team Platform Governance

103. You are the platform engineering lead responsible for Terraform governance across 50 engineering teams. How would you design and implement a governance framework that enforces security and compliance standards while giving teams the autonomy to move quickly?

104. Your organization has a central platform team and 20 application teams. The platform team manages shared infrastructure (networking, security), and application teams manage their own workloads. How would you design the Terraform architecture to support this operating model, including cross-team dependencies and access controls?

105. A large enterprise needs to implement a Terraform module approval process where new modules must be reviewed and approved by a security team before they can be used in production. How would you design this workflow using Terraform Cloud, Git, and CI/CD tools?

106. Your organization is implementing a "golden path" for infrastructure provisioning where teams should use pre-approved patterns. How would you use Terraform modules, Sentinel policies, and CI/CD automation to enforce the golden path while still allowing exceptions for legitimate use cases?

107. You are designing the access control model for Terraform Cloud in an enterprise with 500 engineers across 30 teams. How would you structure organizations, workspaces, teams, and permissions to enforce least-privilege access while maintaining operational efficiency?

---

## 🔘 Scenario-Based MCQs

### State Management MCQs

108. Your team runs `terraform apply` and it fails midway. When you check the state file, some resources are listed as created but don't exist in AWS. Which of the following is the BEST first step to resolve this?
    - A) Run `terraform destroy` and start over
    - B) Manually edit the state file to remove the phantom resources
    - C) Run `terraform refresh` to sync the state with actual infrastructure
    - D) Run `terraform state rm` for each phantom resource, then re-apply

109. You need to rename a Terraform resource from `aws_instance.web` to `aws_instance.web_server` without destroying and recreating the EC2 instance. Which command should you use?
    - A) `terraform state rename aws_instance.web aws_instance.web_server`
    - B) `terraform state mv aws_instance.web aws_instance.web_server`
    - C) `terraform import aws_instance.web_server <instance-id>`
    - D) Simply rename the resource block in the configuration and run `terraform apply`

110. A `terraform plan` shows that a resource will be destroyed and recreated. You want to prevent this specific resource from being destroyed in production. Which lifecycle argument should you use?
    - A) `ignore_changes = all`
    - B) `prevent_destroy = true`
    - C) `create_before_destroy = true`
    - D) `replace_triggered_by = []`

111. Your S3 backend state file is locked by a process that has crashed. The DynamoDB lock table shows an active lock. What is the safest approach to resolve this?
    - A) Delete the lock entry directly from DynamoDB
    - B) Run `terraform force-unlock <lock-id>` after verifying no active Terraform process is running
    - C) Delete the state file and start fresh
    - D) Wait 24 hours for the lock to expire automatically

112. You want to move a resource from one Terraform state file to another without destroying it. Which combination of commands achieves this?
    - A) `terraform state rm` in source, `terraform import` in destination
    - B) `terraform state pull`, edit JSON, `terraform state push`
    - C) `terraform state mv -state-out=<destination.tfstate>` followed by updating the configuration
    - D) Copy the state file and run `terraform refresh` in both workspaces

### Provider & Configuration MCQs

113. You have two AWS providers configured — one for us-east-1 and one for eu-west-1. A resource needs to use the eu-west-1 provider. How do you specify this?
    - A) Set `region = "eu-west-1"` in the resource block
    - B) Use `provider = aws.eu-west-1` in the resource block with an aliased provider
    - C) Create a separate Terraform configuration file for eu-west-1 resources
    - D) Use a `provider_override` block in the resource

114. Which of the following is TRUE about `terraform.tfvars` files?
    - A) They are automatically encrypted when stored in version control
    - B) They are automatically loaded by Terraform if present in the working directory
    - C) They take precedence over environment variables prefixed with `TF_VAR_`
    - D) They can only contain string values, not complex types

115. A module output is marked as `sensitive = true`. Which statement is CORRECT about how this affects the output?
    - A) The value is encrypted in the state file
    - B) The value is redacted in `terraform plan` and `terraform apply` output but stored in plaintext in the state file
    - C) The value cannot be used as an input to other resources
    - D) The value is automatically stored in AWS Secrets Manager

### CI/CD & Workflow MCQs

116. Your CI/CD pipeline runs `terraform plan` on every pull request. A developer's PR shows a plan that will destroy a production database. What is the BEST practice to handle this?
    - A) Automatically apply the plan if all tests pass
    - B) Block the PR and require manual approval from a senior engineer before merging
    - C) Add a `prevent_destroy` lifecycle rule and re-run the pipeline
    - D) Reject the PR automatically based on the plan output

117. You are implementing a GitOps workflow for Terraform. Which of the following best describes the GitOps principle as applied to Terraform?
    - A) All Terraform commands are run manually by engineers
    - B) The Git repository is the single source of truth, and infrastructure changes are applied automatically when code is merged to the main branch
    - C) Terraform state is stored in Git alongside the configuration
    - D) All infrastructure changes require a Jira ticket before being committed to Git

118. Your Terraform CI/CD pipeline needs to authenticate to AWS without storing long-lived credentials. Which approach is MOST secure for a GitHub Actions pipeline