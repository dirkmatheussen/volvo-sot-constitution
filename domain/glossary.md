# Glossary — Volvo SO&T

This glossary defines **cross-domain terminology** used across all ESOS specifications
and agent prompts. Volvo SO&T-specific terms are listed in the
`## Domain Terms — Volvo SO&T` section appended at the end.

Every specification under this constitution SHOULD use terms from this glossary
exactly. Inconsistent or undefined terminology is flagged as **ADVISORY** by the
ANALYST specialist.

---

## General Terms

| Term                  | Abbreviation | Definition                                                                                              |
| --------------------- | ------------ | ------------------------------------------------------------------------------------------------------- |
| Specification         | Spec         | A structured description of a feature or change, written for review before implementation.              |
| Constitution          | —            | The governance document that tells ESOS how to validate specifications under a given workspace.        |
| Workspace             | —            | The unit ESOS attaches a constitution to; typically corresponds to a product or product area.          |
| Functional Requirement| FR           | A numbered, normative, independently testable requirement (FR-001, FR-002, …) in a specification.      |
| Success Criterion     | SC           | A numbered, measurable, technology-agnostic outcome (SC-001, SC-002, …) in a specification.            |
| Acceptance Scenario   | AC           | A Given/When/Then scenario describing expected observable behaviour, owned by a user story.            |
| User Story            | —            | A short statement of user-visible value, scoped to a single actor and outcome.                         |
| Use Case              | UC           | A higher-level description of a recurring user-system interaction; specifications cite UC-xxx.         |
| Definition of Ready   | DOR          | The conditions a specification meets before implementation begins.                                     |
| Definition of Done    | DOD          | The conditions a feature meets before it is considered complete.                                       |
| Stakeholder           | —            | Anyone with an interest in the outcome of the change (business, ops, compliance, security, legal).     |

---

## Architecture & Integration Terms

| Term                          | Abbreviation | Definition                                                                                       |
| ----------------------------- | ------------ | ------------------------------------------------------------------------------------------------ |
| Application Programming Interface | API      | A service interface exposed for programmatic access.                                              |
| Domain Event                  | —            | An event scoped to a single product domain, used for internal choreography.                      |
| Integration Event             | —            | An event shared across domain boundaries or with external systems.                               |
| Canonical Data Model          | CDM          | An agreed schema for shared business objects.                                                    |
| Service-to-Service            | S2S          | Communication between backend services, typically authenticated via platform identity.           |
| Idempotency Key               | —            | A client-supplied identifier used to safely retry a mutating operation without double-effect.    |
| Optimistic Concurrency        | —            | A concurrency-control pattern using a version field to detect conflicting writes.                |
| Event Envelope                | —            | The common metadata wrapper for events (CloudEvents is a typical default).                       |
| Backwards Compatibility       | BC           | The property that a new version of an interface still works for existing clients.                |

---

## Security & Data Terms

| Term                                | Abbreviation | Definition                                                                                       |
| ----------------------------------- | ------------ | ------------------------------------------------------------------------------------------------ |
| Personally Identifiable Information | PII          | Data that can identify an individual, directly or in combination with other data.                |
| Protected Health Information        | PHI          | Health-related personal data subject to specialized regulation (e.g. HIPAA).                     |
| Data Subject                        | —            | The individual whose personal data is being processed (GDPR term).                               |
| Data Classification                 | —            | A label indicating data sensitivity (e.g. Public / Internal / Confidential / Restricted).        |
| Audit Log                           | —            | An immutable record of security-relevant events.                                                 |
| Segregation of Duties               | SoD          | Control requiring that a single principal cannot both initiate and approve a sensitive operation.|
| Multi-Tenancy                       | —            | A deployment where multiple distinct tenant organizations share infrastructure with isolation.   |
| Server-Side Request Forgery         | SSRF         | An attack where a server is induced to make outbound requests on the attacker's behalf.          |
| Trust Boundary                      | —            | A perimeter at which data crossing requires authentication, authorization, or validation.        |
| Threat Model                        | —            | A structured description of assets, threats, controls, and residual risk for a feature.          |

