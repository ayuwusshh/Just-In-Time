# **Just InTime**
### **Resilient Proxy-based Testing & Reliability Platform**

**Just InTime** is a **proxy-centric reliability platform** built to ensure that applications are not only **up and running**, but also **behave correctly**.  
Instead of relying only on status codes, Just InTime checks both **system stability** and **business logic correctness** in parallel.

---

## 🔍 **Problem Statement**

In real-world systems, failures are not always obvious.

- **Online but broken** (200 OK, wrong logic)
- **Logically correct but unavailable** (crashes, timeouts)

Most monitoring tools focus on only **one side**.

**Just InTime is designed to handle both.**

---

## 🧠 **Core Idea**

Just InTime is based on a **Dual-Layer Reliability Model**:

### **1. Infrastructure Reliability**

Ensures user requests are served even when services **crash or fail**.

### **2. Business Logic Reliability**

Ensures deployed code actually **matches human-defined requirements**.

---

## 🏗️ **System Architecture Overview**

The platform runs on **two independent but coordinated tracks**.

---

## **Track 1: Infrastructure Reliability (Hard Checks)**

### **Intelligent Proxy**

- Acts as the **entry point** for all incoming traffic
- Routes requests to the **primary backend service**

### **Automatic Fallback**

- Detects **5xx errors, crashes, and timeouts**
- Instantly reroutes traffic to a **secondary or test environment**
- Prevents users from **seeing server failures**

### **Autonomous Monitoring Agent**

- Continuously monitors **request failures and error rates**
- Triggers a **kill-switch** when instability crosses a threshold
- Automatically restores **system stability** without manual action

---

## **Track 2: Business Logic Reliability (Soft Checks)**

### **Requirement-Driven Validation**

- Developers define **business requirements in plain English**
- Requirements describe **expected behavior**, not test cases

### **Automation via n8n**

- Requirement updates trigger **automated workflows**
- Relevant backend code is **fetched dynamically**

### **AI-based Logic Evaluation**

- Code and requirements are sent to the **Gemini API**
- AI checks **semantic alignment** between logic and intent
- Returns a clear **PASS / FAIL** result with reasoning

This ensures the system doesn’t just **run** — it **behaves as expected**.

---

## 🤖 **Business Logic Validation – Implementation Details**

- Requirements are defined through the **dashboard**
- An **n8n workflow** is triggered automatically
- The workflow:
  - Collects **relevant backend source files**
  - Sends the **code and requirements** to the AI validator
- AI evaluates **logical correctness**
- Results are **stored and displayed** in the dashboard

**Outcome:**  
Early detection of **business logic regressions** without writing manual test cases.

---

## 🚦 **Key Features**

### **Zero-Downtime Fallback**

Users are protected from backend failures through **proxy-level rerouting**.

### **Autonomous Kill-Switch**

The system stabilizes itself by **disabling unstable services** when error thresholds are exceeded.

### **Logic-Aware Testing**

Validates **what the code does**, not just whether it responds.

---

## 🛠️ **Tech Stack**

- **Frontend**: React 19, TailwindCSS v4, Vite
- **Proxy Core**: Node.js, Express, Axios
- **Automation**: n8n, Webhooks
- **AI Validation**: Google Gemini 1.5 Flash
- **Microservices**: Node.js (example payment service)

---

## 🚀 **Getting Started**

### **Prerequisites**

- **Node.js (v18+)**
- **n8n** (via npx or global install)
- **Google Gemini API Key**

---

### **Installation**

```bash
git clone <repo-url>
cd ProxyServer
npm install

# Install microservices
cd "Just InTIme" && npm install
cd ../req-backend && npm install
cd ../payment_service && npm install


## 👤 **My Contribution**

- Designed and implemented **n8n-based automation workflows**
- Integrated **Gemini API** for semantic business logic validation
- Built the **autonomous monitoring agent** with kill-switch behavior
- Implemented **proxy-level fallback and error-handling logic**

---

## 🧪 **Use Cases**

- **Safe deployment** of experimental features
- **Preventing silent business logic regressions**
- **Automated validation** of backend changes
- **High-availability systems** with minimal manual monitoring

## Running the Platform
# Start Proxy Core
node server.js

# Start Monitoring Agent
node agent.js

# Start Dashboard
cd "Just InTIme" && npm run dev

# Start Automation Backend
cd req-backend && node server.js

# Start n8n
npx n8n start --tunnel

## 📄 License
Built for innovation.
