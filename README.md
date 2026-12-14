<div align="center">

# ☁️ SysInfo Cloud — DevOps, Docker & CI/CD

**A small TypeScript REST API that exposes system information, shipped through a complete DevOps chain up to Microsoft Azure.**

[![CI](https://github.com/shakib-svg/Architecture1/actions/workflows/ci.yml/badge.svg)](https://github.com/shakib-svg/Architecture1/actions/workflows/ci.yml)
[![CD](https://github.com/shakib-svg/Architecture1/actions/workflows/cd-dockerhub.yml/badge.svg)](https://github.com/shakib-svg/Architecture1/actions/workflows/cd-dockerhub.yml)
![License](https://img.shields.io/badge/license-MIT-2ea44f)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)

</div>

> *"Computation may someday be organized as a public utility, just as the telephone system is."*
> — inspired by Stoica & Shenker (2021)

---

## 📌 Overview

**SysInfo Cloud** is a micro-service written in **Node.js / TypeScript**. The application itself is deliberately
simple — the goal of the project is the **delivery chain** around it:

- local development with linting and formatting (ESLint + Prettier)
- automated unit tests (Jest)
- **multi-stage Docker** image
- **Continuous Integration** on every push
- **Continuous Delivery** to Docker Hub
- **Cloud deployment** on Azure (App Service and Container Instances)

## ♾️ DevOps pipeline

```mermaid
flowchart LR
    Dev[👨‍💻 Push to main] --> CI[CI<br/>install · build · test]
    CI --> CD[CD<br/>docker build & push]
    CD --> Hub[(Docker Hub)]
    Hub --> ACI[Azure Container<br/>Instances]
    Dev --> AS[Azure App Service<br/>build & deploy]
```

| Workflow | Purpose |
|:--|:--|
| [`ci.yml`](.github/workflows/ci.yml) | Install, build (`tsc`) and run the Jest test suite |
| [`cd-dockerhub.yml`](.github/workflows/cd-dockerhub.yml) | Build the Docker image and push it to Docker Hub (`latest` + commit SHA tags) |
| [`deploy-aci.yml`](.github/workflows/deploy-aci.yml) | Deploy the published image to Azure Container Instances |
| [`main_current-app-service.yml`](.github/workflows/main_current-app-service.yml) | Build and deploy the Node.js app to Azure App Service |

## 🔌 API

```http
GET /api/v1/sysinfo
```

Returns a JSON object built with [`systeminformation`](https://www.npmjs.com/package/systeminformation):

| Field | Content |
|:--|:--|
| `cpu` | CPU model, cores, frequency |
| `currentLoad` | current processor load |
| `mem` | total / used / free memory |
| `system`, `os` | hardware and operating-system information |
| `diskLayout` | physical disks |
| `networkInterfaces` | network interfaces |
| `processes` | running processes |

Any other route returns `404 {"error":"not_found"}`.

<img width="582" height="433" alt="Example response of the sysinfo endpoint" src="https://github.com/user-attachments/assets/327a03a5-b4d4-488f-9ace-35885b9ca084" />

## 🚀 Getting started

### Run locally

```bash
npm install
npm run build
npm start                     # http://localhost:8000/api/v1/sysinfo
```

### Run with Docker

```bash
docker build -t sysinfo-cloud .
docker run -p 8000:8000 sysinfo-cloud
```

The port can be changed with the `PORT` environment variable.

### Useful scripts

| Command | Description |
|:--|:--|
| `npm run watch` | Dev server with live reload (nodemon + ts-node) |
| `npm test` | Unit tests |
| `npm run test:coverage` | Tests with coverage report |
| `npm run fix` | Lint and format the code |

## 📂 Project structure

```text
.
├── src/
│   ├── index.ts           # HTTP server and routing
│   ├── sysinfo.ts         # system information collection
│   └── *.spec.ts          # unit tests
├── Dockerfile             # multi-stage build (node:18 → node:18-slim)
├── .github/workflows/     # CI / CD / Azure deployments
└── CI_CHECK.md
```

## 📄 License

Distributed under the [MIT License](LICENSE).

## 👤 Author

**Shakib YOUSSEF**
[![GitHub](https://img.shields.io/badge/GitHub-shakib--svg-181717?style=flat-square&logo=github)](https://github.com/shakib-svg)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ShakibYoussef-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/ShakibYoussef)
