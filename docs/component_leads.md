---
id: component_leads
title: Component leads
sidebar_label: Component leads
---

The component lead is responsible for the planning and development of patches
and features for the respective component. This does not mean that the component
lead is the only person developing the component, but he/she should direct the
efforts and be the point of contact in case of problems. The expectations on
component leads and their deputies are described in detail in the
[component lead duties](./component_lead_duties.md) guide.

**Rucio Project Leader**: [Martin Barisits](https://github.com/bari12)

| Component | Lead | Deputies | Description |
| --- | --- | --- | --- |
| [Authentication & Authorisation](https://github.com/rucio/rucio/issues?q=label%3A%22Authentication+%26+Authorisation%22+is%3Aissue+is%3Aopen) | [Dimitrios Christidis](https://github.com/dchristidis) | [Rohit Shreenivas](https://github.com/ROHIT1005) | Client-server authentication, Rucio tokens, auth methods (kerberos, ssh, userpass, OIDC, ...) |
| [Clients](https://github.com/rucio/rucio/issues?q=label%3A%22Clients%22+is%3Aissue+is%3Aopen) | [Maggie Voetberg](https://github.com/voetberg) | [Mario Lassnig](https://github.com/mlassnig) | General Python Clients and Command Line interface related development, rucio download, rucio upload; Specific component related client functionality is part of the other components |
| [Consistency checks](https://github.com/rucio/rucio/issues?q=label%3A%22Consistency+checks%22+is%3Aissue+is%3Aopen) | [Fabio Luchetti](https://github.com/faluchet) |  | Consistency between catalogue and storage, dark data and lost file detection: Auditor |
| [Core & Internals](https://github.com/rucio/rucio/issues?q=label%3A%22Core+%26+Internals%22+is%3Aissue+is%3Aopen) | [Martin Barisits](https://github.com/bari12) | [Mario Lassnig](https://github.com/mlassnig) | Core functionality not specifically part of other components |
| [Database](https://github.com/rucio/rucio/issues?q=label%3A%22Database%22+is%3Aissue+is%3Aopen) | [Dimitrios Xenakis](https://github.com/Geogouz) | [Mario Lassnig](https://github.com/mlassnig), [Martin Barisits](https://github.com/bari12) | Database (Compatibility and optimisation) and SQLAlchemy framework specific issues |
| [Dataset deletion](https://github.com/rucio/rucio/issues?q=label%3A%22Dataset+deletion%22+is%3Aissue+is%3Aopen) | [Rohit Shreenivas](https://github.com/ROHIT1005) | [Martin Barisits](https://github.com/bari12) | Dataset deletion daemon: Undertaker |
| [Deletion](https://github.com/rucio/rucio/issues?q=label%3A%22Deletion%22+is%3Aissue+is%3Aopen) | [Hugo Gonzalez Labrador](https://github.com/labkode) | [Cedric Serfon](https://github.com/cserf) | File deletion daemon: Reaper |
| [DIRAC](https://github.com/rucio/rucio/issues?q=label%3A%22Dirac%22+is%3Aissue+is%3Aopen) | [Maximilian Linhoff](https://github.com/maxnoe) | [Cedric Serfon](https://github.com/cserf) | Rucio integration with [Dirac](https://github.com/DIRACGrid/) |
| [Docker & Kubernetes](https://github.com/rucio/rucio/issues?q=is%3Aopen+is%3Aissue+label%3A%22Docker+%26+Kubernetes%22) | [Benedikt Ziemons](https://github.com/bziemons) |  | Container images, Helm charts, and the Kubernetes tutorial for deploying Rucio ([rucio/containers](https://github.com/rucio/containers), [rucio/helm-charts](https://github.com/rucio/helm-charts), [rucio/k8s-tutorial](https://github.com/rucio/k8s-tutorial)) |
| [Documentation](https://github.com/rucio/rucio/issues?q=label%3A%22Documentation%22+is%3Aissue+is%3Aopen) | [Maggie Voetberg](https://github.com/voetberg) | [Martin Barisits](https://github.com/bari12) | Code documentation and project documentation: [rucio/documentation](https://github.com/rucio/documentation) repository and the documentation website |
| [Jupyterlab extension](https://github.com/rucio/jupyterlab-extension/issues) | [Francesc Torradeflot](https://github.com/ftorradeflot) | [Giovanni Guerrieri](https://github.com/Soap2G) | JupyterLab extension to browse and access Rucio data from notebooks ([rucio/jupyterlab-extension](https://github.com/rucio/jupyterlab-extension)) |
| [Life time model](https://github.com/rucio/rucio/issues?q=label%3A%22Life+time+model%22+is%3Aissue+is%3Aopen) | [Dimitrios Christidis](https://github.com/dchristidis) |  | Life time model processing and exceptions |
| [Messaging](https://github.com/rucio/rucio/issues?q=label%3A%22Messaging%22+is%3Aissue+is%3Aopen) | [Maggie Voetberg](https://github.com/voetberg) | [Mario Lassnig](https://github.com/mlassnig) | Messaging daemon: Hermes, Creation of eMails and ActiveMQ messages |
| [Metadata](https://github.com/rucio/rucio/issues?q=label%3A%22Metadata%22+is%3Aissue+is%3Aopen) | [Rob Barnsley](https://github.com/robbarnsley) | [Dimitrios Xenakis](https://github.com/Geogouz) | DID metadata storage and querying, including plugins for external metadata catalogues |
| [Monitoring & Traces](https://github.com/rucio/rucio/issues?q=label%3A%22Monitoring+%26+Traces%22+is%3Aissue+is%3Aopen) | [Mayank Sharma](https://github.com/maany) | [Mario Lassnig](https://github.com/mlassnig) | All things internal monitoring and traces |
| [Multi VO](https://github.com/rucio/rucio/issues?q=is%3Aopen+is%3Aissue+label%3A%22Multi+VO%22) | [Tim Noble](https://github.com/Thysk) |  | Running a single Rucio instance serving multiple virtual organisations (Multi-VO mode) |
| [Open Data](https://github.com/rucio/rucio/issues?q=is%3Aopen+is%3Aissue+label%3A%22Open+Data%22) | [Luca Giommi](https://github.com/lgiommi) |  | Open data catalogue, metadata and public access to published data identifiers |
| [Policies](https://github.com/rucio/rucio/issues?q=is%3Aopen+is%3Aissue+label%3APolicies) | [James Perry](https://github.com/jamesp-epcc) |  | Community-specific policy packages: permission models, schema validation, and algorithms |
| [Probes & Alarms](https://github.com/rucio/rucio/issues?q=label%3A%22Probes+%26+Alarms%22+is%3Aissue+is%3Aopen) | [Dimitrios Christidis](https://github.com/dchristidis) | [Eric Vaandering](https://github.com/ericvaandering) | Probes and alarms for Nagios |
| [Protocols](https://github.com/rucio/rucio/issues?q=is%3Aopen+is%3Aissue+label%3AProtocols) | [Maggie Voetberg](https://github.com/voetberg) | [Mario Lassnig](https://github.com/mlassnig) | Protocols (Upload, Download, Deletion) |
| [Rebalancing](https://github.com/rucio/rucio/issues?q=label%3A%22Rebalancing%22+is%3Aissue+is%3Aopen) | [Cedric Serfon](https://github.com/cserf) |  | Data rebalancing daemon: BB8 |
| [Recovery](https://github.com/rucio/rucio/issues?q=label%3A%22Recovery%22+is%3Aissue+is%3Aopen) | [Cedric Serfon](https://github.com/cserf) |  | Data recovery daemon: Necromancer and suspicious replica recovery |
| [Release management](https://github.com/rucio/rucio/issues?q=label%3A%22Release+management%22+is%3Aissue+is%3Aopen) | [Martin Barisits](https://github.com/bari12) | [Dimitrios Christidis](https://github.com/dchristidis) | Packaging of new versions, package configuration |
| [Replicas](https://github.com/rucio/rucio/issues?q=is%3Aopen+is%3Aissue+label%3AReplicas) | [Maggie Voetberg](https://github.com/voetberg) | [Martin Barisits](https://github.com/bari12) | Replicas related workflows (list_replicas, add_replica, ...) |
| [REST & API](https://github.com/rucio/rucio/issues?q=is%3Aopen+is%3Aissue+label%3A%22REST+%26+API%22) | [Maggie Voetberg](https://github.com/voetberg) | [Martin Barisits](https://github.com/bari12) | REST API endpoints and the Flask web framework |
| [Rules](https://github.com/rucio/rucio/issues?q=label%3A%22Rules%22+is%3Aissue+is%3Aopen) | [Martin Barisits](https://github.com/bari12) |  | Replication rules and rule daemons: Judge |
| [Security](https://github.com/rucio/rucio/security/policy) | [Benedikt Ziemons](https://github.com/bziemons) |  | Overseeing software security in Rucio project, setting and monitoring the security policy in the project, reacting to incidents, advising project leader and component leads in matters of security |
| [Subscriptions](https://github.com/rucio/rucio/issues?q=label%3A%22Subscriptions%22+is%3Aissue+is%3Aopen) | [Cedric Serfon](https://github.com/cserf) |  | Subscription daemon: Transmogrifier |
| [Testing](https://github.com/rucio/rucio/issues?q=label%3A%22Testing%22+is%3Aissue+is%3Aopen) | [Mayank Sharma](https://github.com/maany) | [Rohit Shreenivas](https://github.com/ROHIT1005) | Regression and Unit tests, automatic tests of submissions |
| [Transfers](https://github.com/rucio/rucio/issues?q=label%3A%22Transfers%22+is%3Aissue+is%3Aopen) | [Martin Barisits](https://github.com/bari12) |  | Transfer daemons: conveyor and functional transfer tests |
| [WebUI](https://github.com/rucio/rucio/issues?q=label%3A%22WebUI%22+is%3Aissue+is%3Aopen) | [Mayank Sharma](https://github.com/maany) |  | Web user interface: Rucio Web UI |
