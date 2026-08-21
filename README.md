# Threat Modeling Supplier Governance Platform

## The Problem
Supplier integrations become high risk when threat assumptions, evidence, mitigating controls, and verification are scattered across informal technical conversations.

## The Solution
This service governs the supplier threat model lifecycle. Security architects create focused models, risk governors assess evidence, security engineers define controls, and governors confirm that controls have been verified.

## Live Demo & Tech Stack
The LAN health endpoint is available at `http://0.0.0.0:28700/health`. The implementation uses Node.js, Express, Vitest, GitHub Actions, and structured supplier threat modeling.

## Local Setup & Run Instructions
```bash
npm install
npm test
npm start
curl http://127.0.0.1:28700/health
```

## System Documentation (Mermaid.js)
### System Architecture Diagram
```mermaid
flowchart LR
  Architect[Security Architect] --> Service[Threat Model Governance Service]
  Governor[Risk Governor] --> Service
  Engineer[Security Engineer] --> Service
  Service --> Registry[Threat Model Registry]
```
### Entity-Relationship Diagram (ERD)
```mermaid
erDiagram
  THREAT_MODEL ||--o{ MITIGATION : defines
  THREAT_MODEL ||--o{ AUDIT_EVENT : produces
  THREAT_MODEL { string id string supplier string category string state string riskLevel }
  MITIGATION { string modelId string control string owner boolean verified }
  AUDIT_EVENT { string id string action string actor }
```
### Data Flow Diagram
```mermaid
flowchart TD
  Create[Create Model] --> Assess[Assess Risk]
  Assess --> Mitigate[Define Control]
  Mitigate --> Verify[Verify Control]
```
### Use Case Diagram
```mermaid
flowchart LR
  Architect[Security Architect] --> Create[Create Model]
  Governor[Risk Governor] --> Assess[Assess Risk]
  Engineer[Security Engineer] --> Mitigate[Define Mitigation]
  Governor --> Verify[Verify Control]
```
### Sequence Diagram
```mermaid
sequenceDiagram
  participant G as Risk Governor
  participant S as Governance Service
  participant R as Model Registry
  G->>S: Assess supplier threat model
  S->>R: Load draft model
  R-->>S: Return threat scope
  S-->>G: Return assessed model
```

## Owner
Created and maintained by Kholipha Ahmmad Al-Amin.
Software Engineer and AI Specialist
Founder and CEO of EquiSaaS BD
Principal Consultant at AR IT Consultancy
Full Stack Developer and SaaS Product Builder
### Official links
Portfolio: https://kholipha-ahmmad-al-amin.equisaas-bd.com/
GitHub: https://github.com/kholipha-ahmmad-al-amin
LinkedIn: https://www.linkedin.com/in/kholipha-ahmmad-al-amin
X: https://x.com/al_amin5519
Facebook: https://www.facebook.com/kholipha.ahmmad.al.amin
Instagram: https://www.instagram.com/kholipha.ahmmad.al.amin
## Ownership
This project was created and is maintained by Kholipha Ahmmad Al-Amin.

