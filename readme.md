# AI for Network Operations

This repository inventories work, drafts, meetings, etc. related to AINETOPS within the IETF.

This repository is maintained by Qin Wu (bill.wu@huawei.com) and Dan King (d.king@lancaster.ac.uk). Please email them any missing work or meetings you would like to see included or linked in this repository.

The following mailing list exists for **discussion of AI techniques -- including but not limited to agentic and generative approaches -- as they relate to IETF-based network operations.**

* [ainetops](https://mailman3.ietf.org/mailman3/lists/ainetops.ietf.org/)

Several other IETF lists covering AI topics may also be found at the [end of this page](#ai-related-mailing-lists).

## Table of Contents

- [Meetings](https://github.com/IETF-OPS-AD/AINETOPS/blob/main/meetings.md)
- [Presentations](#presentations)
- [Internet-Drafts](#internet-drafts)
  - [Network Operations](#network-operations) (OPS Discussion in AINETOPS)
    - [Intent Task Management](#intent-interface-for-network-management-agent-on-task-management)
    - [A2A and MCP for Network Management](#a2a-and-mcp-for-network-management)
    - [Knowledge Graph](#knowledge-graph)
    - [AI Inference API and Routing](#ai-inference-api-and-routing)
    - [Misc](#others)
  - [LLM/AI Benchmarking](#llmai-benchmarking) (OPS Discussion in BPM)
  - [Discovery & Naming](#discovery--naming) (Discussion in DAWN)
  - [Transport](#transport) (Discussion in Agent2Agent)
  - [Security (including Authentication & Authorization)](#security-including-authentication--authorization)
  - [Agent Use of Delegation and Interaction Traceability](#agent-use-of-delegation-and-interaction-traceability)(Discussion in AUDIT)
  - [Observability Intervention and Control](#observability-intervention-and-control) (Discussion has been moved from AINETOPS to ICON)
  - [Inter-Agent Communication](#inter-agent-communication) (Discussion in Agent2Agent)
  - [Networking for AI / AIDC](#networking-for-ai--aidc)
  - [Misc](#misc)
- [Side Meetings](#side-meetings)
- [Hackathons](#hackathons)
- [Incoming IETF Liaison Statements](#incoming-ietf-liaison-statements)
- [Outgoing IETF Liaison Statements](#outgoing-ietf-liaison-statements)
- [AI-related Mailing Lists](#ai-related-mailing-lists)
- [Further AINETOPS Reading](#further-ainetops-reading)

## Presentations

## Internet-Drafts

### Network Operations

#### Intent Interface for Network Management Agent on Task Management

* [draft-zhao-nmop-nma-a2u-yang](https://datatracker.ietf.org/doc/draft-zhao-nmop-nma-a2u-yang/):Framework and YANG Data Model for the NMA A2U Interface
* [draft-wu-nmop-nma-nti-problem-statement](https://datatracker.ietf.org/doc/draft-wu-nmop-nma-nti-problem-statement/):Problem Statement for Standardizing
   the northbound  Task Interface (NTI) of the Network Management Agent
* [draft-king-rokui-ainetops-usecases](https://datatracker.ietf.org/doc/draft-king-rokui-ainetops-usecases): Artificial Intelligence (AI) for Network Operations
* [draft-zhao-nmop-network-management-agent](https://datatracker.ietf.org/doc/draft-zhao-nmop-network-management-agent): AI-based Network Management Agent (NMA):
   Concepts and Architecture
* [draft-zhao-ccamp-actn-optical-network-agent](https://datatracker.ietf.org/doc/draft-zhao-ccamp-actn-optical-network-agent): Integration of Network Management
   Agent (NMA) into ACTN-Based Optical Network
* [draft-feng-nmop-naim-mcp](https://datatracker.ietf.org/doc/draft-feng-nmop-naim-mcp/):Implementing the NAIM Framework over the Model Context Protocol
* [draft-sun-nmop-agent-lifecycle-management](https://datatracker.ietf.org/doc/draft-sun-nmop-agent-lifecycle-management/): The requirements of Agent Lifecycle Management
* [draft-sun-ainetops-nma-lifecycle-yang](https://datatracker.ietf.org/doc/draft-sun-ainetops-nma-lifecycle-yang/): NMA Lifecycle Management YANG Data Model
* [draft-sun-ainetops-task-and-evidence-model](https://datatracker.ietf.org/doc/draft-sun-ainetops-task-and-evidence-model/): Task and Evidence Information Model for AINETOps
* [draft-rqd-ainetops-problem-statement](https://datatracker.ietf.org/doc/draft-rqd-ainetops-problem-statement/): The problem statement of AI Native Network Operations


### A2A and MCP for Network Management

* [draft-smith-opsawg-ai-network-governance](https://datatracker.ietf.org/doc/draft-smith-opsawg-ai-network-governance): Governance Framework for AI-Mediated Autonomous Network Device Management communication in network management.
* [draft-zhao-opsawg-agent-gateway-policy](https://datatracker.ietf.org/doc/draft-zhao-opsawg-agent-gateway-policy/):Agent Gateway Policy Control Model
* [draft-yang-nmrg-mcp-nm](https://datatracker.ietf.org/doc/draft-yang-nmrg-mcp-nm): Applicability of MCP for the Network Management
* [draft-yang-nmrg-a2a-nm](https://datatracker.ietf.org/doc/draft-yang-nmrg-a2a-nm): Applicability of A2A to the Network Management
* [draft-zeng-opsawg-applicability-mcp-a2a](https://datatracker.ietf.org/doc/draft-zeng-opsawg-applicability-mcp-a2a/): When NETCONF Is Not Enough: Applicability
  of MCP and A2A for Advanced Network Management Scenarios
* [draft-zw-opsawg-mcp-network-mgmt](https://datatracker.ietf.org/doc/draft-zw-opsawg-mcp-network-mgmt/): Model Context Protocol (MCP) Extensions for Network
  Equipment Management
* [draft-zeng-nmrg-mcp-usecases-requirements](https://datatracker.ietf.org/doc/draft-zeng-nmrg-mcp-usecases-requirements/):MCP for Network Management: Problem
  Statement, Use Cases, and Requirements
* [draft-zeng-opsawg-llm-netconf-gap](https://datatracker.ietf.org/doc/draft-zeng-opsawg-llm-netconf-gap/): Gap Analysis of Network Configuration Protocols in LLM-Driven Intent-Based Networking

### Knowledge Graph

* [draft-mackey-nmop-kg-for-netops](https://datatracker.ietf.org/doc/draft-mackey-nmop-kg-for-netops): Knowledge Graph Framework for Network Operations
* [draft-cui-nmop-agent-sketch-com](https://datatracker.ietf.org/doc/draft-cui-nmop-agent-sketch-com/):Operational Requirements for Network State Exchange in Agent-Assisted Network Operations

### AI Inference API and Routing

* [draft-chen-nmrg-multi-provider-inference-api](https://datatracker.ietf.org/doc/draft-chen-nmrg-multi-provider-inference-api): Multi-Provider Extensions for Agentic AI
   Inference APIs
* [draft-chen-nmrg-semantic-inference-routing](https://datatracker.ietf.org/doc/draft-chen-nmrg-semantic-inference-routing/): Semantic Inference Routing Protocol (SIRP)

#### Research Topics

* [draft-irtf-nmrg-ai-challenges](https://datatracker.ietf.org/doc/draft-irtf-nmrg-ai-challenges): Research Challenges in Coupling Artificial Intelligence and Network Management
* [draft-irtf-nmrg-ai-deploy](https://datatracker.ietf.org/doc/draft-irtf-nmrg-ai-deploy): Considerations of network/system for AI services
* [draft-irtf-nmrg-ibn-usecases](https://datatracker.ietf.org/doc/draft-irtf-nmrg-ibn-usecases): Use Cases and Practices for Intent-Based Networking
* [draft-cxxx-nmrg-ai4ibn](https://datatracker.ietf.org/doc/draft-cxxx-nmrg-ai4ibn/):Agentic AI for Intent-Based Networking
* [draft-janz-nmrg-inter-agent-conflict-resolution](https://datatracker.ietf.org/doc/draft-janz-nmrg-inter-agent-conflict-resolution): Sources of Inter-Agent Conflicts
   and Approaches to Conflict Resolution in  Network Management
* [draft-janz-nmrg-naas-agentic-negotiation](https://datatracker.ietf.org/doc/draft-janz-nmrg-naas-agentic-negotiation): Dynamic Network-as-a-Service Life-Cycle Automation Using End-to-End Agent Negotiation
* [draft-janz-nmrg-ontology-reconciliation](https://datatracker.ietf.org/doc/draft-janz-nmrg-ontology-reconciliation):  Describes a possible direction for inter-system
* [draft-wmz-nmrg-agent-ndt-arch](https://datatracker.ietf.org/doc/draft-wmz-nmrg-agent-ndt-arch): Network Digital Twin and Agentic AI-based Architecture for AI-driven Network Operations
* [draft-hong-nmrg-agenticai-ps](https://datatracker.ietf.org/doc/draft-hong-nmrg-agenticai-ps): Motivations and Problem Statement of Agentic AI for network management
* [draft-jadoon-nmrg-agentic-ai-autonomous-networks](https://datatracker.ietf.org/doc/draft-jadoon-nmrg-agentic-ai-autonomous-networks): Agentic AI Architectural Principles for Autonomous Computer Networks
* [draft-april-cmie-research-problem](https://datatracker.ietf.org/doc/draft-april-cmie-research-problem): Constrained Manifold Inference Engine (CMIE): A Research Problem for Deterministic AI-Network Resilience
* [draft-pedro-nmrg-ai-framework](https://datatracker.ietf.org/doc/draft-pedro-nmrg-ai-framework): Artificial Intelligence Framework for Network Management
* [draft-irtf-nmrg-llm-nm](https://datatracker.ietf.org/doc/draft-irtf-nmrg-llm-nm): A Framework for LLM-Assisted Network Management with Human-in-the-Loop
* [draft-xu-nmrg-idp-framework](https://datatracker.ietf.org/doc/draft-xu-nmrg-idp-framework): Intelligent Data Plane (IDP): Framework and Protocol Considerations
* [draft-feng-nmrg-ain-architecture](https://datatracker.ietf.org/doc/draft-feng-nmrg-ain-architecture): Agentic Intent Network (AIN) Architecture
* [draft-feng-nmrg-ain-deployment](https://datatracker.ietf.org/doc/draft-feng-nmrg-ain-deployment): Agentic Intent Network (AIN): Applicability and Deployment Scenarios
* [draft-janz-nmrg-adhoc-semantic-reconciliation](https://datatracker.ietf.org/doc/draft-janz-nmrg-adhoc-semantic-reconciliation/):Portable Semantic Models and Ad Hoc
  Reconciliation by Cognitive Agents in Network Management
* [draft-cgfabk-nmrg-ibn-generative-ai](https://datatracker.ietf.org/doc/draft-cgfabk-nmrg-ibn-generative-ai): Generative AI for Intent-Based Networking
* [draft-bernardos-nmrg-agentic-network-optimization](https://datatracker.ietf.org/doc/draft-bernardos-nmrg-agentic-network-optimization): Solutions for enabling agentic sensing with network optimization
* [draft-yan-nmrg-cross-domain-agent-architecture](https://datatracker.ietf.org/doc/draft-yan-nmrg-cross-domain-agent-architecture/):Cross-Domain Network Agent Architecture for Autonomous Operations
* [draft-zhao-nmrg-ai-agent-for-ndt](https://datatracker.ietf.org/doc/draft-zhao-nmrg-ai-agent-for-ndt): AI Agent Architecture for Network Digital Twin

### LLM/AI Benchmarking (OPS)

#### AI for Networking
##### Terminology

 * [draft-gaikwad-llm-benchmarking-terminology](https://datatracker.ietf.org/doc/draft-gaikwad-llm-benchmarking-terminology/)

##### Methodology

  * [draft-gaikwad-llm-benchmarking-methodology](https://datatracker.ietf.org/doc/draft-gaikwad-llm-benchmarking-methodology/)
  * [draft-contreras-bpm-ai-agent-benchmarking](https://datatracker.ietf.org/doc/draft-contreras-bpm-ai-agent-benchmarking/)
  * [draft-hcf-bpm-agent-security-benchmark-terminology](https://datatracker.ietf.org/doc/draft-hcf-bpm-agent-security-benchmark-terminology/)
  * [draft-hcf-bpm-agent-security-benchmark-profiles](https://datatracker.ietf.org/doc/draft-hcf-bpm-agent-security-benchmark-profiles/)
  * [draft-khandelwal-bpm-agent-memory-integrity](https://datatracker.ietf.org/doc/draft-khandelwal-bpm-agent-memory-integrity/)

##### Profiles: SUT boundary definitions for model engines, AI firewall, AI gateways, etc.

  * [draft-gaikwad-llm-benchmarking-profiles](https://datatracker.ietf.org/doc/draft-gaikwad-llm-benchmarking-profiles/)
  * [draft-mondal-llm-serving-workload-profiles](https://datatracker.ietf.org/doc/draft-mondal-llm-serving-workload-profiles/)

#### Network for AI
##### Terminology

 * [draft-calabria-bmwg-ai-fabric-terminology/](https://datatracker.ietf.org/doc/draft-calabria-bmwg-ai-fabric-terminology/)
     
##### Methodology

  * [draft-calabria-bmwg-ai-fabric-training-bench/](https://datatracker.ietf.org/doc/draft-calabria-bmwg-ai-fabric-training-bench/)
  * [draft-calabria-bmwg-ai-fabric-inference-bench/](https://datatracker.ietf.org/doc/draft-calabria-bmwg-ai-fabric-inference-bench/)
  * [draft-cui-nmrg-auto-test](https://datatracker.ietf.org/doc/draft-cui-nmop-auto-test): Framework and Automation Levels for AI-Assisted Network Protocol Testing

### Discovery & Naming (Discussion in DAWN WG)

* Detailed [list](https://github.com/danielkinguk/discovery/blob/main/solutions-list.md)

### Transport

* [draft-mpsb-agntcy-messaging](https://datatracker.ietf.org/doc/draft-mpsb-agntcy-messaging): An Overview of Messaging Systems and Their Applicability to Agentic AI
* [draft-liu-agent-protocol-over-moq](https://datatracker.ietf.org/doc/draft-liu-agent-protocol-over-moq): Agent Protocol over MoQ
* [draft-nandakumar-ai-agent-moq-transport](https://datatracker.ietf.org/doc/draft-nandakumar-ai-agent-moq-transport): MoQ Transport for Agent Protocols
* [draft-jennings-ai-mcp-over-moq](https://datatracker.ietf.org/doc/draft-jennings-ai-mcp-over-moq): Model Context Protocol and Agent Skills over Media over QUIC Transport
* [draft-wang-lisp-ai-agent](https://datatracker.ietf.org/doc/draft-wang-lisp-ai-agent): Using LISP as a Network Substrate for AI Agent Communication
* [draft-mpsb-agntcy-slim](https://datatracker.ietf.org/doc/draft-mpsb-agntcy-slim):Secure Low-Latency Interactive Messaging (SLIM)
* [draft-ietf-slim-use-cases](https://datatracker.ietf.org/doc/draft-ietf-slim-use-cases):SLIM Use Cases

### Security (including Authentication & Authorization)

* [draft-klrc-aiagent-auth](https://datatracker.ietf.org/doc/draft-klrc-aiagent-auth): AI Agent Authentication and Authorization
* [draft-mishra-oauth-agent-grants](https://datatracker.ietf.org/doc/draft-mishra-oauth-agent-grants): Delegated Agent Authorization Protocol (DAAP)
* [draft-song-oauth-ai-agent-collaborate-authz](https://datatracker.ietf.org/doc/draft-song-oauth-ai-agent-collaborate-authz): OAuth2.0 Extension for Multi-AI Agent Collaboration
* [draft-liu-agent-operation-authorization](https://datatracker.ietf.org/doc/draft-liu-agent-operation-authorization): Agent Operation Authorization
* [draft-chen-oauth-scope-agent-extensions](https://datatracker.ietf.org/doc/draft-chen-oauth-scope-agent-extensions): Structured and Constraint Extensions for OAuth Scopes
* [draft-barney-caam](https://datatracker.ietf.org/doc/draft-barney-caam): Contextual Agent Authorization Mesh (CAAM)
* [draft-sarischo-6gip-aiml-security-privacy](https://datatracker.ietf.org/doc/draft-sarischo-6gip-aiml-security-privacy): Security and Privacy Implications of 3GPP AI/ML Services for 6G
* [draft-birkholz-verifiable-agent-conversations](https://datatracker.ietf.org/doc/draft-birkholz-verifiable-agent-conversations): Verifiable Agent Conversation Records
* [draft-bondar-wca](https://datatracker.ietf.org/doc/draft-bondar-wca): Warrant Certificate Authorities (WCA): Auditable Data Provenance for AI-Agent Tool-Call Chains
* [draft-ni-wimse-ai-agent-identity](https://datatracker.ietf.org/doc/draft-ni-wimse-ai-agent-identity): WIMSE Applicability for AI Agents

### Agent Use of Delegation and Interaction Traceability (AUDIT)

* [draft-kuehlewind-audit-architecture](https://datatracker.ietf.org/doc/draft-kuehlewind-audit-architecture/): An Architecture for Auditing Agent Delegation and Interactions
* [draft-gruszka-audit-decision-receipts](https://datatracker.ietf.org/doc/draft-gruszka-audit-decision-receipts/):Decision Receipts for Approvals, Declined Actions and Executed Actions in Agent Audit Records
* [draft-oga-audit-witness-answer](https://datatracker.ietf.org/doc/draft-oga-audit-witness-answer/):Witness Answers: Signed Recomputation of a Published Record, Filed Beside It
* [draft-gilda-audit-restoration-evidence](https://datatracker.ietf.org/doc/draft-gilda-audit-restoration-evidence/):Restoration Evidence Records for AI Agent Incident Response
* [draft-gilda-audit-agent-audit-record](https://datatracker.ietf.org/doc/draft-gilda-audit-agent-audit-record/):An Audit Record Format for AI Agent Authorization Decisions
* [draft-cosme-audit-agent-traceability](https://datatracker.ietf.org/doc/draft-cosme-audit-agent-traceability/):Delegation and Interaction Traceability for AI Agents: An Attestation and Registry Evidence Model
* [draft-liu-audit-enforcement-points](https://datatracker.ietf.org/doc/draft-liu-audit-enforcement-points/):Enforcement Points for Agents
* [draft-baek-audit-absence-claims](https://datatracker.ietf.org/doc/draft-baek-audit-absence-claims/):Interval Absence Claims in Agent Auditing: Problem Statement, Requirements, and Test Scenarios
* [draft-rampertab-audit-agent-authority-history](https://datatracker.ietf.org/doc/draft-rampertab-audit-agent-authority-history/):Replayable Authority Histories for Auditing Automated Agents
* [draft-zhang-audit-record-limits](https://datatracker.ietf.org/doc/draft-zhang-audit-record-limits/):What an Agent Audit Record Can and Cannot Establish
* [draft-sergeev-audit-task-requirements](https://datatracker.ietf.org/doc/draft-sergeev-audit-task-requirements/):Task-Relative Evidence Requirements for Agent Auditing
* [draft-bradleyb-audit-decision-records](https://datatracker.ietf.org/doc/draft-bradleyb-audit-decision-records/):Signed Decision Records for Agent Authorization: Disclosures, Entry Emission, and Ordering Evidence

### Observability, Intervention, and Control (ICON)

* [draft-wnd-opsawg-icon-ps](https://datatracker.ietf.org/doc/draft-wnd-opsawg-icon-ps/): Problem Statement for Observability, Intervention and Control (I&C) in Multi-Agent Autonomous Networks
* [draft-mcw-opsawg-icon-requirements](https://datatracker.ietf.org/doc/draft-mcw-opsawg-icon-requirements/)): Architecture and Requirements for Observability, Control and Intervention of Network Management Agents
* [draft-pei-opsawg-agentops-observability](https://datatracker.ietf.org/doc/draft-pei-opsawg-agentops-observability/): AgentOps Observability for Failure Detection and Attribution
* [draft-schrock-kintzele-grid-curtailment](https://datatracker.ietf.org/doc/draft-schrock-kintzele-grid-curtailment/): GRACE: Evidence-Bound Grid Curtailment Admission, Observation, and Single-Use Settlement
* [draft-c4tz-marc](https://datatracker.ietf.org/doc/draft-c4tz-marc/): MARC: A Control and Uncertainty Disclosure Profile for Generative Models and Agents
* [draft-sato-soos-hem](https://datatracker.ietf.org/doc/draft-sato-soos-hem): The Human Escalation Mechanism (HEM) for Agentic AI Systems
* [draft-sato-soos-pt](https://datatracker.ietf.org/doc/draft-sato-soos-pt): Progressive Trust (PT) for Agentic AI Governance Systems
* [draft-sato-soos-mad](https://datatracker.ietf.org/doc/draft-sato-soos-mad/): Multi-Agent Delegation in Sovereign Object Systems
* [draft-sato-soos-cap-rrs](https://datatracker.ietf.org/doc/draft-sato-soos-cap-rrs/): Constitutional AI Protocol -- Regulation Record Specification (CAP-RRS)
* [draft-sato-soos-cap](https://datatracker.ietf.org/doc/draft-sato-soos-cap/):  The Constitutional AI Protocol (CAP) for Agentic AI Systems
* [draft-sato-soos-faip](https://datatracker.ietf.org/doc/draft-sato-soos-faip/): The Federated Agent Intelligence Protocol (FAIP) for Agentic AI Systems
* [draft-sato-soos-aep](https://datatracker.ietf.org/doc/draft-sato-soos-aep/): The Agent Execution Protocol (AEP) for Agentic AI Systems
* [draft-sato-soos-gar](https://datatracker.ietf.org/doc/draft-sato-soos-gar/): The Governance Audit Record (GAR) for Agentic AI Systems
* [draft-sato-soos-mjwt](https://datatracker.ietf.org/doc/draft-sato-soos-mjwt/) The Mandate JWT (MJWT) for Agentic AI Systems
* [draft-sato-soos-sov](https://datatracker.ietf.org/doc/draft-sato-soos-sov/):  The Sovereign Object (SOV) for Agentic AI Systems
* [draft-sato-soos-idp](https://datatracker.ietf.org/doc/draft-sato-soos-idp/): The Intent Declaration Primitive (IDP) for Agentic AI Systems
* [draft-okutomi-agent-human-interaction](https://datatracker.ietf.org/doc/draft-okutomi-agent-human-interaction/): An Agent-Human Interaction Overlay for Task Protocols

### Inter-Agent Communication (Discussion in AgentProto WG)

* [draft-hw-protocol-agent](https://datatracker.ietf.org/doc/draft-hw-protocol-agent): AI Agent Protocols for Multi-modality
* [draft-yao-catalist-problem-space-analysis](https://datatracker.ietf.org/doc/draft-yao-catalist-problem-space-analysis): Problem Space Analysis of AI Agent Protocols in IETF
* [draft-yc-ipv6-for-ioa](https://datatracker.ietf.org/doc/draft-yc-ipv6-for-ioa): Capabilities and Future Requirements of IPv6 for the Internet of Agents (IoA)
* [draft-cowles-aocl](https://datatracker.ietf.org/doc/draft-cowles-aocl): Agent Orchestration Control Layers (AOCL) Protocol
* [draft-cowles-aee](https://datatracker.ietf.org/doc/draft-cowles-aee): Agent Envelope Exchange (AEE): A Minimal JSON Envelope Format for Inter-Agent Communication
* [draft-ni-a2a-ai-agent-security-requirements](https://datatracker.ietf.org/doc/draft-ni-a2a-ai-agent-security-requirements): Security Requirements for AI Agents
* [draft-li-dmsc-macp](https://datatracker.ietf.org/doc/draft-li-dmsc-macp): Multi-agent Collaboration Protocol Suite
* [draft-zhang-dmsc-ioa-semantic-interaction](https://datatracker.ietf.org/doc/draft-zhang-dmsc-ioa-semantic-interaction): Ontology-based Semantic Interaction for Internet of Agents
* [draft-nennemann-wimse-ect](https://datatracker.ietf.org/doc/draft-nennemann-wimse-ect): Execution Context Tokens for Distributed Agentic Workflows
* [draft-song-dmsc-problem-statement](https://datatracker.ietf.org/doc/draft-song-dmsc-problem-statement): Problem Statement and Requirements for Dynamic Multi-agent Secured Collaboration (DMSC)
* [draft-scrm-aiproto-usecases](https://datatracker.ietf.org/doc/draft-scrm-aiproto-usecases): Agentic AI Use Cases

### Networking for AI / AIDC

* [draft-filsfils-srv6ops-srv6-ai-backend](https://datatracker.ietf.org/doc/draft-filsfils-srv6ops-srv6-ai-backend/): SRv6 for Deterministic Path Placement in AI Backends
* [draft-hu-rtgwg-cbfc-rsvp](https://datatracker.ietf.org/doc/draft-hu-rtgwg-cbfc-rsvp): Credit-based Flow Control Based on RSVP for RDMA transmission in WAN
* [draft-hcl-rtgwg-ai-network-problem](https://datatracker.ietf.org/doc/draft-hcl-rtgwg-ai-network-problem): Gap Analysis, Problem Statement, and Requirements in AI Networks
* [draft-hcl-rtgwg-osf-framework](https://datatracker.ietf.org/doc/draft-hcl-rtgwg-osf-framework): An OSF Framework for Artificial Intelligence (AI) Network
* [draft-cheng-rtgwg-ai-network-reliability-problem](https://datatracker.ietf.org/doc/draft-cheng-rtgwg-ai-network-reliability-problem): Reliability in AI Networks Gap Analysis, Problem Statement, and Requirements
* [draft-li-rtgwg-distributed-lossless-framework](https://datatracker.ietf.org/doc/draft-li-rtgwg-distributed-lossless-framework): Framework of Distributed AIDC Network
* [draft-du-catalist-routing-considerations](https://datatracker.ietf.org/doc/draft-du-catalist-routing-considerations): Routing Considerations in Agentic Network

### Misc

* [draft-dunbar-agent-attachment](https://datatracker.ietf.org/doc/draft-dunbar-agent-attachment): Agent Attachment Protocol
* [draft-chuyi-nmrg-agentic-network-inference](https://datatracker.ietf.org/doc/draft-chuyi-nmrg-agentic-network-inference): Agentic Network Architecture and Protocol for Supporting Agent Interconnection
  Communication and Multi-level Inference
* [draft-verma-dmsc-nlip-notes](https://datatracker.ietf.org/doc/draft-verma-dmsc-nlip-notes/): Use of Natural Language for Agent Communication
* [draft-prabhu-nmrg-prompt-schema-llm](https://datatracker.ietf.org/doc/draft-prabhu-nmrg-prompt-schema-llm/): Framework for Normalizing Multi-Vendor Network Inputs for LLM-Assisted Network Management

## AI-related slots in OPS WGs

### IETF 127 (OPS)

| OPS WGs | Time | AI Topics | Relevant I-Ds|
|---|---|---|---|
|BPM|16:30 - 18:30 Tuesday Session IV|Agent Benchmarking|draft-contreras-bpm-ai-agent-benchmarking|
|BPM|11:30 - 12:30 Wednesday Session II|NET4AI Introduction|N/A|
|NMOP|16:30 - 17:30	Wednesday Session IV|NMA NTI|draft-zhao-nmop-nma-nti-yang|
|NET4AI|16:30 - 18:30	Monday Session IV|Agent Workload|draft-raskar-net4ai-agent-portability|
|NMRG|11:00-12:30 Tuesday Session II|Semantic Models and Ad Hoc Reconciliation|draft-janz-nmrg-adhoc-semantic-reconciliation|

### IETF 126 (OPS)

| OPS WGs | Time | AI Topics | Relevant I-Ds|
|---|---|---|---|
|SRv6OPS|11:30-12:30 Tuesday Session II| Network for AI: SRv6 in AI Backend|draft-filsfils-srv6ops-srv6-ai-backend|
|ANIMA|16:30-18:00 Tuesday Session IV| AI-powered Autonomic Service Agent AI Agent for Endpoint Device|draft-eckert-anima-ai4an draft-han-anima-gap-analysis-ai-asa draft-shang-agent-network-admission draft-shang-campus-agent-scope-down|
|IPPM/BMWG|11:30-12:30 Wednesday Sesion II|AI for Network Benchmarking|draft-calabria-bmwg-ai-fabric-terminology, draft-calabria-bmwg-ai-fabric-training-bench, draft-calabria-bmwg-ai-fabric-inference-bench|
|NMOP|11:30-12:30 Thursday Session II |Intent interface for Network Management Agent Ontology/Knowledge Graph for Agent assisted workflow|draft-zhao-nmop-network-management-agent draft-wu-nmop-nma-nti-problem-statement draft-zhao-nmop-nma-a2u-yang draft-cui-nmop-agent-sketch-com draft-nmop-cui-nkg-gateway|

## Side Meetings

### IETF-127 (OPS)

| Time | Side meeting | Location | Relevant I-Ds|
|---|---|---|---|
|Monday 12:30–13:30|Agentic AI update from ITU-T Focus Group TIDA and Study Group 17|Continental 7|https://github.com/FG-TIDA|
|Monday 17:30–19:00|Verified Agent-to-Agent Access Agreements Instead of Hand-Built Connectors|Continental 7|draft-hamlett-selo|
|Tuesday 16:30–17:30|MCP/A2A for AIOPS|Continental 7|MCP/A2A protocols between network control and network devices|
|Tuesday 18:45–19:45|Agent Passports and Delegation Receipts|Plaza A|draft-le-agent-passport|
|Wednesday 10:30–12:00|An Agentic AI Framework for the Management of Networks, Security, and AI Services|Continental 7|N/A|
|Thursday 08:00–09:00|ICON Follow-up Side Meeting|Continental 7|N/A|
|Thusday 09:15–10:15|Rules as Code for AI Agents: Rules Agents Can Follow and Prove|Continental 7|draft-sato-soos-he|
|Thursday 15:30–16:30|Applicability of Agentic AI Protocols to 6G Systems|Plaza A|N/A|
|Thursday 18:30-19:30|Discussion on AI/Agentic Work in NMRG|PlazaA|N/A|
|Thursday 19:00–20:00|AI DEVOPS IETF 127 Side-Meeting Proposal|Continental 7|N/A|

### IETF-126 (OPS)

| Time | Side meeting | Location | Relevant I-Ds|
|---|---|---|---|
|Monday 14:45~15:45|Agent Authorization (Agent Security)|Park Suite 4|N/A|
|Monday 18:00~19:00|Remote Attestation Challenges for AI Agent (Agent Security)|Grand Klimt Hall3|N/A|
|Tuesday 15:00~16:00|Agentic AI Research Group|Park Suite 4|N/A|
|Wednesday 8:00~9:30|Agent Observability, Intervention and Control|Park Suite 4|draft-wnd-opsawg-icon-ps draft-mcw-opsawg-icon-requirements|
|Wednesday 14:45~15:45|AI Consumable Data model|Park Suite 4|draft-mw-nmop-yang-ai-challenges|
|Thursday 16:15~17:45|Agent Operation|Park Suite 4|N/A|
|Thursday 17:00~19:00|AAuth (Agent Security)|Grand Klimt Hall3|N/A|
|Friday 8:00~10:00|AIOPS Scope and Charter Discussion|Park Suite4|N/A|

## Hackathons

### IETF-127 (OPS)

| Project Name | Goal and Scope | Relevant I-Ds| Github Repo|
|---|---|---|---|
|**ICON: AI Agent observability for Benchmarking and AI Guardrail Protection In network management operations**| Goal: Extend agent observability with runtime metrics and a common execution trajectory representation for failure diagnosis. Develop Control & Enforcement Plane on exact-action authorization for network agents|draft-wnd-opsawg-icon-ps,draft-mcw-opsawg-icon-requirements,draft-contreras-bpm-ai-agent-benchmarking,draft-pei-opsawg-agentops-observability|https://github.com/billwuqin/Agent-Observability-Intervention-Control/tree/main/Hackathon/IETF%20127|
|**Agent memory integrity: does your agent's memory store notice tampering**|Goal:Measure the stores participants bring. Write the one adapter class a new store needs. Compare detection points: read path versus later audit|draft-khandelwal-bmwg-agent-memory-integrity|https://github.com/tech4biz-yasha/agent-memory-integrity|
|**AINETOPS — Network-Management Agent Interoperability**|Goal:Using A2A for task exchanges and evaluating MCP or a platform API for data access,test skill-interface discovery, input/output validation, and exchange of results with supporting evidence||https://github.com/agentic-network-management/agent-schema-interfaces|
|**Agentic AI Project for Network, Security, and AI Service Management**|Goal: Using A2A and MCP to support policy enforcement, continuous monitoring, and reporting of execution results, enabling users to manage network, security, and AI services through coordinated AI agents|draft-jeong-nmrg-agentic-ai-framework||
|**Verifiable AI Agent Execution Receipts**|Goal：defines a verifiable receipt for AI agent executions: a tamper-evident record of what ran, what it touched, and what came out, with canonical JSON serialization and a conformance test-vector suite|draft-zambo-aer1|https://gitlab.com/rambozambodotdev/zambo,https://rambozambodotdev.gitlab.io/aer1-hub/try/|

### IETF-126 (OPS)

| Project Name | Goal and Scope | Relevant I-Ds| Github Repo|
|---|---|---|---|
|**AI-based Network Management Agent (NMA)** Announcement: [NMOP] IETF 126 Hackathon - AI based Network Management Agent (NMA) Links: [NMOP archive message](https://mailarchive.ietf.org/arch/msg/nmop/sft5m2slKjzMtdcT59xMCB1ZhE8/) |Scope: Team plans to build concrete NMA agent demos for network domains such as OTN and SPN, and to explore standardisation of northbound interfaces to operator OSS/BSS systems. Expected output: A live demo of a single NMA agent integrating with SDN controllers for intent-based closed-loop automation.| [Draft: draft-zhao-nmop-network-management-agent](https://datatracker.ietf.org/doc/draft-zhao-nmop-network-management-agent/),| [Hackathon repo notes](https://github.com/xingzhao92/draft-zhao-nmop-network-management-agent/ietf126-hackathon)|
|**Security for Agent Communication**|Goal:Test security tools and agent skills focused on three key areas: intent source validation, agent and tool identity, and heterogeneous credentials verification.|||
|**Security Evaluation Benchmark for AI Agents**|Goal: A security evaluation benchmark for AI agents * Evaluating dimensions like algorithms, data, execution, third-party components, and evolution. Key metrics include adversarial, privacy, and jailbreak defenses, as well as plugin, skill and autonomous iteration security. * Using static and dynamic testing, the framework assesses agents before, during, and after deployment. By scoring these metrics, it quantitatively evaluates the security posture, enabling direct capability comparisons and security grading across agents.|[Draft:draft-han-bmwg-agent-security-benchmark](https://datatracker.ietf.org/doc/draft-han-bmwg-agent-security-benchmark/)||
|**AI Agent observability for network management operations**| Goal: AI Agent observability for network management operations * AI agent observability framework for network diagnosis AI agent Capture Operational metrics Key Applications: Agent Benchmarking, Agent Intervention Control|draft-wnd-opsawg-icon-ps,draft-mcw-opsawg-icon-requirements,draft-contreras-bmwg-ai-agent-benchmarking||

### IETF-125 (OPS)

* [Agent Communication Framework for Network AIOps](https://wiki.ietf.org/en/meeting/125/hackathon#agent-communication-framework-for-network-aiops)
* [LLM Driven Automated Network Protocol Testing](https://wiki.ietf.org/en/meeting/125/hackathon#llm-driven-automated-network-protocol-testing)
* [E2E SRv6 for AI service access with quality and security assurance](https://wiki.ietf.org/en/meeting/125/hackathon#e2e-srv6-for-ai-service-access-with-quality-and-security-assurance)
* [Knowledge Graph Enhanced Network Management](https://wiki.ietf.org/en/meeting/125/hackathon#knowledge-graph-enhanced-network-management)
* [Enhancing LLMs for Network Traffic Analysis (TrafficLLM)](https://wiki.ietf.org/en/meeting/125/hackathon#enhancing-llms-for-network-traffic-analysis-trafficllm)
* [Task Discovery in AI Network](https://wiki.ietf.org/en/meeting/125/hackathon#task-discovery-in-ai-network)

## Incoming IETF Liaison Statements

| Time | WG | Subject | Link | Attachment |
|---|---|---|---|---|
| 2026-05-21 | ITU-T FG-AINN to OPSAWG | For information** Subject: New Liaison Statement on completion of the FG-AINN WG1 draft deliverable, "Technical Specification - Vocabulary for Artificial Intelligence Native for Telecommunication Networks". Summary: ITU-T FG-AINN notified OPSAWG that WG1 completed draft deliverable output FG-AINN-O-023 at the seventh FG virtual meeting (5-7 May 2026). The deliverable defines common AI-native telecom terminology and is aligned with FG-AINN-O-024 (concepts, characteristics, and definitions). Release of the final version is planned for 30 November 2026.| Links: [IETF mail archive message](https://mailarchive.ietf.org/arch/msg/opsawg/I9GIEkenPKNOW8xJZloI7q5Kvj8/), [Datatracker liaison page](https://datatracker.ietf.org/liaison/2159/) |Attachments: [Standardization Gap Analysis of the FG-AINN](https://www.ietf.org/lib/dt/documents/LIAISON/liaison-2026-05-21-itu-t-opsawg-ls-on-completion-of-the-fg-ainn-wg1-draft-deliverable-technical-specification-vocabulary-for-artificial-intellige-attachment-1.docx), [Technical Specification - Vocabulary for Artificial Intelligence Native Telecommunication Networks (May 2026)](https://www.ietf.org/lib/dt/documents/LIAISON/liaison-2026-05-21-itu-t-opsawg-ls-on-completion-of-the-fg-ainn-wg1-draft-deliverable-technical-specification-vocabulary-for-artificial-intellige-attachment-2.docx) |
|2026-08-14|ITU-T FG-AINN to OPSAWG|LS on revised FG-AINN Draft Deliverables| Links: [IETF mail archive message](https://mailarchive.ietf.org/arch/msg/opsawg/NciZAnTCmLRLlIXmQ4DAk700QwA/), [Datatracker liaison page](https://datatracker.ietf.org/liaison/2277/) |Attachments: [FG-AINN-o-034](https://www.ietf.org/lib/dt/documents/LIAISON/liaison-2026-08-14-itu-t-ops-opsawg-ls-on-revised-fg-ainn-draft-deliverables-attachment-1.pdf),[FA-AINN-O-033](https://www.ietf.org/lib/dt/documents/LIAISON/liaison-2026-08-14-itu-t-ops-opsawg-ls-on-revised-fg-ainn-draft-deliverables-attachment-2.pdf),[FG-AINN-o-032](https://www.ietf.org/lib/dt/documents/LIAISON/liaison-2026-08-14-itu-t-ops-opsawg-ls-on-revised-fg-ainn-draft-deliverables-attachment-3.pdf),[FG-AINN-o-031](https://www.ietf.org/lib/dt/documents/LIAISON/liaison-2026-08-14-itu-t-ops-opsawg-ls-on-revised-fg-ainn-draft-deliverables-attachment-4.pdf)|


## Outgoing IETF Liaison Statements

| Time | WG | Subject | Link | Attachment |
|---|---|---|---|---|
|2026-11-06|IETF BPM  to 3GPP-TSG-SA-WG2, 3GPP-TSG-SA-WG5|LS on new Benchmarking & Performance Measurements Working Group (BPM)|Links:[IETF mail archive message](https://mailarchive.ietf.org/arch/msg/bpm/7dyOMZfoa3qwWDZr2BKPhnmh_c4/),[Dataracker liaison page](https://datatracker.ietf.org/liaison/2298/)|Attachments:[LS on new Benchmarking & Performance Measurements Working Group (BPM)](https://www.ietf.org/lib/dt/documents/LIAISON/liaison-2026-11-06-bpm-3gpp-tsg-sa-wg2-3gpp-tsg-sa-wg5-ls-on-new-benchmarking-performance-measurements-working-group-bpm-attachment-1.pdf)|
|2026-11-06|IETF BPM  to BBF|LS on new Benchmarking & Performance Measurements Working Group (BPM)|Links:[IETF mail archive message](https://mailarchive.ietf.org/arch/msg/bpm/gvJTu993j6Yqsi30GB7zVzQzm-s/),[Dataracker liaison page](https://datatracker.ietf.org/liaison/2293/)|Attachments: None|
|2026-11-06|IETF BPM  to ITU-T-SG-12|LS on new Benchmarking & Performance Measurements Working Group (BPM)|Links:[IETF mail archive message](https://mailarchive.ietf.org/arch/msg/bpm/v9ffRHhJvNBBJxmEJjFwgP6wzM4/),[Dataracker liaison page](https://datatracker.ietf.org/liaison/2296/)|Attachments: None|
|2026-11-06|IETF BPM  to ITU-T-SG-11, ITU-T-SG-13, ITU-T-SG-15|LS on new Benchmarking & Performance Measurements Working Group (BPM)|Links:[IETF mail archive message](https://mailarchive.ietf.org/arch/msg/bpm/v9ffRHhJvNBBJxmEJjFwgP6wzM4/),[Dataracker liaison page](https://datatracker.ietf.org/liaison/2294/)|Attachments:None|
|2026-11-06|IETF BPM  to 	ETSI|LS on new Benchmarking & Performance Measurements Working Group (BPM)|Links:[IETF mail archive message](https://mailarchive.ietf.org/arch/msg/bpm/Lhht2fJb95FvgNcGfU8hKEkBsjE/),[Dataracker liaison page](https://datatracker.ietf.org/liaison/2292/)|Attachments:None|
|	2026-10-23|IETF ONSEN  to 3GPP-TSG-CT-WG4, 3GPP-TSG-SA-WG2, 3GPP-TSG-SA-WG5|LS on new Operationalizing Network & SErvice abstractioNs Working Group (ONSEN)|Links:[IETF mail archive message](https://mailarchive.ietf.org/arch/msg/onsen/N8IrK5LGWD5VNk0CUYBCF6OAFk0/),[Dataracker liaison page](https://datatracker.ietf.org/liaison/2290/)|Attachments:[LS on new Operationalizing Network & SErvice abstractioNs Working Group](https://www.ietf.org/lib/dt/documents/LIAISON/liaison-2026-10-23-onsen-3gpp-tsg-sa-wg2-3gpp-tsg-ct-wg4-3gpp-tsg-sa-wg5-ls-on-new-operationalizing-network-service-abstractions-working-group-onsen-attachment-1.pdf)|
|	2026-10-23|IETF BMWG  to IEEE-802-1|New Working Group on Benchmarking & Performance Measurements (BPM)|Links:[IETF mail archive message](https://mailarchive.ietf.org/arch/msg/bmwg/GMl7_2A04dQtaRV2aope43QqWp4/),[Dataracker liaison page](https://datatracker.ietf.org/liaison/2295/)|Attachments: None|

## AI-related Mailing Lists

* [ainetops](https://mailman3.ietf.org/mailman3/lists/ainetops.ietf.org/)
* [dawn](https://mailman3.ietf.org/mailman3/lists/dawn.ietf.org/)
* [agent2agent](https://mailman3.ietf.org/mailman3/lists/agent2agent.ietf.org/)
* [ai-control](https://mailman3.ietf.org/mailman3/lists/ai-control.ietf.org/)
* [aidc](https://mailman3.ietf.org/mailman3/lists/aidc.ietf.org/)
* [pidloc](https://mailman3.ietf.org/mailman3/lists/pidloc.ietf.org/)
* [Multicast for AI](https://mailarchive.ietf.org/arch/browse/mcast4ai/)

## Further AINETOPS Reading

* [Building the networks that build AI](https://storage.googleapis.com/site-media-prod/meetings/NANOG96/5627/20260202_Conrad_From_Datacenter_To_v1.pdf): From Datacenter to AI Center
* [Beyond the Chip](https://storage.googleapis.com/site-media-prod/meetings/NANOG96/5612/20260202_Conrades_Keynote_Beyond_The_v1.pdf)