---

## Delivery & Operations Terms

| Term                                  | Abbreviation | Definition                                                                                       |
| ------------------------------------- | ------------ | ------------------------------------------------------------------------------------------------ |
| Pull Request                          | PR           | A proposed change submitted for review before merging.                                           |
| Continuous Integration                | CI           | Automated build and test on every commit / PR.                                                   |
| Continuous Delivery                   | CD           | Automated deployment to staging or production after CI passes.                                   |
| Static Application Security Testing   | SAST         | Automated scanning of source code for security issues.                                           |
| Dynamic Application Security Testing  | DAST         | Automated scanning of a running application for security issues.                                 |
| Software Composition Analysis         | SCA          | Automated scanning of dependencies for known vulnerabilities.                                    |
| Service Level Objective               | SLO          | A target for a service's reliability or performance metric.                                      |
| Service Level Agreement               | SLA          | A contractual commitment to one or more SLOs.                                                    |
| Recovery Time Objective               | RTO          | The maximum acceptable time to restore service after disruption.                                 |
| Recovery Point Objective              | RPO          | The maximum acceptable amount of data loss measured in time.                                     |
| Dead-Letter Queue                     | DLQ          | A holding queue for messages that cannot be processed after retries.                             |

---

## ESOS-Specific Terms

| Term                       | Abbreviation | Definition                                                                                                |
| -------------------------- | ------------ | --------------------------------------------------------------------------------------------------------- |
| Specialist Class           | —            | One of the five ESOS agent classes: BUSINESS / SECURITY / COMPLIANCE / IMPLEMENTATION / TEST verification.|
| Pipeline                   | —            | The ordered sequence of specialist steps a validation run executes (`constitution.md` §3).                 |
| Confidence Threshold       | —            | The minimum specialist confidence below which corrective paths trigger (`constitution.md` §4).             |
| Constitution Waiver        | —            | An explicit declaration that a specialist class is skipped, with recorded rationale (`constitution.md` §3.2 + §7). |
| Specification Binding      | —            | The snapshot of specifications captured at run start; the run validates against this binding.             |
| Trace Event                | —            | An immutable audit-trail entry (`constitution.md` §7).                                                     |
| Channel Parity             | —            | The property that MCP-initiated and UI-initiated runs produce identical outcomes for the same inputs.     |

---

## Domain Terms — Volvo SO&T

<!-- esos:domain-customization -->

These terms are drawn from the Volvo SO&T derivation brief's `KEY_DOMAIN_TERMS`.
Definitions are reproduced as supplied; duplicate abbreviations that denote
genuinely different systems (e.g. `VG` = Volvo Group / Vision Gate; `VSS` =
Vehicle Sub-Set System / Vehicle Sales System) are listed separately. Specifications
SHOULD use these terms exactly and spell out abbreviations on first use.

