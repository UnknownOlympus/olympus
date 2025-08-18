# Project Olympus

Project Olympus is a microservices-based ecosystem designed to automate data collection, provide real-time information, and generate reports for field service operations. It acts as a powerful internal toolset to enhance the efficiency of field technicians.

---

## 🏛️ Architecture

The system is composed of several specialized microservices, each named after a figure from Greek mythology to reflect its function. They communicate via gRPC and are orchestrated with Docker Compose.

* **`Oracle`** (Telegram Bot)
    * The user-facing Telegram bot that provides an interface for reports, statistics, and real-time data to field technicians.

* **`Hermes`** (gRPC Scraper Service)
    * A gRPC gateway service responsible for scraping and parsing external websites, providing structured data to the rest of the system.

* **`Hephaestus`** (Data Persistence Service)
    * A data orchestration service that consumes data from Hermes, applies business logic, and persists it to the main PostgreSQL database.

* **`Atlas`** (Geocoding Service)
    * A background worker service that enriches task data with geographic coordinates by interacting with external geocoding APIs.

* **`olympus-protos`** (Protobuf Repository)
    * A centralized repository for all gRPC and Protobuf API definitions used across the project.

* **`db-migrator`** (Database migrator)
    * A script that performs database migration.

---

## 🛠️ Tech Stack

* **Backend:** Go (Golang)
* **Database:** PostgreSQL
* **Caching:** Redis
* **API:** gRPC
* **Deployment:** Docker & Docker Compose

---

## 🚀 Getting Started

The entire application stack is designed to be run via Docker Compose.

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/UnknownOlympus/olympus.git
    cd olympus
    ```

2.  **Configure Environment:**
    * Copy the `.env.example` file to `.env`.
    * Fill in the required secrets and configuration variables (database credentials, Telegram token, etc.).

3.  **Run the application:**
    * To start all main services in the background:
        ```bash
        docker compose up -d
        ```