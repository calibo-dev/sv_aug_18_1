# NOTE

- This document is provided as a **starter template only**.
- Customers must review, update, and validate this content to ensure it meets their **functional, security, compliance, and operational requirements** before deployment.

# CrewAI Sales Insight Template
![Python](https://img.shields.io/badge/Python-black?logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-black?logo=fastapi)
![Uvicorn](https://img.shields.io/badge/Uvicorn-black?logo=uvicorn)
![CrewAI](https://img.shields.io/badge/CrewAI-black?logo=crewai)
![uv](https://img.shields.io/badge/uv-black?logo=astral)
![Docker](https://img.shields.io/badge/Docker-black?logo=docker)
![Helm](https://img.shields.io/badge/Helm-black?logo=helm)

## Overview
This multi-agent system enables management users to obtain accurate, secure, and business-friendly sales insights from natural language queries without requiring SQL knowledge. It enforces RBAC to prevent unauthorized data exposure, supports complex sales analyses including aggregations, comparisons, trends, rankings, and period-over-period performance, and ensures all database queries are logged for auditability and observability.

## Agents
- **Query Understanding Agent** – *Role*: Natural Language Query Interpreter. *Task*: Interpret natural language sales-related queries from management users, identify required sales metrics, dimensions, filters, and analysis types, and detect any ambiguities or missing details while enforcing authorized field access. *Outputs*: `structured_query_specification`.
- **Authorization and Query Generation Agent** – *Role*: Secure Query Builder and RBAC Enforcer. *Task*: Validate structured query specifications against RBAC policies, generate secure SQL queries limited to authorized tables/schemas/columns, and prepare queries with audit logging metadata. *Outputs*: `secure_sql_query`, `audit_log_metadata`.
- **Query Execution and Audit Agent** – *Role*: Database Query Executor and Audit Logger. *Task*: Execute secure SQL queries, ensure executions are logged for audit and observability, handle failures or incomplete data gracefully, and return raw query results. *Outputs*: `raw_query_results`, `execution_status`.
- **Insight Generation Agent** – *Role*: Business-Friendly Insight Generator. *Task*: Transform raw query results into clear, concise, and business-friendly natural language insights (including supporting numbers and assumptions) that management users can act on. *Outputs*: `natural_language_insight_response`.

## Topology
- Query Understanding Agent → Authorization and Query Generation Agent (sync)
- Authorization and Query Generation Agent → Query Execution and Audit Agent (sync)
- Query Execution and Audit Agent → Insight Generation Agent (sync)

## Assumptions
- Management users are authenticated and their roles are reliably provided to enforce RBAC.
- The sales database schema and RBAC policies are well-defined and accessible to the Authorization and Query Generation Agent.
- Natural language queries are in English and pertain only to authorized sales data domains.
- Audit logging infrastructure is available and integrated with query execution processes.
- Complex analyses such as aggregations, comparisons, trends, rankings, and period-over-period performance can be expressed in SQL within authorized scopes.

## Known Risks
- Ambiguous or incomplete natural language queries may lead to incorrect or suboptimal insights without sufficient clarification.
- RBAC enforcement errors could result in unauthorized data exposure if validation is incomplete or bypassed.
- Query execution failures or data incompleteness may reduce insight accuracy or require manual intervention.
- Audit logs may not capture all query execution details if logging integration fails, impacting compliance.
- Changes in database schema or RBAC policies without synchronized updates to agents could cause authorization or query generation errors.
