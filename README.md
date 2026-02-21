# Flask Registration App with Docker & Kubernetes

## 📋 Project Overview
This project is a simple **Flask-based registration app**. Users can submit their information via a web form, and the app will show a success message. The project is **Dockerized** for easy containerization and includes **Kubernetes deployment configuration**.

---

## 🛠 Features
- Simple Flask web app with `register.html` form.
- Success page after form submission.
- Dockerized for container-based deployment.
- Kubernetes deployment YAML (`k8s-deploy.yaml`) included.
- Test script available (`test_app.py`) to verify functionality.

---

## 🐍 Requirements
- Python 3.11+
- Flask
- Docker
- Kubernetes (optional, for deployment)

Install Python dependencies:

```bash
pip install -r requirements.txt