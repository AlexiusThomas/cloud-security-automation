# AWS Cloud Security Automation & Automated Remediation

[![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform)](https://developer.hashicorp.com/terraform)
[![AWS](https://img.shields.io/badge/Cloud-AWS-232F3E?logo=amazonaws)](https://aws.amazon.com/)
[![Security](https://img.shields.io/badge/Focus-Cloud_Security-red)](https://aws.amazon.com/security/)
[![CI](https://github.com/AlexiusThomas/cloud-security-automation/actions/workflows/terraform.yml/badge.svg)](https://github.com/AlexiusThomas/cloud-security-automation/actions/workflows/terraform.yml)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## Project Status

**Cloud Security Automation Architecture — In Development**

This project demonstrates the design of an automated AWS security detection and remediation platform using Infrastructure as Code.

The target architecture incorporates:

- Amazon GuardDuty
- AWS Security Hub
- AWS Config
- Amazon EventBridge
- AWS Lambda
- Amazon SNS
- Amazon CloudWatch
- AWS IAM
- Terraform
- GitHub Actions

> Components described as part of the target architecture should only be considered implemented once their corresponding infrastructure and automation code have been added, tested, and validated.

---

# Overview

Cloud security becomes difficult to manage when engineers depend entirely on manual detection and remediation.

A security finding may be generated, but the value of that finding depends on how quickly the organization can:

**Detect → Evaluate → Alert → Remediate → Verify**

This project explores how AWS security services and serverless automation can work together to identify security or configuration problems and trigger controlled remediation workflows.

The goal is to reduce repetitive manual security operations while maintaining visibility and control over automated changes.

---

# Problem

Cloud environments continuously change.

Resources are created, modified, and removed, which can introduce security risks such as:

- Publicly exposed resources
- Configuration drift
- Overly permissive access
- Disabled security controls
- Unauthorized changes
- Unencrypted resources
- Suspicious API activity
- Security findings that remain unresolved

A purely manual process creates several challenges:

- Slow response time
- Repetitive investigation
- Inconsistent remediation
- Human error
- Alert fatigue
- Difficulty operating at scale

---

# Target Solution

The target architecture combines AWS security services with event-driven automation.

Security and configuration services detect suspicious activity or noncompliant resources.

Events are routed through Amazon EventBridge.

AWS Lambda performs approved remediation actions.

Amazon SNS provides notifications.

CloudWatch provides operational visibility into the automation.

```text
AWS Environment
      |
      +------------------+
      |                  |
      v                  v
 AWS Config          GuardDuty
      |                  |
      +--------+---------+
               |
               v
         Security Hub
               |
               v
          EventBridge
               |
        +------+------+
        |             |
        v             v
      Lambda         SNS
   Remediation    Notification
        |
        v
   AWS Resource
        |
        v
     Verify
```

The operational lifecycle is:

**Detect → Evaluate → Trigger → Remediate → Notify → Verify**

---

# Target Architecture

```text
                   AWS Resources
                        |
          +-------------+-------------+
          |                           |
          v                           v
     AWS Config                  GuardDuty
 Configuration Rules          Threat Detection
          |                           |
          +-------------+-------------+
                        |
                        v
                 AWS Security Hub
                        |
                        v
                 Amazon EventBridge
                        |
              +---------+---------+
              |                   |
              v                   v
        AWS Lambda             Amazon SNS
        Remediation               |
              |                   v
              |              Security Alert
              v
       AWS Resource
              |
              v
       Corrected State


Operational Visibility
----------------------

Lambda / EventBridge / Security Services
                  |
                  v
          Amazon CloudWatch
          Logs / Metrics / Alarms
```

![Architecture Diagram](architecture/architecture-diagram.png)

---

# Core Security Workflow

## 1. Detect

AWS security services identify suspicious activity or configuration problems.

Potential detection sources include:

- AWS Config
- Amazon GuardDuty
- AWS Security Hub

## 2. Evaluate

The finding or compliance event is evaluated to determine whether automated remediation is appropriate.

## 3. Trigger

Amazon EventBridge matches the relevant event and invokes the appropriate remediation workflow.

## 4. Remediate

AWS Lambda performs a predefined corrective action.

## 5. Notify

Amazon SNS can notify operators that a security event occurred and remediation was attempted.

## 6. Verify

The resource state should be checked again to confirm that remediation succeeded.

The process is not complete at:

**Lambda executed successfully**

The desired outcome is:

**Resource returned to expected secure state**

---

# AWS Services

| AWS Service | Target Purpose |
|---|---|
| AWS Config | Detect resource configuration and compliance changes |
| Amazon GuardDuty | Detect suspicious AWS activity and potential threats |
| AWS Security Hub | Aggregate and prioritize security findings |
| Amazon EventBridge | Route security events to automation workflows |
| AWS Lambda | Execute automated remediation logic |
| Amazon SNS | Notify operators of security events and remediation actions |
| Amazon CloudWatch | Provide logs, metrics, alarms, and operational visibility |
| AWS IAM | Control permissions used by security automation |
| Terraform | Define security infrastructure as code |

---

# Example Automated Remediation

A useful first automation for this project would be detecting and correcting an improperly exposed resource.

Example:

```text
Configuration Change
        |
        v
    AWS Config
        |
        v
NON_COMPLIANT
        |
        v
   EventBridge
        |
        v
      Lambda
        |
        v
 Correct Resource
        |
        v
      SNS
        |
        v
 Notify Operator
        |
        v
 Verify Compliance
```

This demonstrates the difference between:

**Monitoring a problem**

and

**Detecting and responding to a problem automatically.**

---

# Example Scenario: Public S3 Bucket

## Problem

An S3 bucket configuration violates the organization's expected security policy.

## Detect

AWS Config evaluates the resource and identifies the noncompliant configuration.

## Trigger

EventBridge receives the compliance-change event.

## Remediate

Lambda executes an approved remediation action.

For example, the automation could restore the expected public-access-block configuration.

## Notify

SNS sends information about:

- Resource
- Finding
- Remediation action
- Result

## Verify

AWS Config evaluates the resource again.

The workflow is complete only when the resource returns to the expected compliant state.

---

# Example Scenario: Suspicious Security Finding

GuardDuty detects suspicious AWS activity.

```text
GuardDuty
    |
    v
Security Finding
    |
    v
Security Hub
    |
    v
EventBridge
    |
    +------> SNS Alert
    |
    v
Automation Decision
```

Not every security finding should automatically trigger a destructive remediation action.

The response should depend on:

- Finding severity
- Confidence
- Resource type
- Business impact
- Approved remediation policy

This introduces an important operational principle:

**Automate predictable responses, but maintain control over high-impact actions.**

---

# IAM and Least Privilege

Security automation creates a particularly important IAM challenge.

A remediation Lambda may require permission to modify AWS resources.

Giving it broad administrator permissions would make implementation easier, but would significantly increase risk.

Instead:

```text
EventBridge
     |
     v
Remediation Lambda
     |
     v
Restricted IAM Role
     |
     +--> Only required API actions
     |
     +--> Only required resources
```

Each remediation function should receive only the permissions necessary for its specific action.

---

# Failure-Mode Analysis

Automated remediation itself can fail.

The system therefore needs monitoring just like any other production workload.

## Scenario 1: Lambda Remediation Fails

**Possible causes:**

- IAM permission denied
- Invalid resource state
- API error
- Timeout
- Resource dependency
- Incorrect remediation logic

**Investigation:**

1. Review Lambda execution status.
2. Review CloudWatch logs.
3. Identify the failed AWS API call.
4. Check IAM permissions.
5. Verify the resource state.
6. Correct the root cause.
7. Retry safely.
8. Verify remediation.

---

## Scenario 2: EventBridge Rule Does Not Match

**Problem:**

A security event occurs, but the remediation function never executes.

**Troubleshooting path:**

```text
Security Finding
      |
      v
EventBridge Event
      |
      v
Rule Pattern
      |
      v
Target
      |
      v
Lambda
```

Verify each stage rather than assuming Lambda is the problem.

---

## Scenario 3: Automated Remediation Causes Unexpected Impact

Automation can execute mistakes faster than humans.

A poorly designed remediation could:

- Interrupt production traffic
- Remove required access
- Modify the wrong resource
- Trigger repeatedly
- Create a remediation loop

Controls should include:

- Least privilege
- Specific event matching
- Idempotent remediation
- Logging
- Testing
- Resource scoping
- Approval for high-impact actions

---

## Scenario 4: Security Finding Storm

Suppose the environment suddenly generates hundreds or thousands of findings.

The system should not assume unlimited processing capacity.

Evaluate:

- EventBridge event volume
- Lambda concurrency
- API throttling
- SNS notification volume
- Downstream AWS service quotas
- Duplicate remediation attempts

Automation must scale safely rather than simply execute every action as quickly as possible.

---

# Idempotent Remediation

A remediation function may receive the same event more than once.

The function should therefore determine whether remediation is still required before making a change.

```text
Security Event
      |
      v
Check Current State
      |
   +--+--+
   |     |
Secure  Insecure
   |     |
   v     v
 No-op  Remediate
```

This makes repeated execution safer.

---

# Observability

Security automation must be observable.

Important operational signals include:

## Lambda

- Invocations
- Errors
- Duration
- Throttles

## EventBridge

- Triggered rules
- Failed invocations

## AWS Config

- Compliant resources
- Noncompliant resources

## Security Hub

- Findings by severity
- Finding status

## GuardDuty

- Findings
- Severity
- Resource affected

## Remediation

Track:

- Remediation attempted
- Remediation succeeded
- Remediation failed
- Resource verified

---

# Troubleshooting Strategy

When automated remediation does not work, follow the complete event path.

```text
Resource
   |
   v
Detection Service
   |
   v
Security Finding
   |
   v
EventBridge
   |
   v
Lambda
   |
   v
AWS API
   |
   v
Resource State
```

## 1. Confirm Detection

Did Config, GuardDuty, or Security Hub generate the expected finding?

## 2. Confirm Event

Did EventBridge receive the event?

## 3. Confirm Rule Match

Did the event match the intended rule?

## 4. Confirm Invocation

Was Lambda invoked?

## 5. Review Logs

What happened inside the remediation function?

## 6. Check IAM

Did the Lambda execution role have the required permission?

## 7. Check Resource State

Did the AWS resource actually change?

## 8. Verify Security State

Did the resource return to the intended compliant state?

Operational workflow:

**Detect → Trace → Isolate → Remediate → Verify**

---

# Infrastructure as Code

Terraform provides a repeatable method for defining the security automation infrastructure.

Target structure:

```text
terraform/
├── environments/
│   └── dev/
│
└── modules/
    ├── config/
    ├── guardduty/
    ├── security-hub/
    ├── eventbridge/
    ├── remediation-lambda/
    ├── sns/
    ├── iam/
    └── monitoring/
```

The exact structure should match the implemented Terraform resources.

---

# CI/CD Validation

Infrastructure changes should be validated before deployment.

```bash
terraform fmt -check -recursive
terraform init -backend=false
terraform validate
```

Before applying:

```bash
terraform plan
```

The plan should be reviewed carefully because security automation may receive permissions capable of modifying AWS resources.

The workflow is:

**Code → Validate → Review → Deploy → Test → Verify**

---

# Security Considerations

Security automation must itself be secured.

### Least Privilege

Remediation roles should have narrowly scoped permissions.

### Credential Protection

Do not store permanent AWS credentials in source control.

### Auditability

Automated actions should produce logs showing:

- What triggered the action
- Which resource was affected
- What change was attempted
- Whether it succeeded

### Safe Automation

High-impact security actions should require additional controls where appropriate.

### Resource Scope

Remediation should target only intended resources.

---

# Deployment

## Clone Repository

```bash
git clone https://github.com/AlexiusThomas/cloud-security-automation.git
cd cloud-security-automation
```

## Navigate to Terraform

```bash
cd terraform/environments/dev
```

## Verify AWS Identity

```bash
aws sts get-caller-identity
```

## Initialize

```bash
terraform init
```

## Validate

```bash
terraform fmt -check -recursive
terraform validate
```

## Review

```bash
terraform plan
```

## Deploy

Once the required resources have been implemented and reviewed:

```bash
terraform apply
```

---

# Operational Validation

A successful Terraform deployment does not prove that the security automation works.

Validation should include a controlled security test.

Example:

```text
Introduce Test Misconfiguration
           |
           v
       Detection
           |
           v
     Event Generated
           |
           v
   Lambda Invoked
           |
           v
     Remediation
           |
           v
     Notification
           |
           v
       Verification
```

Evidence should demonstrate:

- Finding generated
- EventBridge rule triggered
- Lambda executed
- Correct resource targeted
- Remediation succeeded
- SNS notification generated
- Resource returned to compliant state
- CloudWatch logs captured the workflow

---

# Cost Considerations

Potential costs include:

- AWS Config evaluations
- GuardDuty
- Security Hub
- Lambda invocations
- EventBridge events
- SNS notifications
- CloudWatch logs

Development environments should use controlled testing and should remove unnecessary resources after validation.

Cost should be balanced against the security and operational value of the controls.

---

# Lessons Learned

This project demonstrates several important cloud engineering principles:

- Security findings need an operational response process.
- Detection without remediation can leave risks unresolved.
- Automated remediation reduces repetitive manual work.
- Automation must be designed to fail safely.
- Security automation requires least-privilege IAM.
- Automated actions need logging and verification.
- Event-driven architectures are useful for security response.
- Idempotency makes remediation safer.
- Infrastructure as Code improves consistency.
- Security automation must be monitored like any other production system.
- The greater the power of an automation, the more carefully its scope must be controlled.

---

# Implementation Roadmap

- [ ] Implement AWS Config
- [ ] Add initial Config compliance rule
- [ ] Implement EventBridge security event routing
- [ ] Implement remediation Lambda
- [ ] Create least-privilege Lambda IAM role
- [ ] Implement SNS notifications
- [ ] Add CloudWatch logging
- [ ] Test automated remediation
- [ ] Verify post-remediation compliance
- [ ] Add GuardDuty
- [ ] Add Security Hub
- [ ] Route security findings through EventBridge
- [ ] Add severity-based handling
- [ ] Add remediation failure alarms
- [ ] Add additional remediation workflows
- [ ] Add automated tests
- [ ] Perform failure testing

Mark items complete only after they have actually been implemented and validated.

---

# Future Improvements

- Step Functions remediation workflows
- Manual approval for high-impact actions
- Dead-letter queues
- Automated rollback
- Cross-account security automation
- Multi-account Security Hub aggregation
- GuardDuty delegated administration
- AWS Config conformance packs
- AWS Systems Manager Automation
- Security dashboards
- Automated ticket creation
- Policy-as-code
- Security testing
- Automated evidence collection

---

# What This Project Demonstrates

This project is designed to demonstrate the intersection of:

**Cloud Infrastructure + Security + Automation + Operations**

The engineering lifecycle is:

**Detect → Evaluate → Automate → Remediate → Verify → Improve**

Rather than simply generating security alerts, the architecture considers how findings can become controlled, observable, and repeatable operational responses.

The project also demonstrates an important SRE principle:

**Automation should reduce repetitive operational work without hiding failures or creating uncontrolled risk.**

---

## Documentation

- [Architecture Notes](docs/architecture.md)
- [Deployment Guide](docs/deployment.md)
- [Troubleshooting Guide](docs/troubleshooting.md)

## Author

**Alexius Thomas**

- GitHub: AlexiusThomas
- LinkedIn: Alexius Victoria

## License

This project is licensed under the MIT License.
````
