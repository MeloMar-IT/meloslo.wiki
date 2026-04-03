### GitHub Wiki Page: MeloSlo

This Wiki page provides a comprehensive guide to the **MeloSlo** application, a Spring Boot-powered platform for managing Service Level Objectives (SLOs) using the [OpenSLO](https://openslo.com/) specification.

---

### 🏠 Home

**MeloSlo** is a professional interface for creating, monitoring, and managing OpenSLO records. It allows teams to define Services, SLIs (Service Level Indicators), and SLOs in a vendor-neutral format, calculate error budgets, and generate performance reports.

#### Key Features
- **OpenSLO Compliance**: Full support for `Service`, `SLI`, `SLO`, `DataSource`, and `AlertingSource` kinds.
- **Dynamic Dashboard**: Real-time overview of service health (Healthy, Warning, Breaching).
- **Automated Metric Collection**: Scheduled fetching from data sources like Prometheus, Datadog, and more.
- **Error Budget Tracking**: Automatic calculation of reliability based on a 30-day rolling window.
- **Compliance Reporting**: Generate PDF annual performance reports with automated data-gap handling.
- **Role-Based Access**: Manage users and restrict access by department (e.g., Finance, Engineering).

---

### 🚀 Getting Started

#### Prerequisites
- **Java**: JDK 17 or higher (Java 21+ recommended).
- **Build Tool**: Maven 3.x.
- **Database**: H2 (In-memory, included by default for demo purposes).

#### Default Credentials
| User Type | Username | Password | Access Level |
| :--- | :--- | :--- | :--- |
| **Administrator** | `admin` | `admin` | Full System Access |
| **Test User** | `testuser` | `testuser` | Finance & Engineering Departments |

---

### 📚 Core Concepts

MeloSlo is built around four primary OpenSLO entities:

1.  **Service**: A logical grouping of SLOs representing a system or component.
2.  **SLI (Service Level Indicator)**: A quantitative measure of some aspect of the level of service (e.g., Latency, Availability). **Note**: Values must be between 0 and 100.
3.  **SLO (Service Level Objective)**: A target value or range of values for an SLI (e.g., 99.9% availability).
4.  **Error Budget**: The "slack" allowed before an SLO is violated. MeloSlo calculates this as:
    - **Healthy** (Green): Budget ≥ 25%
    - **Warning** (Yellow): Budget 0% - 25%
    - **Breaching** (Red): Budget < 0%

---

### 🛠 Features & Tools

#### 📊 Dashboard
Provides a high-level summary of all managed services and their current SLO statuses.

#### 📈 Reports
Generate annual PDF reports for one or more Services/SLOs. Reports include:
- 365-day performance trends.
- Remaining error budget.
- Visual performance graphs with compliance highlighting.

#### 🔔 Alerting
Configure `AlertingSource` records (e.g., Slack Webhooks) to receive notifications when an SLO enters a **Breaching** state.
- **Payload Variables**: `${SLO_NAME}`, `${SLO_STATUS}`, `${SLO_VALUE}`.
- **Anti-Spam**: Alerts are limited to once every 6 hours per SLO.

#### 🔍 Query Tool (Admin Only)
Execute raw `SELECT` SQL queries against the internal H2 database to inspect table structures (`OPEN_SLO`, `SLI_METRIC`, `USER`) and raw data.

---

### 🔌 API Reference

The MeloSlo REST API is available under `/api/v1`.

| Endpoint | Method | Description |
| :--- | :--- | :--- |
| `/api/v1/openslo` | `GET` | Retrieve all OpenSLO records. |
| `/api/v1/openslo/{id}` | `GET` | Get details for a specific record. |
| `/api/v1/openslo/dashboard-stats` | `GET` | Summary stats for the dashboard. |
| `/api/v1/metrics` | `POST` | Manually record a new metric value. |
| `/api/v1/database/query` | `POST` | Execute SQL (Admin only). |

---

### 🖥️ Technical Stack
- **Backend**: Spring Boot 3.x, Java, Maven.
- **Frontend**: Vue.js 3, Tailwind CSS, ApexCharts.
- **Persistence**: H2 Database (JPA/Hibernate).
- **Specification**: OpenSLO v1 (YAML/JSON).