| Term | Abbreviation | Definition |
| ---- | ------------ | ---------- |
| Application for distribution | A4D | Application for distribution is a Global application to Plan-Manage-Steer vehicle distribution in MAS/DCL and PRD covering the Volvo Group and JVs. Purpose built with individual plans and follow-up on each vehicle. Focuses on Distribution process, but supports entire Order to Delivery |
| Assembly Instruction | AI | Assembly Instruction |
| Assembly Lowest Level | ALL | Assembly Lowest Level |
| Andon | Andon | Andon receives order info that is necessary to report the result of the tool controllers from MONA/MONS and COM. The tools then send the result from every task to Andon EP. This way, every task that is performed by electronic tools is checked. |
| Application Programming Interface | API | Application Programming Interface is a software interface providing services to external systems |
| The unique identifier for an advanced shipment notification | ASN | The unique identifier for an advanced shipment notification |
| Advanced Transport Logistics for Automative Supply | ATLAS | Advanced Transport Logistics for Automative Supply is the Main transport management solution for global Supply Chain Management within the External Inbound process |
| Body Building | BB | Body Building |
| The system Beredning is a manufacturing co-ordination system that collects KOLA and KAP changes and spread these structure changes to the material- and prognosis systems at the factories. | BEREDNING | The system Beredning is a manufacturing co-ordination system that collects KOLA and KAP changes and spread these structure changes to the material- and prognosis systems at the factories. System Beredning collects both TA-DCN and AS-DCN |
| Business Intelligence | BI | Business Intelligence |
| Body in white | BIW | Body in white |
| Bill of Material | BOM | Bill of Material is a list of materials of the different parts wich are needed to built a truck |
| Bill of Materials | BoM | Structured parts list for a vehicle assembly or sub-assembly. |
| Contract build | C-Builds | Contract build - project builds that are built in the plant. Last stage before P-build |
| Customer adaptation | CA | Customer adaptation - In this material referred to as a process |
| Completely Build Up | CBU | Completely Build Up |
| Completely Cancelled | CC | Completely Cancelled |
| Change of Due Date | CDD | Change of Due Date |
| Central Market Forecast | CEMAFOR | Central Market Forecast is a central market forecast tool for updating of production volumes for both complete vehicles and different executions. All forecasts are made per market and factory. The main users are the importers and the production and material departments |
| Change Initiation Gate | CIG | Change Initiation Gate (Part of IS-GDP) |
| Completely Knock Down | CKD | Completely Knock Down |
| Common Materials Database | CMD | Common Materials Database includes material data and technical reports. |
| A factory order system based on KOLA variants for registration, expansion, validation and planning | COS | A factory order system based on KOLA variants for registration, expansion, validation and planning (with help of OPT) of a vehicle order |
| Central Planning Office | CPO | Central Planning Office |
| Change Request | CR | Change Request |
| Concept Study Gate | CSG | Concept Study Gate |
| Deliver and develop customer loyalty | DCL | Deliver and develop customer loyalty (Volvo core process) |
| Design Change Notice | DCN | Design Change Notice |
| Delivery Just in Time | DELJIT | Delivery Just in Time |
| Manufacturing Lifecycle Management | DELMIA | Manufacturing Lifecycle Management (MLM) application |
| Development Gate | DG | Development Gate (part of IS-GDP) |
| The DIS System | DIS | Design Change Notice Information Systems - The DIS System (DCN Information System) is the main tool for performing activities within the GAP-process (Global Administrative Preparation). It is mainly used as a tool for managing DCNs in the production preparation work |
| Dealer Management System | DMS | Dealer Management System |
| Delivery Plan | DP | Delivery Plan |
| Delivery to Repurchase | DtR | Delivery to Repurchase |
| Delivery Unit | DU | Delivery Unit |
| DeVelop Product & Aftermarket Product Portfolio | DVP | DeVelop Product & Aftermarket Product Portfolio |
| Enterprise Architecture | EA | Enterprise Architecture |
| Execution Control System controls the actual execution within the production | ECS | Execution Control System controls the actual execution within the production |
| Displays assembly instructions prepared in preparation system and guides the operator through the assembly in a work cell. | ECS.AAS | Displays assembly instructions prepared in preparation system and guides the operator through the assembly in a work cell. It controls equipment connected to work instructions |
| A system that collect, uses and distributes status data from the assembly, mainly on work cell level. | ECS.ANDON | A system that collect, uses and distributes status data from the assembly, mainly on work cell level. ANDON supports the business with the Jidoka quality-control method pioneered by Toyota |
| System controlling the product through the line and communicates to several equipment and transportation systems. | ECS.CTRL | System controlling the product through the line and communicates to several equipment and transportation systems. Part of MES portfolio |
| Electronic Control Unit | ECU | Embedded controller in the vehicle; ECU parts are safety-related per ISO 26262. |
| Engineering Data Base. | EDB | Engineering Data Base. A web portal and data warehouse used within Volvo for engineering systems and data. It is also a storage and update of engineering component data |
| Electronic Data Interchange | EDI | Electronic Data Interchange is used extensively within the Volvo group and started in 1985. Today more than 15 000 000 documents are exchanged yearly between Volvo and their business partners. There are several EDI standards in use today and the most common are Odette, EDIFACT and AIAG (ANSI X.12). In North America, the ANSI X12 standard is primarily used, while in the rest of the world EDIFACT and Odette standards are in place |
| End Gate | EG | End Gate (Part of IS-GDP) |
| Emerging Markets | EM | Emerging Markets |
| Europe, Middle East and Africa | EMEA | Europe, Middle East and Africa |
| Enterprise Manufacturing System | EMS | Enterprise Manufacturing System |
| Typically referres to describing a complete process from beginning to end | End-to-end | Typically referres to describing a complete process from beginning to end |
| Enterprise Resource Planning | ERP | Enterprise Resource Planning |
| Embedded SoftWare | ESW | Embedded SoftWare |
| Estimated Time of Arrival | ETA | Estimated Time of Arrival |
| Factory Control History System. | FCHS | Factory Control History System. Handle factory steering and control history information |
| Factory Control System. | FCS | Factory Control System. Handle factory steering and control |
| Final Development Contract Decision | FDCG | Final Development Contract Decision |
| Future Factory Concept | FFC | Future Factory Concept |
| Factory Part Master. | FPM | Factory Part Master. Managing and distributing basic information about parts within GTO PRD |
| First Time Trough | FTT | First Time Trough |
| Follow up report | FUR | Follow up report |
| Global Document Library. | GDL | Global Document Library. Preview of documents via web user interface. Stores assembly reports. Message triggered printing. GDL on screen |
| Global Development Process | GDP | Global Development Process |
| Global Inbound Logistics Management system with core functionality MRP. | GILM | Global Inbound Logistics Management system with core functionality MRP. Supports Logistic engineering, Logistic Preparation, Business Control, Stocktaking and Material contol areas. Web based, global instance application |
| Global material handling systems includes MACS, NTRP & ICS. | GMHS | Global material handling systems includes MACS, NTRP & ICS. Part of GSM. |
| Global Manufacturing Logistics | GML | Global Manufacturing Logistics |
| Green OK | GOK | Green OK |
| Global Packaging Tool | GPT | Global Packaging Tool is a web based application which is developed to help packaging engineers in their daily work to handle packaging instructions. It is used to standardize instructions globally and communicating with suppliers |
| Global System Map | GSM | Global System Map |
| Global Trucks Operations | GTO | Global Trucks Operations |
| Group Truck Sales | GTS | Group Truck Sales |
| Global Trucks Technology | GTT | Global Trucks Technology |
| Graphical User Interface | GUI | Graphical User Interface |
| Human Machine Interface | HMI | Human Machine Interface |
| Human Resources | HR | Human Resources |
| Inspection Control System. | ICS | Inspection Control System. RTV parts handling. Part of GMHS. |
| Information System Global Development Process provides a common method to structure process and IS/IT projects in the Volvo Group from a business point of view. | IS-GDP | Information Systems Global Development Process. Information System Global Development Process provides a common method to structure process and IS/IT projects in the Volvo Group from a business point of view. It has a close commonality with the Global Development Process in order to enhance understanding and usage. |
| An international standard for developing an automated interface between enterprise and control systems | ISA-95 | An international standard for developing an automated interface between enterprise and control systems |
| Joint Venture | JV | Joint Venture |
| Kanban is a concept related to lean and just-in-time production. | Kanban | (Japanese) Kanban is a concept related to lean and just-in-time production. Kanban is a signaling system to trigger action, particularly in ordering replenishments of parts or other materials. |
| Customer Adaptation | KAP | Customer Adaptation (KundAnPassningar). KAP handle and document Customer Adaptation. KAP consist of two parts, Quotation of CA (RTO) and Product Documentation of CA (S-note). Number of users is approximately 1700. |
| KAX applications replace KOLA documentation for specific complex documentation areas with calculated values | KAX | KAX applications replace KOLA documentation for specific complex documentation areas with calculated values |
| Process in which individually separate but related items are grouped, packaged, and supplied together as one unit. | Kitting | Process in which individually separate but related items are grouped, packaged, and supplied together as one unit. |
| KOLA @ UD program | KLAUDIA | KOLA @ UD program |
| KOLA Logic Professional Program | KLPP | KOLA Logic Professional Program |
| Knock Down | KN | Knock Down |
| KOLA is Volvo Truck Corporations | KOLA | (Design Data Trucks). KOLA is Volvo Truck Corporations (VTC) design documentation system |
| Key Performance Indicator | KPI | Key Performance Indicator |
| Logistic Center | LC | Logistic Center |
| Living Digital Library. | LDL | Living Digital Library. Volvo skinned Adobe content viewer to allow VCE to present mobile multi-media content. The content is created using Adobe Digital Publishing Suite. |
| Material Control System. | MACS | Material Control System. Logistic material planning & handling application. Part of GMHS. |
| Market and Sell Total Offer. | MAS | Market and Sell Total Offer. Referrest to Porcess level 1 |
| Material Control | MC | Material Control |
| Manufacturing Execution System | MES | Manufacturing Execution System |
| Material Handling | MH | Material Handling |
| Material Outside Sprint Breakdown. | MOSB | Material Outside Sprint Breakdown. Explodes pml requirements to part requirements and loads this together with other requirements into a requirement database which is used for delivery scheduling |
| Material Requirement Planning | MRP | Material Requirement Planning |
| Material resource planning, Material requirements planning, or Manufacturing resource planning | MRP | Material resource planning, Material requirements planning, or Manufacturing resource planning |
| New Transport System. | NTRP | New Transport System. Support for moving around material in the factory. Part of GMHS. |
| Operations Controlling Tool. | OCTO | Operations Controlling Tool. SAP application for Volvo Powertrain. |
| Overall Equipment Effectiveness | OEE | Overall Equipment Effectiveness |
| Original Equipment Manufacturer | OEM | The vehicle manufacturer or its captive parts arm; the authoritative source for OEM part numbers. |
| Operator's manual | OM | Operator's manual |
| Order planning tool. | OPT | Order planning tool. Plan orders into production.It gives the order planner a building promise and is a tool for the production staff to steer incoming orders. It is then a support system to the order entry systems. |
| Planning Area | PA | Planning Area |
| Partner Master Data. | PARMA | Partner Master Data. The purpose of PARMA is to manage unique identities for all Volvo business partners. Is used as an identification in the business transaktions. |
| Program Capacity Check Product Cost Calculation | PCC | Program Capacity Check Product Cost Calculation |
| Product Cost Calculation Project. | PCCP | Product Cost Calculation Project. The purpose of the PCCP project is to provide a common process and system for calculating the cost of Volvo Powertrains products |
| Product Cost Controlling Tool. | PCCT | Product Cost Controlling Tool. PCCT is a product cost management tool shared by Volvo 3P, Volvo Powertrain and Volvo Buses, and developed by Volvo IT. For Volvo Powertrain, it also used for weight management |
| Product Development | PD | Product Development |
| Personal Digital Assistant, also known as a palmtop computer or personal data assistant. | PDA | Personal Digital Assistant, also known as a palmtop computer or personal data assistant. |
| Product Data Management | PDM | Product Data Management |
| Process and IT Systems for Trucks Asia | PISTA | Process and IT Systems for Trucks Asia |
| Programmable Logic Controller | PLC | Programmable Logic Controller |
| Planning and Sequencing. | PLS | Planning and Sequencing. Planning and sequencing vehicles and components |
| Point of Consumption | PoC | Point of Consumption |
| Periodic Order Quantity | POQ | Periodic Order Quantity |
| Point of Use | PoU | Point of Use |
| The product audit system is a fault recording system, covering faults which have been recognised by assembly's own control inspections and rectified. | PR-Audit | The product audit system is a fault recording system, covering faults which have been recognised by assembly's own control inspections and rectified. PR-audit it a common process at Volvo, Renault and Mack. It is a support tool towards the product audit KPI. Development is authorised and funded by Tri Brand Quality Groups. GM Quality (VTC) is the system owner |
| Produce & Distribute Products. | PRD | Produce & Distribute Products. Referres to Process Level 1 |
| Quality Report System. | QRS | Quality Report System. QRS is an IT-tool to create quality reports and is used by the Market organisation all over the world. QRS is also used internally within VTC, Volvo Buses, Mack trucks, Volvo 3P, Volvo Parts and Volvo Powertrain by respectively quality organisations to handle the reports for further treatment within the Product Problem Process (PRP). |
| QUaLity Information System. | QUILS | QUaLity Information System. QULIS is a system for logging faults on the product, mainly detected during assembly and in product audits. The data is used in the continued improvement and fault feedback process for solving quality problems. |
| A planned, gradual increase in new product volumes to carry the transition to full Series Production. | Ramp-up | A planned, gradual increase in new product volumes to carry the transition to full Series Production. |
| Retail Excellence Program for UD | REX | Retail Excellence Program for UD |
| Release Gate. | RG | Release Gate. Part of the IS-GDP process |
| Request to Pay | RtP | Request to Pay |
| Sales & Operations Planning | S&OP | Sales & Operations Planning |
| SAP is an ERP | SAP | SAP is an ERP (Enterprise Resource Planning)-system package, used extensively within Volvo Group, supporting processes such as finance and accounting, supply chain management, customer relationship management, human resources management and business/knowledge information warehousing. |
| Supply Chain | SC | Supply Chain |
| Standard cost of market | SCM | Standard cost of market |
| Standard cost of sales | SCOS | Standard cost of sales |
| Standard cost of production | SCP | Standard cost of production |
| Standard cost of sales | SCS | Standard cost of sales |
| SICA is a tool for PCC. | SICA | SICA is a tool for PCC. PCC stands for Product Cost Calculation, in other words the process that performs the cost calculation of fictive 'reference trucks' on detailed level, as well as the cost determination of the assembled chassis. The difference of t |
| Supplier-Input-Process-Output-Customer | SIPOC | Supplier-Input-Process-Output-Customer |
| Stock Keeping Unit | SKU | Inventory identifier; a single part number may map to several SKUs across packaging or region. |
| Standardized Operation Procedures | SOP | Standardized Operation Procedures |
| SPRINT is the tool to deliver a quality assured production structure to the assembly process. | SPRINT | SPRINT is the tool to deliver a quality assured production structure to the assembly process. The application is among others used by production engineers in order to describe how to assemble a truck. The time study is also documented. |
| Supplier Relationship Management | SRM | Supplier Relationship Management |
| Supermarket | SUMA | Supermarket |
| Trucks Asia | TA | Trucks Asia |
| Time Between Orders | TBO | Time Between Orders |
| Software used by mechanics to connect and diagnose Volvo products. | TechTool | Software used by mechanics to connect and diagnose Volvo products. Contains applications like GRADE-X and VCADS Pro. |
| Training Level | TL | Training Level |
| Thai Manufacturing, Body and Paint Co Ltd | TMBP | Thai Manufacturing, Body and Paint Co Ltd (plant in Bangkok) |
| Thai - Swedish Assembly Co. Ltd. | TSA | Thai - Swedish Assembly Co. Ltd. (plant in Bangkok) |
| Unified Claim Handling Process. | UCHP | Unified Claim Handling Process. UCHP is a system tool for handling claims in a unified way in all markets. Apart from claim handling UCHP is also supporting the TMA process (Technical material Handling) and the external Campaign process. UCHP is under roll-out ( 18 markets installed at end of 2007). UCHP is replacing the older Market Systems TWS ( (Truck Warranty System) and the Central system STINS (Service Technical Information New System) |
| Ultimate Dependable | UD | Ultimate Dependable |
| UD Domestic | UDD | UD Domestic |
| UD Overseas | UDO | UD Overseas |
| User Launch Gate | ULG | User Launch Gate (part of IS-GDP) |
| Volvo Bus Corporation | VBC | Volvo Bus Corporation |
| Volvo Corporate Network | VCN | Volvo Corporate Network |
| Vehicle Data Administration. | VDA | Vehicle Data Administration. VTC/VBC’s system for vehicle data handling. The purpose is to collect mainly technical information about our vehicles, where the information has originated, update the information in a central database and present the information to anybody who needs it, regardless of location. When a new truck has been assembled, a VIC (Vehicle Information Card) is printed, containing relevant technical information and supposed to follow the vehicle. |
| Volvo Eicher Commercial Vehicles | VECV | Volvo Eicher Commercial Vehicles |
| Vision Gate. | VG | Vision Gate. (Part of IS-GDP) |
| Volvo Group | VG | Volvo Group |
| Vehicle Identification Number | VIN | 17-character identifier of an individual vehicle; personal data when linked to an owner. |
| Volvo India Propriety Limited | VIPL | Volvo India Propriety Limited |
| Volvo Information Technology | VIT | Volvo Information Technology |
| Volvo Logistic Corporation | VLC | Volvo Logistic Corporation |
| Vendor Managed Inventory | VMI | Vendor Managed Inventory |
| Volvo Managed Logistics Center | VMLC | Volvo Managed Logistics Center |
| Volvo Management Maintenance System. | VMMS | Volvo Management Maintenance System. Plant Maintenance |
| Volvo Logistics Transport Agreement. | VOLTA | Volvo Logistics Transport Agreement. Document management system for agreements using TDM |
| Volvo Parts Corporation | VPC | Volvo Parts Corporation |
| Volvo Production System | VPS | Volvo Production System |
| Volvo PowerTrain | VPT | Volvo PowerTrain |
| Vehice Sub-Set System. | VSS | Vehice Sub-Set System. VSS is a support system designed to store information concerning groups of vehicles. The purpose of the VSS system is to simplify information selection for all systems using the VSS concept. VSS is used for product matching by SID, IMPACT, LISA, TechTool, |
| Vehicle Sales System. | VSS | Vehicle Sales System. A business tool to support truck dealers and salesmen during the sales process, and it contains several modules related to the different steps in the process. |
| Volvo Truck Corporation | VTC | Volvo Truck Corporation |
| Warehouse | WH | Warehouse |
| Work in progress. | WIP | Work in progress. Products not finished |
| Warehouse Management | WM | Warehouse Management |
| Warehouse Shipping Noteification | WSN | Warehouse Shipping Noteification |
| Aftermarket Part | — | A part manufactured by a third party (not the OEM) for the same fitment; subject to different warranty and liability rules. |
| Counterfeit Part | — | A part falsely presented as OEM or as a certified aftermarket equivalent; a primary brand and safety risk. |
| Cross-Reference | — | Mapping between OEM and aftermarket part numbers for the same fitment. |
| Recall Campaign | — | Regulator-driven action to repair or replace a defective part across a population of vehicles. |
| Right to Repair | — | EU regulatory right of independent operators to access OEM repair and parts data under Regulation 2018/858 Art. 61. |
| Safety-Critical Part | — | A part whose failure can directly cause injury (brakes, airbags, steering, restraint systems, certain ECUs); requires ISO 26262 process evidence. |
| Supersession | — | When one part number is replaced by another; orders for the superseded number MUST route to the successor. |
| Tier-1 Supplier | — | A direct supplier to the OEM; tier-2 and below sit further upstream. |
| Warranty Claim | — | Claim against the OEM or supplier under the original-equipment warranty regime. |

<!-- /esos:domain-customization -->

---

Add project-specific terms as they emerge; keep definitions concise. Flag specifications
that use undefined or ambiguous terms as **NEEDS CLARIFICATION**.
