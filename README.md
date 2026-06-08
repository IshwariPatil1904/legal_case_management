# Legal Case Management System ⚖️ Business Management Add-on

A comprehensive Odoo OCA module tailored for law firms, independent lawyers, and legal departments. This application streamlines client onboarding, lawyer assignments, and case progression tracking while offering integrated tools for hearing schedules, document attachments, and invoicing.

---

## 🚀 Key Features

* **Case Lifecycle Management:** Track legal cases smoothly through customizable stages with unique case references.
* **Client & Lawyer Directory:** Centralized management for client profiles, legal counsel assignments, and contact details.
* **Hearing Scheduler:** Integrated calendar system to track court dates, hearings, and legal deadlines.
* **Document Management:** Attach evidence, contracts, pleadings, and legal briefs directly to the relevant case file.
* **Fixed-Fee Invoicing:** Streamlined billing workflow enabling quick invoicing for legal services and retainer fees.
* **Role-Based Security:** Protect sensitive legal data with strictly defined access control lists (ACLs) for lawyers, paralegals, and admins.
* **Reporting & Analytics:** Generate printable case summaries and performance reports with a single click.

---

## 🛠️ Tech Stack & Architecture

* **Framework:** [Odoo](https://www.odoo.com/) (OCA Compliant Structure)
* **Backend:** Python
* **Database:** PostgreSQL
* **Deployment:** Docker & Docker Compose

---

## 📂 Project Structure

```text
legal_case_management/
├── addons/                  # Custom Odoo modules and components
├── odoo-data/               # Persistent storage volume for Odoo data
├── docker-compose.yml       # Docker multi-container orchestrator configuration
└── README.md                # Project documentation
🏁 Getting Started
Prerequisites
Ensure you have the following installed on your local environment:

Docker

Docker Compose

Installation & Deployment
Clone the repository:

Bash
git clone [https://github.com/IshwariPatil1904/legal_case_management.git](https://github.com/IshwariPatil1904/legal_case_management.git)
cd legal_case_management
Spin up the Docker Containers:
Run the following command to download images and start both the Odoo application server and PostgreSQL database in the background:

Bash
docker-compose up -d
Access the Application:
Once the containers are healthy, open your preferred web browser and navigate to:

Plaintext
http://localhost:8069
Initialize Database:
Follow the Odoo onscreen instructions to create a new database. Ensure you navigate to the Apps menu, update the app list, and install the Legal Case Management System module.

🔒 Security & Access Rights
This module enforces secure access controls:

Lawyers/Advisors: Read and write permissions for assigned cases, client communications, and hearings.

Managers/Admins: Full access to financial billing data, system-wide reports, configurations, and user management controls.

🤝 Contributing
Contributions make the open-source community an amazing place to learn, inspire, and create. Any contributions you make are greatly appreciated.

Fork the Project

Create your Feature Branch (git checkout -b feature/AmazingFeature)

Commit your Changes (git commit -m 'Add some AmazingFeature')

Push to the Branch (git push origin feature/AmazingFeature)

Open a Pull Request


---

### 💡 How to add this to your repository:
1. Click the **[Add a README](https://github.com/IshwariPatil1904/legal_case_management/new/main?filename=README.md)** button in the middle of your screen.
2. Paste the Markdown code block above into the text editor.
3. Scroll down and hit the green **Commit changes...** button to save it to your main branch.
