<p align="center">
  <img src="https://raw.githubusercontent.com/ShiftWise-AI/kubeoptix-dashboard/main/image/logo.png" alt="KubeOptix logo" width="180">
</p>

<h1 align="center">ShiftWise AI</h1>

<p align="center">
  Open-source tools for OpenShift assessment, optimization workflows, and reporting.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Shell">
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/Red_Hat_OpenShift-EE0000?style=flat-square&logo=redhatopenshift&logoColor=white" alt="Red Hat OpenShift">
  <img src="https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white" alt="Helm">
  <img src="https://img.shields.io/badge/License-Apache--2.0-blue?style=flat-square" alt="Apache-2.0">
</p>

## Contents

- [Contents](#contents)
- [About ShiftWise AI](#about-shiftwise-ai)
- [Mission and vision](#mission-and-vision)
- [Projects \& Repositories](#projects--repositories)
  - [Platform operations](#platform-operations)
  - [Collection and analysis](#collection-and-analysis)
  - [Dashboard and supporting services](#dashboard-and-supporting-services)
- [Technology ecosystem](#technology-ecosystem)
- [Installation and distribution](#installation-and-distribution)
  - [Integrated OpenShift installation through OperatorHub](#integrated-openshift-installation-through-operatorhub)
  - [Other installation methods](#other-installation-methods)
- [Open Source and contributions](#open-source-and-contributions)
- [Maintainer](#maintainer)
  - [Pedro Arraes](#pedro-arraes)
- [Contact and community](#contact-and-community)

<a id="about-shiftwise-ai"></a>
## About ShiftWise AI

ShiftWise AI develops the **KubeOptix** suite: connected, open-source components for collecting Kubernetes and OpenShift workload data, assessing cluster artifacts, and working with the resulting findings and reports. The public repositories cover data collection, analysis, configuration and document services, a web dashboard, and an OpenShift Operator that installs the platform components.

The projects address practical platform-operations needs: making cluster information available for review, highlighting configuration and resource signals, and bringing analysis and reporting steps together in a user interface. The repositories include container and Helm-based deployment paths, with the Operator providing an OpenShift-native installation option for the integrated suite.

ShiftWise AI is committed to developing in the open, documenting project-specific contribution workflows, and collaborating with developers and platform teams. Our work centers on enterprise Kubernetes and Red Hat OpenShift environments while using technologies and methods documented by each project.

<a id="mission-and-vision"></a>
## Mission and vision

**Mission:** Build practical, inspectable tools that help teams collect Kubernetes and OpenShift workload information and turn it into assessments, recommendations, and usable reports.

**Vision:** Make cluster assessment workflows easier to operate and improve through connected services, clear documentation, and community-led Open Source development.

These statements describe the direction reflected in the public repositories; individual projects have distinct responsibilities and deployment requirements.

<a id="projects-and-repositories"></a>
## Projects & Repositories

The public KubeOptix repositories form a connected platform rather than seven independent products. The **ShiftWise Operator** deploys the integrated components. The **Harvester** collects cluster artifacts; **Analyzer** and **Core AI** provide different analysis approaches; **Dashboard**, **Configurations**, and **Reporter** support the user workflow and report lifecycle.

All seven repositories are published under the Apache License 2.0, as shown by their GitHub license metadata and repository license files.

### Platform operations

| Repository | Purpose and role | Main technologies | Documentation |
| --- | --- | --- | --- |
| [kubeoptix-operator](https://github.com/ShiftWise-AI/kubeoptix-operator)<br>[![Apache-2.0](https://img.shields.io/github/license/ShiftWise-AI/kubeoptix-operator?style=flat-square)](https://github.com/ShiftWise-AI/kubeoptix-operator/blob/main/LICENSE) | OpenShift Operator for the KubeOptix platform. A `ShiftWise` custom resource deploys the suite's components, including the Dashboard, analysis and reporting services, Configurations, and PostgreSQL. | Go, Operator Lifecycle Manager (OLM), OpenShift | [README and installation guide](https://github.com/ShiftWise-AI/kubeoptix-operator#readme) · [Contributing](https://github.com/ShiftWise-AI/kubeoptix-operator/blob/main/CONTRIBUTING.md) |

### Collection and analysis

| Repository | Purpose and role | Main technologies | Documentation |
| --- | --- | --- | --- |
| [kubeoptix-harvester](https://github.com/ShiftWise-AI/kubeoptix-harvester)<br>[![Apache-2.0](https://img.shields.io/github/license/ShiftWise-AI/kubeoptix-harvester?style=flat-square)](https://github.com/ShiftWise-AI/kubeoptix-harvester/blob/main/LICENSE) | Collects worker-node and namespace resources and pod logs from a live cluster. Its collection output provides artifacts for downstream assessment; it also includes separate secret-pattern handling and sanitization utilities. | Python, Bash, FastAPI, `oc`, Helm | [README and deployment guide](https://github.com/ShiftWise-AI/kubeoptix-harvester#readme) · [Contributing](https://github.com/ShiftWise-AI/kubeoptix-harvester/blob/main/CONTRIBUTING.md) |
| [kubeoptix-analyzer](https://github.com/ShiftWise-AI/kubeoptix-analyzer)<br>[![Apache-2.0](https://img.shields.io/github/license/ShiftWise-AI/kubeoptix-analyzer?style=flat-square)](https://github.com/ShiftWise-AI/kubeoptix-analyzer/blob/main/LICENSE) | Analyzes previously collected Kubernetes/OpenShift manifests, logs, and node inventory, then produces Markdown assessment reports with findings, visualizations, and remediation suggestions. Provides CLI and HTTP API entry points; it analyzes artifacts rather than querying or changing a live cluster. | Python, Bash, Helm, container tooling; optional LLM provider integrations | [README and Helm installation](https://github.com/ShiftWise-AI/kubeoptix-analyzer#readme) · [Contributing](https://github.com/ShiftWise-AI/kubeoptix-analyzer/blob/main/CONTRIBUTING.md) |
| [kubeoptix-core-ai](https://github.com/ShiftWise-AI/kubeoptix-core-ai)<br>[![Apache-2.0](https://img.shields.io/github/license/ShiftWise-AI/kubeoptix-core-ai?style=flat-square)](https://github.com/ShiftWise-AI/kubeoptix-core-ai/blob/main/LICENSE) | Provides artifact-based workload assessment using deterministic checks and an optional local statistical/ML layer. It generates structured reports and explicitly distinguishes evidence-based findings from statistical signals. It does not use generative AI, external LLMs, or network access at runtime. | Python, local ML, Kubernetes/OpenShift metadata, Helm | [README and API documentation](https://github.com/ShiftWise-AI/kubeoptix-core-ai#readme) · [Contributing](https://github.com/ShiftWise-AI/kubeoptix-core-ai/blob/main/CONTRIBUTING.md) |

### Dashboard and supporting services

| Repository | Purpose and role | Main technologies | Documentation |
| --- | --- | --- | --- |
| [kubeoptix-dashboard](https://github.com/ShiftWise-AI/kubeoptix-dashboard)<br>[![Apache-2.0](https://img.shields.io/github/license/ShiftWise-AI/kubeoptix-dashboard?style=flat-square)](https://github.com/ShiftWise-AI/kubeoptix-dashboard/blob/main/LICENSE) | Web interface for configuring the platform, starting collection and analysis workflows, reviewing and editing reports, and managing document versions. It proxies requests to the platform APIs through its server. | React, TypeScript, PatternFly, Vite, Node.js, Helm | [README and deployment guide](https://github.com/ShiftWise-AI/kubeoptix-dashboard#readme) · [Contributing](https://github.com/ShiftWise-AI/kubeoptix-dashboard/blob/main/CONTRIBUTING.md) |
| [kubeoptix-configurations](https://github.com/ShiftWise-AI/kubeoptix-configurations)<br>[![Apache-2.0](https://img.shields.io/github/license/ShiftWise-AI/kubeoptix-configurations?style=flat-square)](https://github.com/ShiftWise-AI/kubeoptix-configurations/blob/main/LICENSE) | REST service for system settings and document metadata, including report versions, authors, and customer records. The Dashboard and Reporter use it as part of the report and configuration workflow. | Java, Quarkus, Hibernate ORM/Panache, PostgreSQL, Helm | [README and deployment guide](https://github.com/ShiftWise-AI/kubeoptix-configurations#readme) · [Contributing](https://github.com/ShiftWise-AI/kubeoptix-configurations/blob/main/CONTRIBUTING.md) |
| [kubeoptix-reporter](https://github.com/ShiftWise-AI/kubeoptix-reporter)<br>[![Apache-2.0](https://img.shields.io/github/license/ShiftWise-AI/kubeoptix-reporter?style=flat-square)](https://github.com/ShiftWise-AI/kubeoptix-reporter/blob/main/LICENSE) | FastAPI service for storing and retrieving Markdown reports and rendering versioned reports as PDFs using metadata from the Configurations API. Its repository also includes Markdown conversion utilities. | Python, FastAPI, Pandoc, Asciidoctor PDF, Helm | [README and deployment guide](https://github.com/ShiftWise-AI/kubeoptix-reporter#readme) · [Contributing](https://github.com/ShiftWise-AI/kubeoptix-reporter/blob/main/CONTRIBUTING.md) |

**How the components fit together:** Harvester gathers cluster artifacts for analysis. Analyzer and Core AI can generate reports from collected data using their separate analysis approaches. Dashboard coordinates service calls and report workflows; Configurations stores system and document metadata, which Reporter uses when rendering versioned PDFs. The Operator provides the documented integrated OpenShift deployment.

<a id="technology-ecosystem"></a>
## Technology ecosystem

The repositories span **Python, Go, Java, TypeScript, JavaScript, and Bash**, with project-specific libraries and runtimes. Their documented deployment and integration technologies include:

- **Kubernetes and Red Hat OpenShift** for cluster workloads, collection, and deployment.
- **Helm and OpenShift OLM** for chart-based installs and Operator-managed installation.
- **React, TypeScript, PatternFly, and Node.js** for the Dashboard.
- **Quarkus, Hibernate ORM, and PostgreSQL** for Configurations.
- **Python APIs and tooling**, including FastAPI in Harvester and Reporter.
- **Rule-based analysis and optional local machine learning** in Core AI; the separate Analyzer also documents optional LLM provider integrations.

Technology choices and requirements differ by repository. See each project's documentation before deploying or integrating a component.

<a id="installation-and-distribution"></a>
## Installation and distribution

### Integrated OpenShift installation through OperatorHub

The **ShiftWise Operator** is distributed through the published **ShiftWise Operator Catalog**, which is registered as a `CatalogSource` in the OpenShift Marketplace namespace. This is a custom catalog setup: a cluster administrator must add the catalog before the ShiftWise Operator appears in OperatorHub. The Operator repository documents the catalog and installation flow and publishes the catalog images on Quay.

1. Ask a cluster administrator to register the catalog by following the [Operator repository's catalog installation guide](https://github.com/ShiftWise-AI/kubeoptix-operator#1-catalog-on-the-cluster), or use its [`install-catalog.sh` helper](https://github.com/ShiftWise-AI/kubeoptix-operator/blob/main/hack/install-catalog.sh).
2. Open the **OpenShift Web Console** and navigate to **Operators → OperatorHub**.
3. Filter for **ShiftWise Operator Catalog**, search for **ShiftWise Operator**, and select it.
4. Follow the console's installation steps. The documented suggested project is `shiftwise-ai`.
5. Create a `ShiftWise` instance and configure its storage as described in the [Operator README](https://github.com/ShiftWise-AI/kubeoptix-operator#readme).

The Operator repository states that the Dashboard is exposed through a Route; the other platform components are deployed in the project for internal use. For prerequisites, catalog readiness checks, and troubleshooting, consult the Operator's [complete installation documentation](https://github.com/ShiftWise-AI/kubeoptix-operator#readme).

### Other installation methods

OperatorHub installation applies to the **integrated Operator-based platform**, not to every repository as a separate OperatorHub offering. Individual components also document their own deployment paths, including Helm charts, local execution, and container builds. Follow the installation instructions in the relevant repository README:

- [Harvester](https://github.com/ShiftWise-AI/kubeoptix-harvester#readme) · [Analyzer](https://github.com/ShiftWise-AI/kubeoptix-analyzer#readme) · [Core AI](https://github.com/ShiftWise-AI/kubeoptix-core-ai#readme)
- [Dashboard](https://github.com/ShiftWise-AI/kubeoptix-dashboard#readme) · [Configurations](https://github.com/ShiftWise-AI/kubeoptix-configurations#readme) · [Reporter](https://github.com/ShiftWise-AI/kubeoptix-reporter#readme)

<a id="open-source-and-contributions"></a>
## Open Source and contributions

All seven public KubeOptix project repositories currently use the **Apache License 2.0**. Each repository links its license badge and full `LICENSE` file in the catalog above. Review the license and any third-party component terms before reusing or distributing software.

Community collaboration helps improve the tools, documentation, and integrations. To participate:

1. Explore the project and choose the repository that matches your interest.
2. Read its `CONTRIBUTING.md` for that repository's branch workflow and contribution process.
3. Use GitHub Issues to report a problem or suggest an improvement, and submit a pull request for a proposed change.
4. Include relevant context and run the checks documented by the project.

Contribution guides: [Operator](https://github.com/ShiftWise-AI/kubeoptix-operator/blob/main/CONTRIBUTING.md) · [Harvester](https://github.com/ShiftWise-AI/kubeoptix-harvester/blob/main/CONTRIBUTING.md) · [Analyzer](https://github.com/ShiftWise-AI/kubeoptix-analyzer/blob/main/CONTRIBUTING.md) · [Core AI](https://github.com/ShiftWise-AI/kubeoptix-core-ai/blob/main/CONTRIBUTING.md) · [Dashboard](https://github.com/ShiftWise-AI/kubeoptix-dashboard/blob/main/CONTRIBUTING.md) · [Configurations](https://github.com/ShiftWise-AI/kubeoptix-configurations/blob/main/CONTRIBUTING.md) · [Reporter](https://github.com/ShiftWise-AI/kubeoptix-reporter/blob/main/CONTRIBUTING.md)

<a id="maintainer"></a>
## Maintainer

### Pedro Arraes

**Project Maintainer and Lead Contributor**

Pedro Arraes maintains the organization's repositories and contributes to Open Source development across enterprise architecture, middleware, Kubernetes, OpenShift, and AI technologies.

- GitHub: [pedroarraes](https://github.com/pedroarraes)
- LinkedIn: [Pedro Arraes](https://www.linkedin.com/in/pedro-arraes-a4667224/)
- Email: [pedroarraes@gmail.com](mailto:pedroarraes@gmail.com)

<a id="contact-and-community"></a>
## Contact and community

Developers, architects, and Open Source enthusiasts are welcome to explore the projects, report issues, submit pull requests, and collaborate through the repository-specific contribution process.

- **Email:** [pedroarraes@gmail.com](mailto:pedroarraes@gmail.com)
- **GitHub:** [ShiftWise-AI organization](https://github.com/ShiftWise-AI) · [Pedro Arraes](https://github.com/pedroarraes)
- **LinkedIn:** [Pedro Arraes](https://www.linkedin.com/in/pedro-arraes-a4667224/)
