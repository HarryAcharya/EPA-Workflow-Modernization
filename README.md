# Electronic Prior Authorization (ePA) Workflow Modernization
### A Technical Business Analyst Portfolio Project

This repository is an end to end Business Analysis portfolio built around one realistic scenario: modernizing the Prior Authorization process at a mid sized Pharmacy Benefit Manager. It walks through the full BA lifecycle, from the first business case to a traceable, testable solution, using the kind of artifacts a Technical BA produces on a real healthcare technology project.

The company, Meridian Health Pharmacy Solutions, is fictional. The process, the standards, the regulatory drivers, and the artifacts are real to how Prior Authorization works in the US pharmacy industry.

---

## The Problem in One Paragraph

Meridian runs Prior Authorization almost entirely by hand. Requests arrive by fax, phone, mail, and a barely used legacy portal, and every one is reviewed manually. The process takes **5.7 business days** on average, against an industry benchmark of **24 to 48 hours** for electronic Prior Authorization. The slow process carries an estimated **$62.14M** annual impact across lost health plan contracts, abandoned authorizations, high operating cost, and member complaint calls. This project designs the move to an electronic Prior Authorization platform integrated with Surescripts that decides most requests automatically and routes only exceptions to clinical pharmacists.

---

## What This Project Demonstrates

- Building a business case and project charter from a real problem
- Stakeholder analysis and engagement planning
- Current state and future state process modeling with BPMN
- Eliciting and documenting business and functional requirements
- Technical BA skills: system context and data flow diagrams, an OpenAPI specification, and a data dictionary
- Agile delivery artifacts: a user story backlog and a UAT test plan
- End to end requirements traceability

---

## Repository Structure

| Folder | Artifact | Format |
|--------|----------|--------|
| `01_project_charter` | Project Charter | PDF, DOCX |
| `02_stakeholder_analysis` | Stakeholder Analysis Matrix and Power/Interest grid | XLSX, PDF |
| `03_current_state` | Current State BPMN, Narrative, Pain Point Analysis | PNG, DRAWIO, PDF |
| `04_future_state` | Future State BPMN and Narrative | PNG, DRAWIO, PDF |
| `05_brd` | Business Requirements Document (30 requirements) | PDF, DOCX |
| `06_frs` | Functional Requirements Specification (60 FR, 20 NFR) | PDF, DOCX |
| `07_user_stories` | User Story backlog with sprint plan | XLSX, PDF |
| `08_system_design` | System Context Diagram and Data Flow Diagram | PNG, DRAWIO |
| `09_api_specification` | OpenAPI 3.0 spec and API documentation | YAML, PDF, DOCX |
| `10_data_dictionary` | Data Dictionary (51 fields) and enumerations | XLSX, PDF |
| `11_test_plan` | UAT Test Plan with 30 test cases | XLSX, PDF |
| `12_traceability_matrix` | Requirements Traceability Matrix | XLSX, PDF |

Each diagram folder includes an editable `.drawio` file so the diagrams can be opened and changed in [app.diagrams.net](https://app.diagrams.net).

---

## How to Read This Portfolio

The artifacts are meant to be read in order. Each one builds on the last, and the whole set is connected by traceability.

1. **Start with the Charter** to understand the business case and scope.
2. **Read the Current State** documents to see the problem in detail.
3. **Read the Future State** documents to see the proposed solution.
4. **Read the BRD and FRS** for the requirements that define the solution.
5. **Review the technical artifacts** in system design, the API spec, and the data dictionary.
6. **See the delivery artifacts**, the user stories and the UAT plan.
7. **Finish with the Traceability Matrix**, which connects every pain point to a requirement, a user story, and a test case.

If you only have five minutes, read the Charter, glance at the two BPMN diagrams, and open the Traceability Matrix. Those three show the problem, the solution, and the proof that the solution covers the problem.

---

## The Solution at a Glance

| Dimension | Current State | Future State |
|-----------|---------------|--------------|
| Average turnaround | 5.7 business days | Under 48 hours, auto decisions in minutes |
| Submission | 4 manual channels | 1 electronic channel via Surescripts |
| Data entry | Manual rekeying | Automatic |
| Clinical review | Every request by hand | Only exceptions (about 40%) |
| Status visibility | None | Real time in the EHR |
| Member notice | Mailed letter | Real time SMS or secure message |
| Abandonment | 18% | Target under 5% |
| Operating cost | $4.2M per year | Target $2.6M per year |

---

## Standards and Regulatory Context

This project is grounded in the real rules that govern pharmacy Prior Authorization in the US.

- **NCPDP SCRIPT 2017071**, the messaging standard for electronic Prior Authorization through the Surescripts network.
- **HIPAA**, governing the handling of protected health information across the process.
- **CMS-0057-F**, the federal rule advancing electronic Prior Authorization and faster decisions, which applies to Medicare Part D.

---

## Skills and Tools

**Business Analysis:** business case development, stakeholder analysis, process modeling (BPMN), requirements elicitation and documentation, MoSCoW prioritization, gap analysis, user stories, acceptance criteria, UAT planning, requirements traceability.

**Technical:** system context and data flow diagrams, REST API design and OpenAPI 3.0 specification, data modeling and data dictionaries, understanding of system integration.

**Domain:** Pharmacy Benefit Management, Prior Authorization, healthcare interoperability standards, healthcare regulatory compliance.

**Tools:** Microsoft Word, Excel, draw.io, OpenAPI / Swagger.

---

## About the Author

**Hari Acharya** — Master of Science in Data Analytics, focused on Business Analysis in healthcare technology.

- LinkedIn: [linkedin.com/in/acharya-hari](https://www.linkedin.com/in/acharya-hari/)
- GitHub: [github.com/HarryAcharya](https://github.com/HarryAcharya)

---

*This portfolio was built as a learning and demonstration project. Meridian Health Pharmacy Solutions is fictional, and all data is illustrative. No real protected health information is used anywhere in this repository.*
