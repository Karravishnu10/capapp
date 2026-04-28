# 🚀 CAP Application Shopping portal  (capapp)

A full-stack **SAP Cloud Application Programming Model (CAP)** application built with Node.js, featuring an Orders management domain, XSUAA-based security, and a SAPUI5 web frontend — ready for deployment on **SAP Business Technology Platform (BTP)**.

---

## 📁 Project Structure

---

## 🚀 Tech Stack

| Layer        | Technology                                      |
|--------------|-------------------------------------------------|
| Frontend     | HTML5, JavaScript, SAPUI5 / Fiori Elements      |
| Backend      | Node.js + SAP CAP (CDS Services)                |
| Data Model   | CAP CDS + SQLite (local) / HANA (production)    |
| Security     | XSUAA (SAP BTP Authorization & Trust Mgmt)      |
| Deployment   | SAP BTP Cloud Foundry + MTA Build Tool          |

---

## ✨ Features

- 📦 Orders domain model with full CRUD via OData API
- 🔐 XSUAA-based authentication and role management
- 🌐 SAPUI5 web frontend in the `webapp/` folder
- 🗄️ SQLite for local development; ready for SAP HANA on BTP
- ☁️ MTA-based deployment to SAP BTP Cloud Foundry

---

## 🛠️ Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher)
- [SAP CAP CLI](https://cap.cloud.sap/docs/get-started/) — install with:
```bash
  npm install -g @sap/cds-dk
```
- [MTA Build Tool](https://github.com/SAP/cloud-mta-build-tool) (for BTP deployment)
- SAP BTP account with Cloud Foundry environment enabled
- Cloud Foundry CLI (`cf`) installed

---

## 📦 Installation

1. **Clone the repository:**
```bash
   git clone https://github.com/Karravishnu10/capapp.git
   cd capapp
```

2. **Install dependencies:**
```bash
   npm install
```

---

## ▶️ Running Locally

Start the CAP development server with live reload:

```bash
cds watch
```

> In VS Code: go to **Terminal → Run Task → cds watch**

The application will be available at: **`http://localhost:4004`**

The local SQLite database (`orders.db`) will be used automatically during development.

---

## 🔐 Security Configuration

This project uses **XSUAA** for authentication on SAP BTP. The `xs-security.json` file defines the application's OAuth2 security descriptor including scopes and role templates.

To set up XSUAA locally or on BTP, ensure the `xs-security.json` is bound to your application during deployment.

---

## 🏗️ Build for Production

```bash
npm ci
npx cds build --production
```

---

## ☁️ Deploying to SAP BTP (Cloud Foundry)

1. **Build the MTA archive:**
```bash
   mbt build
```

2. **Login to Cloud Foundry:**
```bash
   cf login -a <API_ENDPOINT> -o <ORG> -s <SPACE>
```

3. **Deploy using the MTA plugin:**
```bash
   cf deploy mta_archives/<your-archive>.mtar
```

> Make sure the Cloud Foundry MTA deploy plugin is installed:
> ```bash
> cf install-plugin multiapps
> ```

---

## 📂 Key Files Explained

| File/Folder        | Purpose                                                      |
|--------------------|--------------------------------------------------------------|
| `db/`              | CAP CDS entity definitions (e.g., Orders, OrderItems)        |
| `srv/`             | OData service definitions and custom event handlers          |
| `webapp/`          | SAPUI5 frontend views, controllers, and manifest             |
| `mta.yaml`         | Multi-Target App config for BTP Cloud Foundry deployment     |
| `xs-security.json` | XSUAA OAuth2 security descriptor (scopes, roles, attributes) |
| `orders.db-shm/wal`| Local SQLite database files used during development          |
| `package.json`     | Node.js dependencies and CAP project configuration           |

---

## 📖 Learn More

- [SAP CAP Documentation](https://cap.cloud.sap/docs/get-started/)
- [SAP BTP Getting Started](https://developers.sap.com/tutorials/btp-cockpit-setup.html)
- [XSUAA on SAP BTP](https://help.sap.com/docs/btp/sap-business-technology-platform/what-is-sap-authorization-and-trust-management-service)
- [MTA Build Tool](https://sap.github.io/cloud-mta-build-tool/)
- [SAPUI5 Documentation](https://ui5.sap.com/)

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add your feature'`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

This project is open source. Feel free to use and modify it for your learning and projects.

---

## 👤 Author

**Karravishnu10**  
GitHub: [@Karravishnu10](https://github.com/Karravishnu10)
