# 🚀 Smart API Test Pilot

A lightweight **FastAPI + Jinja2** web interface that seamlessly connects to your existing backend testing framework. Upload Swagger documents, generate test cases, and run automated API tests through an intuitive UI — all without modifying your backend logic.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Requirements](#-requirements)
- [Installation](#-installation)
- [Project Structure](#-project-structure)
- [Usage](#-usage)
- [API Routes](#-api-routes)
- [Allure Reports](#-allure-reports)
- [Troubleshooting](#-troubleshooting)
- [Customization](#-customization)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🧠 Overview

The Smart API Test Runner UI serves as a frontend bridge to your backend automation logic in `backend_interface.py`. It seamlessly invokes the following backend functions:

- `__upload_swagger_document()` - Process and store Swagger/OpenAPI documents
- `__generate_testcases_for_every_endpoint()` - Auto-generate comprehensive test cases
- `__run_only_positive_flow()` - Execute positive scenario tests
- `__execute_all_test_cases_differnt_endpoint()` - Run complete test suites

This architecture allows you to maintain your backend independently while the UI provides an intuitive testing interface.

---
## 🔐 Authorization Support
Currently designed for single authorization APIs. The framework is optimized to work with APIs that use a single authentication method across all endpoints, such as:

Bearer Token authentication

⚠️ Note: Multiple authorization schemes or endpoint-specific auth configurations are not currently supported.

## ✨ Features

- **📤 Swagger Upload** - Import OpenAPI/Swagger JSON documents with one click
- **🧪 Test Case Generation** - Automatically generate test cases for all API endpoints
- **✅ Positive Flow Testing** - Run happy-path scenarios quickly
- **🔄 Comprehensive Testing** - Execute all test cases across all endpoints
- **📊 Real-time Feedback** - View status messages and results instantly
- **📈 Allure Integration** - Generate beautiful, detailed allure test reports
- **📈 AI Reports** - Generate beautiful, detailed AI analyzed test reports
- **🎨 Modern UI** - Clean, responsive interface built with Jinja2 templates

---

## ⚙️ Requirements

- **Python** 3.10 or higher
- **pip** package manager
- **database configurations**("host", "port", "database", "password")
- **Gemini Api key**



---

## 🔧 Installation

### 1️⃣ Clone the Repository

```bash
git clone <repository-url>
cd SMARTAPI_TESTINGFRAMEWORK/GATEKEEPERS
```

### 2️⃣ Create Virtual Environment

```bash
python -m venv .venv
```

**Activate the virtual environment:**

**Windows (PowerShell):**
```bash
.venv\Scripts\Activate.ps1
```

**Windows (CMD):**
```bash
.venv\Scripts\activate.bat
```

**Mac/Linux:**
```bash
source .venv/bin/activate
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

**Or install manually:**
```bash
pip install fastapi uvicorn jinja2 allure-pytest
```

> ⚠️ **Note:** Ensure you install any additional packages required by your `backend_interface.py`

---

## 📁 Project Structure

```
SMARTAPI_TESTINGFRAMEWORK/
└── GATEKEEPERS/
    ├── .env                          # Environment configuration
    ├── sat_core/                     # Core testing modules
    │   ├── static/
    │   │   ├── allure-report/       # Generated HTML reports
    │   │   └── allure-results/      # Test execution results
    │   ├── ai_client.py
    │   ├── ai_reports_service.py
    │   ├── call_api.py
    │   ├── config.py
    │   ├── db_utils.py
    │   ├── fetch_endpoints.py
    │   ├── generate_test_cases.py
    │   ├── global_state.py
    │   ├── initialize_database.py
    │   ├── insert_apis_into_db.py
    │   ├── order_testcases.py
    │   ├── parse_swagger_file.py
    │   ├── persist_test_cases.py
    │   ├── plan_execution_order.py
    │   ├── reporting.py
    │   ├── run_positive_flow.py
    │   └── validate_test_cases.py
    ├── static/                       # Web UI assets
    │   ├── allure-report/
    │   └── allure-results/
    ├── templates/                    # Jinja2 HTML templates
    │   ├── base.html
    │   └── index.html
    ├── backend_interface.py          # Backend function interface
    ├── console.logger.py             # Logging utilities
    ├── main.py                       # FastAPI application entry point
    ├── README.md                     # This file
    ├── requirements.txt              # Python dependencies
    └── swagger.json                  # Uploaded Swagger document
```

---

## 🚀 Usage

### Start the Application

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Then open your browser at: **http://localhost:8000**

### UI Workflow

| Tab | Description | Backend Function |
|-----|-------------|------------------|
| **Swagger Upload** | Upload a Swagger/OpenAPI JSON document (saved as `swagger.json`) | `__upload_swagger_document()` |
| **Generate Testcases** | Automatically generate test cases for every endpoint | `__generate_testcases_for_every_endpoint()` |
| **Positive Tests** | Execute only the positive flow test cases | `__run_only_positive_flow()` |
| **All Tests** | Run all test cases across all endpoints | `__execute_all_test_cases_differnt_endpoint()` |
| **Latest Messages** | Display status messages after each action | — |

### Typical Test Flow

1. **Upload** your Swagger/OpenAPI JSON document
2. **Generate** test cases for all endpoints
3. **Run Positive** tests to validate happy paths
4. **Run All Tests** for comprehensive coverage
5. **View Reports** in the Allure section and in the AI Analyzer

---

## 🌐 API Routes

| Route | Method | Description |
|-------|--------|-------------|
| `/` | GET | Render the main UI |
| `/upload-swagger` | POST | Upload and save `swagger.json`, trigger upload function |
| `/generate-testcases` | POST | Generate test cases and show confirmation |
| `/run-positive` | POST | Run positive test flow |
| `/run-all-tests` | POST | Run all endpoint test cases |

---

## 📊 Allure Reports

### Setup Allure

1. **Install Allure Python dependencies:**
   ```bash
   pip install allure-pytest
   ```

2. **Install Allure command-line tool:**
   
   **Windows (Scoop):**
   ```bash
   scoop install allure
   ```
   
   **Mac (Homebrew):**
   ```bash
   brew install allure
   ```
   
   **Linux:**
   ```bash
   sudo apt-add-repository ppa:qameta/allure
   sudo apt-get update
   sudo apt-get install allure
   ```

3. **Verify installation:**
   ```bash
   allure --version
   ```

### Configure Allure Path

Update the Allure executable path in `main.py`:

**Windows:**
```python
allure_exe = r"C:\Users\<username>\AppData\Roaming\npm\allure.cmd"
```

**Mac/Linux:**
```python
allure_exe = "/usr/local/bin/allure"
```

### View Reports

Reports are generated in:
- **Results:** `sat_core/static/allure-results/`
- **HTML Report:** `sat_core/static/allure-report/`

Access reports via the UI or open `allure-report/index.html` directly in your browser.

---

## 🛠️ Troubleshooting

| Issue | Possible Cause | Solution |
|-------|----------------|----------|
| `ImportError: cannot import name 'backend_interface'` | Missing or misnamed file/function | Ensure `backend_interface.py` exists and contains the correct function names |
| `PermissionError: [Errno 13] Permission denied: 'swagger.json'` | File access issue | Run with admin privileges or update file path in `main.py` |
| `ModuleNotFoundError` | Missing dependencies | Run `pip install -r requirements.txt` |
| `Address already in use` | Port 8000 is occupied | Change port: `uvicorn main:app --port 8001` |
| Allure reports not generating | Allure not installed or wrong path | Verify installation and update path in `main.py` |

### Configuration Notes

- Ensure your `backend_interface.py` reads `swagger.json` from the project root
- Keep database and configuration settings in your `config.py` file
- Verify all environment variables are properly configured before running

---

## 🎨 Customization

### Styling
- **CSS:** Modify `static/styles.css`
- **Templates:** Edit `templates/base.html` and `templates/index.html`

### Backend
- **Routes:** Update `main.py`
- **Testing Logic:** Modify files in `sat_core/`

### Configuration
- **Environment:** Edit `config.py` file
- **Ports/Hosts:** Update `uvicorn` command

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Authors

**Gatekeepers Team**  
*Empowering API validation through automation and intuitive design*

---

## 📞 Support

For issues, questions, or feature requests, please open an issue on GitHub or contact the Gatekeepers team.

---

**Happy Testing! 🎉**