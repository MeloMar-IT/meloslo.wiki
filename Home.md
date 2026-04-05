# MeloSlo Comprehensive Documentation

MeloSlo is a powerful, professional Spring Boot application designed to manage **OpenSLO** records. It provides a comprehensive interface for defining, tracking, and analyzing Service Level Objectives (SLOs), Service Level Indicators (SLIs), and Business Services.

## 📑 Table of Contents

1. [Key Features](#-key-features)
2. [Core Concepts](#-core-concepts)
3. [User Guide](#-user-guide)
4. [Predictive Analysis](#-predictive-analysis)
5. [Architecture & Technology](#-architecture--technology)
6. [Developer Guide](#-developer-guide)
7. [License](#-license)

---

## 🚀 Key Features

*   **OpenSLO Management**: Create, read, update, and delete Services, SLIs, and SLOs in a vendor-neutral format.
*   **Predictive Analysis**: Forecast error budget depletion using linear regression and weekly seasonality.
*   **Interactive Dashboard**: Get a real-time overview of your services' health.
*   **PDF Reporting**: Generate compliance-ready annual performance reports with visualization for performance and error budgets.
*   **Alerting & Monitoring**: Integrate with external data sources (e.g., Prometheus) and alerting channels (e.g., Slack).
*   **Access Control**: Role-based access with departmental restrictions for secure multi-tenant management.

---

## 🌟 Core Concepts

To effectively use MeloSlo, it's essential to understand the core concepts of Service Level Objectives (SLOs) and the **OpenSLO** specification.

### What are OpenSLO Records?

**OpenSLO** is an open-source specification for defining SLOs in a common, vendor-neutral format. MeloSlo implements this specification to provide a standard way to manage service reliability across different monitoring and alerting systems.

### Core Entities in MeloSlo

The system is built around four primary entities:

1. **Business Service**: A logical collection of SLOs. It represents a high-level system, application, or component (e.g., "Finance API," "Engineering Frontend").
2. **SLI (Service Level Indicator)**: A metric that measures a specific aspect of a service's performance (e.g., Latency, Availability, Throughput). **Important**: All SLI metric values in MeloSlo are normalized to a range of **0 to 100**.
3. **SLO (Service Level Objective)**: Defines the target performance level (e.g., 99.9%) for an SLI over a rolling window (e.g., last 30 days).
4. **Error Budget**: The amount of unreliability allowed before an SLO is violated (`100% - SLO Target`).

### Status Definitions

| Status | Description |
| :--- | :--- |
| **🟢 Healthy** | Performance is within the target, and the error budget is largely intact. |
| **🟡 Warning** | The error budget is being consumed at a rate that could lead to a breach. |
| **🔴 Breaching** | The current performance has fallen below the target, or the error budget is exhausted. |

---

## 📖 User Guide

The MeloSlo interface is designed for intuitive management of OpenSLO records.

### Navigation

The application features a sidebar providing access to:
- **Dashboard**: High-level health overview.
- **Services/SLOs/SLIs**: Management of OpenSLO records.
- **Data/Alerting Sources**: Integration configurations.
- **Reports**: Annual PDF performance reports.
- **Administrative Tools**: User admin and SQL query tool (Admin only).

### Managing SLO Records

- **Business Services**: Define logical groupings, optionally assigned to departments.
- **SLO Details**: View performance charts, error budget consumption, and predictive trends.

### Access Control & Departments

- **Administrator**: Full system access.
- **Standard User**: Access limited to assigned departments. Users only see records matching their department (e.g., `Finance, Engineering`).

---

## 📈 Predictive Analysis

MeloSlo includes an advanced trend prediction engine designed to forecast when an SLO's error budget will be depleted.

### The Model: Additive Modeling

The engine decomposes data into:
1. **Linear Trend**: A linear regression trajectory of error budget consumption.
2. **Weekly Seasonality**: Adjustments for day-of-week patterns (e.g., weekend traffic spikes).
3. **Residuals**: Refinements based on recent variance.

### Forecast Horizon

MeloSlo provides a **30-day forecast**. If the projected line crosses the 0% threshold, it indicates a likely SLO breach within the next month.

---

## 🏗️ Architecture & Technology

### Technology Stack

- **Backend**: Spring Boot 3.2.0 (Java 17)
- **Database**: H2 Database (In-memory)
- **Security**: Spring Security (RBAC)
- **Reporting**: OpenPDF and JFreeChart

### Core Components

- **OpenSloService**: Central logic and predictive analysis engine.
- **TaskManagementService (The Watchdog)**: Manages async background tasks (e.g., metric collection) and terminates any task exceeding **5 minutes** to ensure stability.
- **Alerting Engine**: Monitors thresholds and triggers notifications (e.g., Slack).

---

## 🚀 Developer Guide

### Setting Up the Environment

1.  **Clone & Build**:
    ```bash
    git clone https://github.com/example/openslo-api.git
    mvn clean install
    ```
2.  **Run**: `mvn spring-boot:run`
3.  **Access**: `http://localhost:8080` (Default: `admin` / `admin`)

### GitFlow Workflow

- `main`: Production state.
- `develop`: Integration branch.
- `feature/*`: Feature development (branch from `develop`).
- `hotfix/*`: Production patches (branch from `main`).

### Testing Strategy

- **Unit Tests**: Services and components.
- **Functional Tests**: E2E features like PDF reporting.
- **Trend Analysis Tests**: Validation of predictive modeling.
- **Run all tests**: `mvn test`

---

## ⚖️ License

MeloSlo is licensed under the [GNU General Public License v3.0](https://github.com/example/openslo-api/blob/main/LICENSE).

> **Disclaimer**: MeloSlo is provided as an open-source project "as is" and on your own risk.
