<div align="center">

# 🧺 Smart Laundry

**Never walk down to a full laundry room again.**

An IoT system for student dorms that shows which washing machines and dryers are free in real time,<br/>and notifies you the moment your laundry is done.

![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)

</div>

---

## 📖 About the project

In student dormitories, residents often carry their laundry down to the laundry room only to find every machine busy. They waste a trip, come back later, and sometimes find the machine still full of someone else's finished laundry.

**Smart Laundry** fixes this. Each washing machine and dryer gets a small IoT sensor that reports its state to the cloud over MQTT. A web app, which students can install on their phone like a normal app (PWA), shows residents in real time how many machines are available and sends them a notification when their cycle ends.

### 💡 The idea in one story

> 🕖 **19:00:** Anna opens the app in her room: **"2 of 6 machines free"**.
> She goes down, loads washer **W3** and taps *"I'm using this machine"*.
>
> 🕖 **19:40:** Her phone buzzes: **"🧺 Your laundry in W3 is done!"**
> She picks it up right away, and W3 shows up as free for the next student.

---

## ✨ Features

| | Feature | Description |
|---|---|---|
| 🟢 | **Live availability** | See which machines are free, running, finished or out of order, updated within seconds. |
| 🔢 | **Free machine counter** | "2 of 6 machines free" at a glance, before you leave your room. |
| 🙋 | **Claim a machine** | Link a running cycle to your account by tapping the machine in the app (or scanning its QR code). |
| 📲 | **Installable app (PWA)** | Add the web app to your phone's home screen and use it like a normal app. No app store needed. |
| 🔔 | **"Laundry done" notification** | Get a push notification on your phone or browser the moment your cycle ends. |
| 📊 | **Usage statistics** | Busiest hours and cycle history, so the dorm can plan maintenance and capacity. |
| 🛠️ | **Admin panel** | Add machines, mark them out of order, see the state of the whole laundry room. |
| 📑 | **Documented REST API** | Every endpoint is described with Swagger / OpenAPI. |

---

## ⚙️ How it works

```mermaid
flowchart LR
    S["📟 Machine sensor<br/>(simulated)"] -- MQTT / TLS --> H["☁️ Azure IoT Hub"]
    H --> F["⚡ Azure Function"]
    F --> D[("🐘 PostgreSQL")]
    A["🚀 REST API<br/>(FastAPI)"] <--> D
    W["📲 Web app (PWA)"] -- HTTPS --> A
    A -- Web Push --> U["📱 Student"]
    U --> W
```

1. **Sense:** a sensor on each machine (current or vibration based) detects whether it is `FREE`, `RUNNING`, `DONE` or `OUT_OF_ORDER`. In this project the sensors are simulated by a Python script.
2. **Send:** the sensor publishes its state over **MQTT** to **Azure IoT Hub**, which authenticates every machine with its own identity.
3. **Process:** an **Azure Function** reacts to each message, updates the machine state and records the wash cycle in **PostgreSQL**.
4. **Notify:** when a machine goes from `RUNNING` to `DONE`, the backend sends a **push notification** to the student who claimed it.
5. **Show:** the **web app (PWA)** calls the **REST API** and shows the live state of the laundry room.

### Machine states

```
  FREE ──(cycle starts)──▶ RUNNING ──(cycle ends)──▶ DONE ──(laundry removed)──▶ FREE

  any state ──(admin)──▶ OUT_OF_ORDER ──(admin, when fixed)──▶ FREE
```

### Example MQTT message

```json
{
  "machineId": "W3",
  "type": "washer",
  "state": "RUNNING",
  "ts": "2026-12-16T19:00:00Z"
}
```

---

## 🏛️ Architecture (C4)

The images below are `.drawio.svg` files: GitHub shows them as pictures, and you can open them in [diagrams.net](https://app.diagrams.net) to edit them. The full two-page model, with the link from System Context to Containers, is in [`docs/architecture/smart-laundry-c4.drawio`](docs/architecture/smart-laundry-c4.drawio).

### System Context

![C4 System Context diagram](docs/architecture/c4-system-context.drawio.svg)

### Containers

![C4 Container diagram](docs/architecture/c4-container.drawio.svg)

---

## 🧰 Tech stack

| Layer | Technology | Why |
|---|---|---|
| **IoT device** | Python simulator (Azure IoT SDK / paho-mqtt) | Easy to run many virtual machines; a real build would use an ESP32 + current sensor. |
| **MQTT broker** | Azure IoT Hub | Managed MQTT with per-device security, TLS and a free tier. |
| **Data processing** | Azure Functions (Python) | Serverless, runs only when a message arrives, native IoT Hub trigger. |
| **Database** | Azure Database for PostgreSQL | Relational data (machines, cycles, users), open source, managed by Azure. |
| **Backend** | Python + FastAPI on Azure App Service | Simple modular monolith with automatic Swagger docs. |
| **Frontend** | HTML / CSS / JavaScript as a PWA (web manifest + service worker) on Azure Storage static website | Installable on phones like an app, lightweight, cheap, no server needed. Follows the web frontend pattern from class. |
| **Notifications** | Web Push (received by the PWA service worker) | Works on Android, desktop and iPhone (iOS 16.4+, when the app is installed) without a native app. |
| **Infrastructure as Code** | Terraform | Whole environment reproducible with one command. |
| **Security** | Azure Key Vault, managed identities, HTTPS / TLS | No secrets in code, encrypted traffic end to end. |

---

## 🔌 API overview

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/machines` | List all machines with their state and the free count |
| `GET` | `/api/machines/{id}` | Details of one machine |
| `POST` | `/api/machines/{id}/claim` | Claim a running machine to get notified |
| `GET` | `/api/cycles` | Wash cycle history |
| `GET` | `/api/stats/usage` | Usage by hour and by machine |
| `POST` | `/api/push/subscribe` | Register a device for notifications |
| `POST` `PUT` `DELETE` | `/api/admin/machines` | Manage machines (admin) |

Full interactive documentation is available at **`/docs`** (Swagger UI) once the API is running.

---

## 📁 Repository structure

This is the planned layout: each folder is added as its task on the roadmap is done.

```
IoT-and--Cloud-Computing/
├── simulator/        # Python script that simulates the machine sensors
├── functions/        # Azure Function: IoT Hub → PostgreSQL
├── api/              # FastAPI backend (REST API + Swagger)
├── frontend/         # Static web app (PWA)
├── database/         # SQL schema and seed data
├── infra/            # Terraform code
└── docs/             # Architecture diagrams, cost estimate
```

---

## 🗺️ Roadmap

- [x] **Task 1:** Business context
- [x] **Task 2:** C4 architecture diagram (System Context + Container): [`docs/architecture/smart-laundry-c4.drawio`](docs/architecture/smart-laundry-c4.drawio)
- [ ] **Task 3:** MQTT broker service (Azure IoT Hub)
- [ ] **Task 4:** IoT device simulator
- [ ] **Task 5:** Data storage (PostgreSQL + ingestion function)
- [ ] **Task 6:** Web server with REST API
- [ ] **Task 7:** Cloud cost calculation
- [ ] **Task 8:** Swagger documentation + frontend
- [ ] **Bonus Task 9:** Infrastructure as Code (Terraform)
- [ ] **Bonus Task 10:** Security

---

## 👥 Team

| 👤 Member |
|---|
| **Freddy Casas Mejia** |
| **Ali Katranci** |
| **Firat Suer** |
