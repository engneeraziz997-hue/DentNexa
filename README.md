# DentNexa 🦷🤖

**An AI-Powered Virtual Dental Clinic Assistant for WhatsApp**

DentNexa is an open-source, enterprise-oriented AI assistant designed to automate patient communication and clinic operations through WhatsApp. Powered by **LangGraph**, **FastMCP**, **Pinecone Vector Database**, and **PostgreSQL**, DentNexa provides an intelligent conversational experience in Arabic under the virtual assistant identity **"Sia" (سيا)**.

The system is designed to help dental clinics manage patient inquiries, retrieve clinic information, handle appointments, maintain patient profiles, and escalate conversations to human receptionists when necessary.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Environment Configuration](#environment-configuration)
- [Knowledge Base Ingestion](#knowledge-base-ingestion)
- [Running the Application](#running-the-application)
- [Available MCP Tools](#available-mcp-tools)
- [Database Support](#database-support)
- [Appointment Management](#appointment-management)
- [Human Escalation](#human-escalation)
- [Security Considerations](#security-considerations)
- [Healthcare and AI Safety](#healthcare-and-ai-safety)
- [Background Tasks](#background-tasks)
- [Troubleshooting](#troubleshooting)
- [Testing](#testing)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

---

## Overview

Dental clinics handle a wide range of repetitive administrative tasks, including answering patient questions, explaining treatment prices, checking insurance policies, managing appointments, and sending appointment reminders.

DentNexa aims to simplify these workflows through an AI-powered virtual assistant integrated with WhatsApp.

The assistant, named **Sia**, is designed to:

- Communicate with patients in friendly, clear Arabic.
- Retrieve clinic information through Retrieval-Augmented Generation (RAG).
- Answer questions about available services, prices, and insurance policies.
- Provide general dental information from the clinic's configured knowledge base.
- Book, reschedule, and cancel appointments.
- Update patient profiles.
- Transfer conversations to human receptionists.
- Send automated appointment reminders.
- Maintain conversation context through persistent sessions.

### Project Goals

1. Automate routine patient communication.
2. Reduce the administrative workload of reception staff.
3. Improve access to clinic information.
4. Simplify appointment management.
5. Maintain conversation continuity across patient interactions.
6. Provide a clear escalation path from AI assistance to human support.

---

## Key Features

### 1. WhatsApp Business Integration

DentNexa is designed to communicate with patients through the WhatsApp Business Platform using Meta's API.

Key capabilities include:

- Receiving incoming patient messages.
- Processing conversational requests.
- Generating Arabic responses.
- Sending formatted WhatsApp messages.
- Connecting patient conversations to the AI agent.

The WhatsApp integration requires valid Meta credentials and a properly configured webhook.

### 2. Retrieval-Augmented Generation (RAG)

DentNexa uses a RAG architecture to retrieve relevant clinic information before generating responses.

The knowledge retrieval pipeline is built around:

- **Pinecone** for vector storage and similarity search.
- **OpenAI Embeddings (`text-embedding-3-small`)** for vector representation.
- Clinic knowledge documents containing information such as prices, services, insurance policies, and general dental guidance.

The RAG workflow:

1. Receive a patient question.
2. Convert the question into an embedding.
3. Search the Pinecone index for relevant information.
4. Retrieve matching knowledge entries.
5. Provide the retrieved context to the AI agent.
6. Generate a response grounded in the available clinic information.

### 3. Appointment Management

The system provides tools for managing patient appointments:

- Booking new appointments.
- Rescheduling existing appointments.
- Cancelling appointments.
- Checking appointment conflicts.
- Retrieving the current time through a dedicated tool.

Appointment operations are handled through the MCP tool layer and the configured database adapter.

### 4. Automated Appointment Reminders

DentNexa includes an appointment reminder workflow designed to notify patients through WhatsApp before their scheduled appointments.

The configured reminder interval is **24 hours before the appointment**.

The reminder workflow is associated with the background task:

`appointment_reminder_task`

Successful delivery depends on the application's runtime configuration, database availability, and WhatsApp API credentials.

### 5. Human Escalation

DentNexa supports transferring conversations to a human receptionist through the `escalate_to_human` tool.

Escalation is intended for situations such as:

- A patient explicitly requests human assistance.
- A request requires receptionist intervention.
- The AI cannot confidently handle a complex inquiry.
- A situation requires additional clarification or manual review.

### 6. Persistent Conversation Sessions

The application is designed to preserve conversation context and previous messages through persistent sessions.

This allows the agent to maintain continuity when handling returning patient conversations.

### 7. Flexible Database Support

DentNexa includes a database adapter supporting:

- SQLite for local development and lightweight deployments.
- PostgreSQL for production-oriented environments.

The selected database configuration is controlled through the application's environment settings.

---

## System Architecture

DentNexa follows a decoupled architecture that separates conversational orchestration, external tools, and shared data services.

### High-Level Architecture

```mermaid
flowchart TD
    Patient[Patient]
    WhatsApp[WhatsApp Business API]
    Webhook[FastAPI Webhook]
    Agent[LangGraph AI Agent]
    MCPClient[MCP Client]
    MCPServer[FastMCP Tool Server]

    RAG[Pinecone RAG Engine]
    OpenAI[OpenAI Embeddings and AI Models]
    Database[(PostgreSQL / SQLite)]
    Background[Background Tasks]
    Receptionist[Human Receptionist]

    Patient <--> WhatsApp
    WhatsApp <--> Webhook
    Webhook <--> Agent

    Agent <--> MCPClient
    MCPClient <--> MCPServer

    MCPServer <--> RAG
    RAG <--> Pinecone[(Pinecone Vector Index)]
    RAG <--> OpenAI

    MCPServer <--> Database
    Agent <--> Database

    Background --> Database
    Background --> WhatsApp

    MCPServer --> Receptionist
```

### Architecture Components

#### 1. Application Layer — `src/app`

The application layer manages the conversational workflow and communication with WhatsApp.

Main responsibilities:

- LangGraph `StateGraph` orchestration.
- Conversation state management.
- Persistent session handling.
- WhatsApp message processing.
- Background task coordination.
- Communication with the MCP server.

Important files:

| File | Responsibility |
|---|---|
| `agent.py` | LangGraph agent and background task definitions |
| `main.py` | FastAPI application and webhook handling |
| `whatsapp.py` | WhatsApp message formatting and delivery |
| `mcp_client.py` | MCP client used to communicate with tools |

#### 2. MCP Tool Layer — `src/dentnexa_mcp`

The MCP layer exposes clinic operations as structured tools through FastMCP.

It separates the AI agent's decision-making from the execution of application operations.

Main file:

- `server.py` — FastMCP server and clinic tool definitions.

#### 3. Shared Services Layer — `src/shared`

The shared layer contains reusable infrastructure and data services.

| File | Responsibility |
|---|---|
| `db.py` | PostgreSQL and SQLite database adapter |
| `rag.py` | Pinecone-based retrieval engine |
| `ingest_kb.py` | Knowledge base ingestion and indexing |
| `models.py` | Pydantic data models |

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| LangGraph | AI agent orchestration and state management |
| FastMCP | Exposing application capabilities as MCP tools |
| FastAPI | Webhook and HTTP application layer |
| OpenAI API | AI model and embedding integration |
| `text-embedding-3-small` | Text embedding generation |
| Pinecone | Vector database and semantic retrieval |
| PostgreSQL | Production-oriented relational database |
| SQLite | Local and lightweight database support |
| Pydantic | Data models and validation |
| WhatsApp Business Platform | Patient communication channel |
| `uv` | Python dependency and project management |

---

## Project Structure

```text
DentNexa/
│
├── data/
│   ├── knowledge_base/
│   │   └── clinic_faq.json
│   │
│   └── dentnexa_app.db
│
├── src/
│   │
│   ├── app/
│   │   ├── agent.py
│   │   ├── main.py
│   │   ├── whatsapp.py
│   │   └── mcp_client.py
│   │
│   ├── dentnexa_mcp/
│   │   └── server.py
│   │
│   └── shared/
│       ├── db.py
│       ├── rag.py
│       ├── ingest_kb.py
│       └── models.py
│
├── .env
├── example.env
├── pyproject.toml
└── README.md
```

### Important Directories

- `data/knowledge_base/`: Contains the clinic knowledge base files.
- `src/app/`: Contains the conversational agent and WhatsApp application.
- `src/dentnexa_mcp/`: Contains the MCP server and exposed tools.
- `src/shared/`: Contains shared database, RAG, ingestion, and data model components.

**Note:** The `.env` file contains local configuration and secrets. It should not be committed to version control.

---

## Prerequisites

Before installing DentNexa, make sure the following are available:

- Python version compatible with the project's `pyproject.toml`.
- `uv` package manager.
- Git.
- An OpenAI API key.
- A Pinecone account and configured index.
- Meta WhatsApp Business Platform credentials.
- PostgreSQL, if using PostgreSQL instead of SQLite.

You will also need access to the relevant services and permissions for the integrations you intend to enable.

---

## Installation

### 1. Clone the Repository

```bash
git clone git@github.com:oxi-p/DentNexa.git
cd DentNexa
```

### 2. Install Dependencies

Install the project dependencies using `uv`:

```bash
uv sync
```

### 3. Configure Environment Variables

Create your local environment file from the example:

```bash
cp example.env .env
```

On Windows Command Prompt, you can use:

```cmd
copy example.env .env
```

### 4. Configure External Services

Open `.env` and provide the credentials and configuration required by the integrations.

Refer to the next section for the main environment variables.

---

## Environment Configuration

DentNexa relies on environment variables to configure external services and database connectivity.

The following variables are identified by the project documentation:

| Variable | Description |
|---|---|
| `OPENAI_API_KEY` | OpenAI API authentication key |
| `PINECONE_API_KEY` | Pinecone API authentication key |
| `PINECONE_INDEX_NAME` | Name of the Pinecone vector index |
| `DATABASE_URL` | Database connection URL |
| `POSTGRES_HOST` | PostgreSQL server hostname |
| `META_ACCESS_TOKEN` | Meta WhatsApp API access token |
| `META_PHONE_NUMBER_ID` | WhatsApp Business phone number ID |

### Example Configuration

The following is an illustrative configuration template. Use the actual variable names and required values defined in your `example.env` and application code.

```env
# OpenAI
OPENAI_API_KEY=your_openai_api_key

# Pinecone
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_INDEX_NAME=your_pinecone_index

# Database
DATABASE_URL=your_database_connection_url
POSTGRES_HOST=your_postgres_host

# Meta WhatsApp Business API
META_ACCESS_TOKEN=your_meta_access_token
META_PHONE_NUMBER_ID=your_phone_number_id
```

**Important:**

- Do not publish API keys or access tokens.
- Do not commit `.env` to Git.
- Use the actual configuration expected by the application.
- Configure the database connection according to the selected database backend.

---

## Knowledge Base Ingestion

DentNexa uses a clinic knowledge base to provide relevant answers through its RAG pipeline.

The supplied project structure includes:

```text
data/
└── knowledge_base/
    └── clinic_faq.json
```

The knowledge base is intended to contain information such as:

- Clinic services.
- Treatment prices.
- Insurance policies.
- Frequently asked questions.
- General dental guidance.

### Ingest Knowledge into Pinecone

After configuring the OpenAI and Pinecone credentials, run:

```bash
uv run src/shared/ingest_kb.py
```

This script is responsible for processing the knowledge base and uploading its indexed content to Pinecone.

The resulting vector index is used by the RAG engine to retrieve relevant information during patient conversations.

**Before ingestion:** Ensure that the knowledge base contains accurate, clinic-approved information and that the Pinecone index is configured for the embedding model used by the project.

---

## Running the Application

Start the application using the configured `uv` command:

```bash
uv run server
```

This command is intended to launch the configured application entry point, including the webhook and MCP-related services according to the project's runtime configuration.

The exact behavior of this command depends on the entry-point definitions in `pyproject.toml`.

### Integration Requirements

For a working WhatsApp deployment, make sure that:

1. The application can access the configured OpenAI API.
2. The Pinecone index is available.
3. The selected database is accessible.
4. Meta WhatsApp credentials are valid.
5. The WhatsApp webhook is configured to reach the application.
6. The application is running in an environment reachable by the required external services.

---

## Available MCP Tools

DentNexa exposes clinic operations through FastMCP.

The documented tools include:

| Tool | Purpose |
|---|---|
| `search_knowledge_base` | Search the clinic knowledge base using RAG |
| `escalate_to_human` | Transfer a conversation to a human receptionist |
| `send_appointment_reminders` | Trigger appointment reminder processing |
| `book_appointment` | Book a new appointment |
| `cancel_appointment` | Cancel an existing appointment |
| `reschedule_appointment` | Change an existing appointment |
| `update_patient_profile` | Update patient information |
| `get_current_time` | Retrieve the current time |

These tools provide the operational interface between the LangGraph agent and the clinic's application services.

---

## Database Support

DentNexa includes a database adapter in:

```text
src/shared/db.py
```

The adapter is designed to support two database backends.

### SQLite

SQLite is suitable for local development and lightweight deployments.

The supplied project structure includes:

```text
data/dentnexa_app.db
```

### PostgreSQL

PostgreSQL is supported for production-oriented database deployments.

Connection configuration is provided through the application's environment variables.

### Database Configuration Considerations

When configuring either backend:

- Ensure that the application uses the correct database connection settings.
- Keep database credentials outside the source code.
- Back up important patient and appointment data.
- Use appropriate database access permissions.
- Verify that database operations are reliable before deploying the system.

The exact database schema and migration workflow should be documented alongside the implementation.

---

## Appointment Management

Appointment operations are exposed through dedicated MCP tools.

### Supported Operations

**Book an appointment**

```text
book_appointment
```

Creates a new appointment for a patient.

**Reschedule an appointment**

```text
reschedule_appointment
```

Changes the scheduled time of an existing appointment.

**Cancel an appointment**

```text
cancel_appointment
```

Cancels an existing appointment.

### Conflict Prevention

The project description specifies that appointment management checks for scheduling conflicts.

A reliable appointment workflow should validate:

- The requested appointment time.
- Existing appointments.
- The selected time slot's availability.
- The patient's appointment details.
- The final database operation.

The actual validation rules and transaction behavior depend on the implementation.

---

## Human Escalation

DentNexa is designed to support human intervention through:

```text
escalate_to_human
```

This tool provides a mechanism for transferring a conversation from the AI assistant to the clinic's reception team.

Human escalation is particularly important when:

- A patient asks to speak with a person.
- The request requires manual administrative action.
- The assistant cannot find reliable information.
- A patient raises a concern that should be reviewed by clinic staff.

A production deployment should define how receptionists receive escalation requests and how conversation ownership is transferred.

---

## Security Considerations

DentNexa integrates external APIs and handles patient-related information. Security should therefore be considered throughout deployment and operation.

The project documentation identifies HMAC-based webhook verification in:

```text
src/app/main.py
```

Additional deployment considerations include:

- Keep API keys and access tokens in environment variables or a secure secrets manager.
- Verify incoming webhook signatures.
- Use HTTPS for externally accessible webhook endpoints.
- Restrict database access.
- Avoid logging sensitive patient information unnecessarily.
- Apply appropriate authentication and authorization controls.
- Protect backups and database files.
- Review external service permissions regularly.

These additional items are security recommendations and should not be interpreted as confirmation that every control is already implemented.

---

## Healthcare and AI Safety

DentNexa is an administrative and informational assistant for dental clinics. It should not replace qualified dental professionals.

For safe deployment:

- Medical information should come from clinic-approved and reviewed sources.
- The assistant should not present general information as a personalized diagnosis.
- Patients with urgent symptoms or potentially serious conditions should be directed to appropriate professional care.
- Uncertain or complex medical questions should be escalated to qualified clinic staff.
- Treatment decisions must remain under the responsibility of licensed dental professionals.
- Patient information should be handled according to applicable privacy and healthcare regulations.

The clinic should review the assistant's responses and escalation policies before making the system available to patients.

---

## Background Tasks

The application description identifies two background tasks in the agent layer:

| Task | Intended responsibility |
|---|---|
| `appointment_reminder_task` | Process appointment reminders |
| `conversation_cleanup_task` | Perform conversation cleanup |

The reminder workflow is designed to send WhatsApp notifications 24 hours before scheduled appointments.

For production use, background tasks should be monitored to ensure that failures, duplicate reminders, and interrupted executions are handled appropriately.

---

## Troubleshooting

| Problem | Things to Check |
|---|---|
| OpenAI authentication failure | Verify `OPENAI_API_KEY` and API access |
| Pinecone connection failure | Check `PINECONE_API_KEY`, index name, and index availability |
| Missing knowledge retrieval results | Confirm that ingestion completed and the index contains the expected vectors |
| Database connection failure | Review `DATABASE_URL` or PostgreSQL configuration |
| WhatsApp message delivery failure | Verify Meta credentials, phone number ID, and API permissions |
| Webhook requests are not received | Check webhook configuration, public reachability, and signature verification |
| MCP tools are unavailable | Confirm that the MCP server is running and the client connection is configured |
| Appointment operations fail | Review database connectivity, appointment data, and scheduling validation |
| Reminder messages are not sent | Check the background task, appointment records, and WhatsApp integration |

For additional debugging, inspect the application logs and the configuration of the relevant external service.

---

## Testing

The supplied project description does not specify an automated test suite or provide test execution results.

Before production deployment, the following testing areas are recommended:

| Test Area | Suggested Validation |
|---|---|
| Agent workflow | Verify conversation routing and state transitions |
| RAG retrieval | Confirm that relevant clinic information is retrieved |
| WhatsApp integration | Test incoming and outgoing messages |
| MCP tools | Validate tool inputs, outputs, and error handling |
| Appointment management | Test booking, rescheduling, cancellation, and conflicts |
| Database adapter | Test SQLite and PostgreSQL connectivity and operations |
| Human escalation | Verify that escalation requests reach the reception workflow |
| Background tasks | Validate reminder scheduling and conversation cleanup |
| Webhook security | Test signature verification and invalid requests |

These are recommended validation areas, not a claim that the tests have already been implemented or passed.

---

## Roadmap

Potential future improvements include:

- Expanded appointment availability and scheduling workflows.
- More advanced receptionist handoff and conversation ownership.
- Improved patient session management.
- Detailed monitoring and operational logging.
- More comprehensive automated testing.
- Enhanced knowledge base management.
- Additional reporting and clinic analytics.
- Improved deployment and background task reliability.
- Expanded privacy and security controls.

The roadmap represents potential development directions rather than confirmed existing features.

---

## Contributing

Contributions are welcome.

If you would like to contribute:

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Test the affected functionality.
5. Submit a pull request with a clear description of the changes.

For significant changes, consider opening an issue first to discuss the proposed implementation.

---

## License

DentNexa is distributed under the **MIT License**.

See the `LICENSE` file in the repository for the full license text.

---

## Author

**Abdulaziz Alzomor**

AI Systems & Backend Developer

- **GitHub:** [engneeraziz997-hue](https://github.com/engneeraziz997-hue)
- **LinkedIn:** [Abdulaziz Alzomor](https://www.linkedin.com/in/abdulaziz-alzomor-859022424)
- **Email:** engneeraziz997@gmail.com

---

<p align="center">
  <strong>DentNexa — Intelligent Dental Clinic Assistance.</strong>
  <br />
  Powered by AI. Designed for Better Patient Communication.
</p>
