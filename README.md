# Awesome-Automated-Root-Cause-Analysis

# Awesome Automated Root Cause Analysis [![Awesome](https://awesome.re)](https://awesome.re)

Top Automated Root Cause Analysis (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source automated root cause analysis (RCA) & AIOps software, autonomous AI SRE & incident investigation agents, alert correlation & noise reduction platforms (BigPanda / Moogsoft alternatives), Kubernetes & infrastructure auto-remediation engines (Shoreline alternatives), causal inference & dependency graph RCA libraries, log clustering & distributed tracing suites, and commercial SaaS automated RCA platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [Autonomous AI Root-Cause Analysis (RCA) & SRE Investigation Agents](#autonomous-ai-root-cause-analysis-rca--sre-investigation-agents)
  - [AIOps Alert Correlation, Event Deduplication & Incident Triage (BigPanda / Moogsoft Alternatives)](#aiops-alert-correlation-event-deduplication--incident-triage-bigpanda--moogsoft-alternatives)
  - [Kubernetes & Infrastructure Diagnostics & Auto-Remediation (Shoreline Alternatives)](#kubernetes--infrastructure-diagnostics--auto-remediation-shoreline-alternatives)
  - [Causal Inference, Metric Anomaly & Dependency Graph RCA Libraries](#causal-inference-metric-anomaly--dependency-graph-rca-libraries)
  - [Log Template Mining, Distributed Tracing & eBPF Observability Engines](#log-template-mining-distributed-tracing--ebpf-observability-engines)
  - [Open-Source Incident Response, ChatOps & Postmortem Automation (Incident.io / Rootly Alternatives)](#open-source-incident-response-chatops--postmortem-automation-incidentio--rootly-alternatives)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### Autonomous AI Root-Cause Analysis (RCA) & SRE Investigation Agents

* [HolmesGPT (Robusta)](https://holmesgpt.dev) - Open-source AI agent for alert investigation and root-cause analysis connecting to Prometheus, Kubernetes, Loki, Tempo, and GitHub to diagnose incidents automatically. ([Source Code](https://github.com))
* [IncidentFox](https://github.com) - Open-source AI SRE agent designed to triage production alerts, correlate metrics/logs/deployments, pinpoint root causes, and draft incident postmortems.
* [OpsMate](https://github.com) - Open-source SRE AI assistant and workflow engine empowering engineers to troubleshoot infrastructure, run diagnostics, and automate runbooks via natural language.
* [RCAgent](https://github.com) - Open-source tool-augmented LLM autonomous agent framework from Alibaba engineered for cloud root-cause analysis and log diagnostics.
* [AIOpsLab (Microsoft)](https://github.com) - Open-source framework and benchmark suite by Microsoft for building, testing, and evaluating autonomous AIOps and root-cause analysis agents.

### AIOps Alert Correlation, Event Deduplication & Incident Triage (BigPanda / Moogsoft Alternatives)

* [Keep](https://keephq.dev) - Open-source AIOps and alert management platform featuring AI-driven alert correlation, deduplication, topology mapping, and automated incident workflows. ([Source Code](https://github.com))
* [Alertmanager (Prometheus)](https://prometheus.io) - Industry-standard open-source alert routing, grouping, inhibition, and deduplication engine for cloud-native observability stacks. ([Source Code](https://github.com))
* [Alerta](https://alerta.io) - Open-source monitoring system that consolidates, deduplicates, and correlates alerts from multiple monitoring tools into a single triage console. ([Source Code](https://github.com))
* [Riemann](https://riemann.io) - Low-latency distributed event stream processor for aggregating, correlating, and alerting on complex infrastructure event patterns. ([Source Code](https://github.com))

### Kubernetes & Infrastructure Diagnostics & Auto-Remediation (Shoreline Alternatives)

* [Robusta](https://robusta.dev) - Open-source Kubernetes troubleshooting and automation platform that enriches Prometheus alerts with pod logs, events, and automated remediation playbooks. ([Source Code](https://github.com))
* [K8sGPT](https://k8sgpt.ai) - CNCF open-source tool for scanning Kubernetes clusters, diagnosing pod/node/network issues, and explaining root causes in plain English using local or cloud LLMs. ([Source Code](https://github.com))
* [Botkube](https://botkube.io) - Open-source collaborative troubleshooting and monitoring assistant for Kubernetes integrated with Slack, Microsoft Teams, Discord, and AI diagnostics. ([Source Code](https://github.com))
* [StackStorm](https://stackstorm.com) - Event-driven open-source automation platform ("IFTTT for Ops") used to wire monitoring alerts to automated diagnostic and self-healing remediation workflows. ([Source Code](https://github.com))
* [Rundeck (Community Edition)](https://rundeck.com) - Open-source runbook automation and self-service operations console enabling safe incident diagnostics and remediation execution. ([Source Code](https://github.com))

### Causal Inference, Metric Anomaly & Dependency Graph RCA Libraries

* [PyRCA (Salesforce)](https://github.com) - Open-source Python library dedicated to metric-based root cause analysis using causal discovery, Bayesian networks, and dependency graph propagation.
* [DoWhy (Microsoft / PyWhy)](https://pywhy.org) - Open-source Python library for causal inference and root-cause attribution enabling teams to model cause-and-effect relationships in complex systems. ([Source Code](https://github.com))
* [CausalNex (QuantumBlack / McKinsey)](https://github.com) - Open-source Python library using Bayesian Networks to combine machine learning and domain expertise for causal reasoning and root-cause modeling.
* [Merlion (Salesforce)](https://github.com) - Open-source machine learning framework for time-series intelligence providing end-to-end anomaly detection, forecasting, and ensemble diagnostics.

### Log Template Mining, Distributed Tracing & eBPF Observability Engines

* [Coroot](https://coroot.com) - Open-source eBPF-powered APM and observability platform featuring automated root-cause analysis, continuous profiling, and live service dependency maps. ([Source Code](https://github.com))
* [Drain3 (IBM)](https://github.com) - Open-source online log template mining and streaming log parser used in AIOps pipelines to cluster millions of raw logs into structured events.
* [LogAI (Salesforce)](https://github.com) - Open-source library for log analytics and intelligence supporting deep-learning log anomaly detection, clustering, and root-cause summarization.
* [Jaeger](https://jaegertracing.io) - CNCF graduated open-source distributed tracing platform for isolating critical-path bottlenecks and cascading failures across microservices. ([Source Code](https://github.com))
* [SigNoz](https://signoz.io) - Open-source APM, logs, and distributed tracing platform built on OpenTelemetry and ClickHouse for full-stack latency and error diagnostics. ([Source Code](https://github.com))

### Open-Source Incident Response, ChatOps & Postmortem Automation (Incident.io / Rootly Alternatives)

* [Dispatch (Netflix)](https://github.com) - Open-source crisis and incident management orchestration framework integrating Slack, Jira, Google Docs, and Zoom for automated incident response.
* [OneUptime](https://oneuptime.com) - Complete open-source observability and incident management platform combining status pages, on-call rotation, alerting, logs, traces, and postmortems. ([Source Code](https://github.com))
* [Grafana OnCall (OSS)](https://grafana.com) - Developer-friendly open-source incident response and on-call management tool with alert grouping, escalation chains, and Slack/Telegram chatops. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [Dynatrace Automated Root Cause Analysis (Davis AI)](https://dynatrace.com) - Hypermodal AI engine combining causal, predictive, and generative AI with Smartscape topology to deliver deterministic root-cause analysis and impact assessment.
* [Datadog Watchdog & Bits AI](https://datadoghq.com) - Always-on algorithmic observability engine and autonomous AI copilot that detects anomalies, correlates faulty deployments/metrics/logs, and identifies root causes.
* [BigPanda](https://bigpanda.io) - AI-powered IT operations and event correlation platform turning noisy infrastructure alerts into actionable incidents with probable root-cause insights.
* [Moogsoft (Dell Technologies)](https://moogsoft.com) - Enterprise AI-driven observability and AIOps platform specializing in alert noise reduction, algorithmic correlation, and early root-cause isolation.
* [Shoreline.io (NVIDIA)](https://shoreline.io) - Real-time incident automation and fleet remediation platform enabling SREs to debug across clusters and automate recurring root-cause fixes.
* [Resolve AI](https://resolve.ai) - Autonomous AI production engineer that investigates alerts, navigates codebases and live telemetry, and resolves live production incidents.
* [Traversal](https://traversal.com) - Autonomous AI SRE and root-cause investigation platform correlating telemetry, code changes, and system topology to pinpoint complex production root causes.
