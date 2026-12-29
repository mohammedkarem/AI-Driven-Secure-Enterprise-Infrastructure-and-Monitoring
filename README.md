# 🛡️ AI-Driven Secure Enterprise Infrastructure and Monitoring
![Wazuh SIEM](https://shields.io)
![Python](https://shields.io)
![Streamlit](https://shields.io)
![Windows Server](https://shields.io)
![Kali Linux](https://shields.io)
![Machine Learning](https://shields.io)


---

## 📌 Overview
This project aims to build a complete, functioning enterprise security environment to address the limitations of traditional, isolated monitoring systems. The project integrates network infrastructure and identity management with active monitoring and deception systems, culminating in an advanced AI-driven detection layer designed to identify anomalous behavior and complex attacks that evade static, signature-based rules.

---

## 🏗️ System Architecture
> *High-level architecture integrating Enterprise Network, Active Directory, Honeypot Deception, Wazuh SIEM, and AI Detection Dashboard.*

![System Architecture Diagram](0_System_Design_and_Diagrams/SOC_Architecture_Diagram.png)

---

## ✨ Key Features
* **Robust Infrastructure & Centralized Access:** A scalable simulated enterprise network using **PNETLab**, featuring Firewall policies and centralized access control via **Active Directory Domain Services (AD DS)**.
* **Centralized Security Monitoring (SIEM):** Aggregation and correlation of logs from servers, endpoints, and firewalls using the **Wazuh SIEM** platform.
* **Threat Deception (Honeypot):** Deployment of a **Honeypot** within the network topology to attract, isolate, and log unauthorized malicious activity, gathering early, high-fidelity threat intelligence.
* **AI-Driven Threat Detection:** Development and training of Machine Learning classification models (such as **Random Forest** and **XGBoost**) optimized for detecting structural network threats like Brute Force and DoS attacks.
* **Interactive Real-Time Dashboard:** An interactive security dashboard built with the Python **Streamlit** framework, integrated with the live **Wazuh API** for real-time attack logging and threat visualization.

---

## 📂 Repository Structure

| Directory | Phase / Focus | Description |
| :--- | :--- | :--- |
| 📁 **[0_System_Design_and_Diagrams](./0_System_Design_and_Diagrams)** | **Architecture & UML** | System Architecture, C4 Model, Use Case, Activity, Sequence, Class Diagrams, and ERD. |
| 📁 **[1_Foundation_Setup](./1_Foundation_Setup)** | **Phase 1: Foundation** | Initial lab environment preparation, system requirements, and foundational setup. |
| 📁 **[2_Infrastructure_and_Network](./2_Infrastructure_and_Network)** | **Phase 2: Network & AD** | PNETLab topology, Firewall policies, Windows Server, Active Directory, and Group Policy. |
| 📁 **[3_Honeypot_Server](./3_Honeypot_Server)** | **Phase 3: Deception** | Honeypot deployment, isolation rules, and attacker activity logging configuration. |
| 📁 **[4_SIEM_Wazuh_Server](./4_SIEM_Wazuh_Server)** | **Phase 4: SIEM & SOC** | Wazuh Server deployment, agent enrollment, log aggregation, and correlation rules. |
| 📁 **[5_AI_and_Dashboard](./5_AI_and_Dashboard)** | **Phase 5: AI & UI** | ML threat detection pipeline, Wazuh API integration, and Streamlit real-time dashboard. |
| 📁 **[6_Testing_and_Validation](./6_Testing_and_Validation)** | **Phase 6: Validation** | Attack simulations via Kali Linux (Brute Force, DoS) and detection accuracy testing. |
| 📁 **[7_Final_Presentation](./7_Final_Presentation)** | **Final Delivery** | Final graduation presentation slides and comprehensive project documentation book. |

---

## 🛠️ Technologies & Tools

| Category | Technologies & Frameworks |
| :--- | :--- |
| **Network Simulation** | PNETLab |
| **Identity & Access Management** | Windows Server, Active Directory Domain Services (AD DS), Group Policy (GPO) |
| **Cybersecurity & Perimeter Defense** | Wazuh SIEM, Enterprise Firewall, Honeypot |
| **Attack Simulation** | Kali Linux (Brute Force, DoS) |
| **AI & Machine Learning** | Python, scikit-learn, XGBoost, Random Forest Classifier |
| **Datasets** | CSE-CIC-IDS2018, BETH |
| **Visualization** | Streamlit |

---

## 👥 Project Team & Supervision

This system was developed as a graduation project at the **Faculty of Computers and Information Technology, EELU (Fayoum Center)** for the **2026–2027** academic year.

* **Academic Supervision:** **Dr. Safi Ibrahim** & **Eng. Rabee Ayman**

### Team Members

| # | Name | Role |
| :--- | :--- | :--- |
| **1** | **Mohamed Karem Ali Salama** | Team Leader |
| **2** | **Youssef Ayed Youssef Ashyry** | Team Member |
| **3** | **Mohamed Ahmed Mohamed Abdullah** | Team Member |
| **4** | **Mohamed Ahmed Mahmoud Elsayed** | Team Member |
| **5** | **Mahmoud Elkhateeb Gomaa** | Team Member |
| **6** | **Ahmed Sherif Mohamed** | Team Member |
| **7** | **Shaza Mohamed Abdeltawab** | Team Member |
| **8** | **Shahd Hamada Ebrahim** | Team Member |
| **9** | **Kareem Mohammed Abouzaid** | Team Member |
| **10** | **Habiba Osama Saad Zaki** | Team Member |

### Specialized Sub-Teams
The 10-member team is organized into three specialized sub-teams to ensure seamless system integration:

| Sub-Team | Core Responsibilities |
| :--- | :--- |
| **🌐 Infrastructure & Network Engineering** | Network topology design, Windows Server deployment, and Firewall interface segregation and policies. |
| **🛡️ Cybersecurity & SOC Operations** | Wazuh SIEM administration, Honeypot deployment, log engineering, and localized attack simulation using Kali Linux. |
| **🤖 Artificial Intelligence & Data** | Dataset preprocessing, ML model pipeline engineering, live SIEM API log retrieval, and building the Streamlit dashboard. |
