<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/5/57/ServiceNow_logo.svg" alt="ServiceNow" width="220"/>
</p>

<h1 align="center">ServiceNow ITSM — IT Service Management Lab</h1>

<p align="center">
  Building a full ITIL 4 workflow on a free ServiceNow Personal Developer Instance.<br/>
  <em>Incident Management · Service Catalog · Change Approval · Reporting</em>
</p>

---

## 🎯 Objective

Build a fully functional ITSM environment demonstrating the four ITIL 4 processes an IT support role touches daily: **Incident**, **Service Request**, **Change**, and **Reporting**. Every screenshot is captured from a live ServiceNow instance running the Zurich release.

---

## 🧰 Environments and Technologies Used

- ServiceNow Personal Developer Instance (Zurich release)
- ITIL 4 Foundation concepts
- Service Desk, Service Catalog, Change Management, and Reports modules

## 🖥️ Operating Systems Used

- macOS (browser client)
- ServiceNow cloud-hosted platform (no local install)

---

## 🪜 High-Level Steps

1. Provision a free ServiceNow Personal Developer Instance
2. Create, work, and resolve an Incident end-to-end
3. Build a Service Catalog item with custom variables
4. Submit a Normal Change Request and push it through the approval workflow
5. Build a bar chart Report of incident volume grouped by priority

---

## 🎫 Step 1 — Incident Management

Simulated a real end-user support call: user cannot access Outlook, receiving a "Cannot connect to Exchange server" error. Categorized as **Software / Email** with **Priority 3 - Moderate** (calculated from Impact × Urgency), routed to Service Desk, and assigned to an ITIL User for resolution.

Documented the investigation in **Work Notes** (internal view) and the fix in **Resolution Notes**, then closed the ticket with a formal Resolution Code.

<p align="center">
  <img src="./01a-incident-activity-log.png" alt="Incident Activity Log" width="900"/>
</p>

*The Activity Log captures every state transition and field change with timestamp — the audit trail auditors and compliance teams rely on.*

<p align="center">
  <img src="./01b-incident-top.png" alt="Incident Record Detail" width="900"/>
</p>

*The completed incident record showing Priority calculation, routing, and the Resolution Information section.*

---

## 🛒 Step 2 — Service Catalog Item

Built a **New Laptop Request** catalog item so end users can self-serve hardware requests through the ServiceNow portal instead of calling the help desk. Added four custom variables — Requester Name, Business Justification, Required By Date, and Laptop Model Preference — with the first three set to mandatory to prevent incomplete submissions.

<p align="center">
  <img src="./02-catalog-item.png" alt="Service Catalog Item" width="900"/>
</p>

*The catalog item with all four custom variables configured. Under ITIL 4, this is Service Request Management — distinct from Incidents (unplanned outages) and Changes (planned modifications).*

---

## ✅ Step 3 — Change Management and Approval Workflow

Created a **Normal Change Request** to deploy security patch MS24-001 to all Windows workstations, addressing CVE-2024-0001 (CVSS 7.8). Filled in the complete planning documentation: justification, implementation plan, risk analysis, backout plan, and test plan. Submitted for approval and advanced the change through New → Assess → Authorize.

<p align="center">
  <img src="./03a-change-top.png" alt="Change Request in Approval Workflow" width="900"/>
</p>

*The state progression banner at the top shows New ✓ → Assess ✓ → Authorize (current) → Scheduled → Implement → Review → Closed. The change sits at the CAB approval gate before it can advance. This is the exact multi-gate pattern real enterprises use for production changes.*

---

## 📊 Step 4 — Reporting

Built an **Incident Volume by Priority** bar chart in the Report Builder. This is the kind of view an IT service manager reviews weekly to spot pressure points, justify staffing, and identify systemic issues that need Problem Management follow-up.

<p align="center">
  <img src="./04-report.png" alt="Incident Volume by Priority" width="900"/>
</p>

*Distribution: 5 Critical, 3 Moderate, 1 High, 1 Planning. Critical volume dominating would trigger a Problem Management investigation for a systemic cause.*

---

## 📚 ITIL 4 Vocabulary Cheat Sheet

| Term | Definition | ServiceNow Module |
|---|---|---|
| **Incident** | Unplanned interruption to a service | Service Desk → Incidents |
| **Problem** | Root cause of one or more incidents | Service Desk → Problems |
| **Change** | Planned modification to infrastructure or applications | Change → Changes |
| **Service Request** | User request for something new (access, hardware, information) | Service Catalog |
| **SLA** | Committed response and resolution times per priority | SLA → Definitions |
| **CMDB** | Configuration Management Database — IT asset inventory | Configuration → CIs |

---

## 🎯 Skills Demonstrated

- Full ITIL 4 incident lifecycle from creation through closure
- Priority calculation via Impact × Urgency matrix
- Ticket routing through Assignment Groups
- Service Catalog design with custom form variables
- Change approval workflow configuration
- Report Builder with grouping, filters, and visualizations
- ITIL vocabulary applied to concrete ServiceNow modules

---

## 🔗 Portfolio Series

Part of a five-lab IT / Security / Cloud portfolio.

| # | Lab | Focus |
|---|---|---|
| 1 | [Active Directory on Azure](https://github.com/ebazan33/active-directory-azure-lab) | Identity and access |
| 2 | [Wireshark Network Analysis](https://github.com/ebazan33/Wireshark-Network-Analysis) | Network visibility |
| 3 | Splunk SIEM | Security monitoring |
| 4 | **ServiceNow ITSM** | IT service management *(this repo)* |
| 5 | Nessus | Vulnerability management *(upcoming)* |

---

<p align="center">
  <sub>Built by <a href="https://github.com/ebazan33">Elian Bazan</a> · Rio Grande Valley, TX</sub>
</p>
