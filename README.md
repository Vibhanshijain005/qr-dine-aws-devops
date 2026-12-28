# QR-Dine — Production 3-Tier AWS Cloud & DevOps Architecture

A full-stack, real-time restaurant QR ordering application (**MERN Stack + Socket.IO**) deployed on **Amazon Web Services (AWS)** using a zero-trust, highly available, multi-AZ architecture with zero public exposure for backend compute and load balancing resources.

**Live Production URL:** `https://vibhanshi.store`

---

## Architecture Overview

```text
                     USER BROWSER (https://vibhanshi.store)
                                     │
                                     ▼  Route 53 (A Alias Record)
                   ┌───────────────────────────────────┐
                   │        AMAZON CLOUDFRONT          │
                   │  (ACM SSL Certificate - us-east-1)│
                   └─────────┬───────────────┬─────────┘
                             │               │
         Default Path (*)    │               │   Paths: /api/* & /socket.io/*
      (Static React Files)   │               │   (Private CloudFront VPC Origin)
                             ▼               ▼
              ┌────────────────────┐   ┌───────────────────────┐
              │  PRIVATE S3 BUCKET │   │     INTERNAL ALB      │
              │  (Secured via OAC) │   │ (Private Subnets, :80)│
              └────────────────────┘   └───────────┬───────────┘
                                                   │ Port 4000
                                                   ▼
                                       ┌───────────────────────┐
                                       │  AUTO SCALING GROUP   │
                                       │  RHEL 9 Golden AMI    │
                                       │  PM2 (ec2-user:4000)  │
                                       └─────┬───────────┬─────┘
                                             │           │
                                 NFS (2049)  │           │ HTTPS (443) / TLS (27017)
                                             ▼           ▼
                                      ┌────────────┐ ┌────────────────┐
                                      │ Amazon EFS │ │ NAT Gateway    │
                                      │ (/mnt/efs) │ │ (Static EIP)   │
                                      └────────────┘ └───────┬────────┘
                                                             │
                                               ┌─────────────┴─────────────┐
                                               ▼                           ▼
                                      ┌─────────────────┐         ┌─────────────────┐
                                      │  MongoDB Atlas  │         │ AWS CloudWatch  │
                                      │ (IP Whitelisted)│         │ (Logs & Metrics)│
                                      └─────────────────┘         └─────────────────┘
```

---

## Core Engineering & DevOps Highlights

* **Zero-Trust Private Backend:** EC2 instances and the Application Load Balancer reside strictly in **private subnets** across multiple Availability Zones with no public IP addresses.
* **CloudFront VPC Origins:** Connects Amazon CloudFront directly to the **Internal ALB** over private AWS networking for `/api/*` and `/socket.io/*` traffic without exposing the load balancer to the internet.
* **Static Edge Hosting with OAC:** Serves the Vite/React production frontend from a completely private **Amazon S3** bucket locked down via **Origin Access Control (OAC)**, custom **ACM TLS certificates** (`us-east-1`), and **Route 53** Alias DNS records.
* **Golden AMI & Automated Bootstrapping:** Pre-baked Node.js, PM2, `amazon-efs-utils`, and the CloudWatch Agent into a hardened **RHEL 9 Golden AMI**, paired with a Launch Template `user-data.sh` script to handle EFS mounting, `firewalld` rules, and non-root (`ec2-user`) process startup.
* **Stateless Horizontal Scaling:** Shared file uploads are mounted across all Auto Scaling instances using **Amazon EFS** over TLS (`NFS 2049`), ensuring zero data loss during scale-in or instance replacement events.
* **Centralized Observability:** Streams PM2 `stdout`/`stderr` logs, User Data boot logs, and custom RAM/Disk metrics to **Amazon CloudWatch**, enabling full root-cause debugging without opening SSH (`Port 22`).

---

## Network & Security Configuration

### Chained Security Groups

| Security Group | Attached Resource | Inbound Rules | Outbound Rules |
| :--- | :--- | :--- | :--- |
| **`qr-dine-ALB-SG`** | Internal ALB | `HTTP (80)` from `10.0.0.0/16` & CloudFront VPC Origin SG | `TCP (4000)` strictly to `qr-dine-App-SG` |
| **`qr-dine-App-SG`** | EC2 Auto Scaling Instances | `TCP (4000)` strictly from `qr-dine-ALB-SG` | `HTTPS (443)` (CloudWatch), `TCP (27017)` (Atlas), `NFS (2049)` to `qr-dine-EFS-SG` |
| **`qr-dine-EFS-SG`** | Amazon EFS Mount Targets | `NFS (2049)` strictly from `qr-dine-App-SG` | All traffic |

### CloudFront Routing & Caching Behaviors

| Path Pattern | Target Origin | Cache Policy | Origin Request Policy | Allowed HTTP Methods |
| :--- | :--- | :--- | :--- | :--- |
| `/api/*` | VPC Origin (Internal ALB) | `CachingDisabled` | `AllViewer` | `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE` |
| `/socket.io/*` | VPC Origin (Internal ALB) | `CachingDisabled` | `AllViewer` | `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE` |
| `Default (*)` | Private S3 Bucket (OAC) | `CachingOptimized` | Default | `GET, HEAD` |

---

## Repository Structure

```text
qr-dine-aws-devops/
├── backend/                     # Node.js, Express, Mongoose & Socket.IO API
│   ├── config/                  # MongoDB connection & environment setup
│   ├── controllers/             # Auth, Menu, Table & Order business logic
│   ├── models/                  # Mongoose schemas
│   ├── routes/                  # REST API endpoints (/api/health, /api/auth, /api/menu, etc.)
│   ├── server.js                # Entry point running on port 4000
│   └── .env.example             # Environment variable template
├── frontend/                    # React + Vite + Tailwind CSS SPA
│   ├── src/                     # Components, pages & Axios API client (/api)
│   └── .env.production          # Production relative API path configuration
├── infra/                       # Infrastructure & Observability Configuration
│   ├── user-data.sh             # EC2 Launch Template initialization script
│   └── cloudwatch-config.json   # CloudWatch Agent log groups & RAM/Disk metrics config
└── .gitignore
```

---

## Environment Variables

Create a `backend/.env` file locally (excluded from Git via `.gitignore`):

```env
PORT=4000
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/qrdine
JWT_SECRET=your_jwt_secret_key
CLIENT_URL=https://vibhanshi.store
```

For the frontend production build (`frontend/.env.production`):

```env
VITE_API_URL=/api
```

---

## Troubleshooting & Production Lessons Learned

1. **Debugging Private EC2 Instances Without SSH:** Configured the CloudWatch Agent inside the Golden AMI to stream PM2 logs to `/mern-app/backend/stderr`. This allowed rapid diagnosis of RHEL 9's default `firewalld` dropping port `4000` packets from the ALB and duplicate `root` vs. `ec2-user` PM2 systemd services causing `EADDRINUSE` conflicts—both resolved automatically via `infra/user-data.sh`.
2. **CloudFront VPC Origin Protocol Alignment:** Resolved initial `504 Gateway Timeout` errors by matching the CloudFront VPC Origin protocol policy (`HTTP only` on port `80`) with the Internal ALB's `HTTP:80` listener and whitelisting the auto-generated `CloudFront-VPCOrigins-Service-SG` on the ALB Security Group.
3. **React Router SPA Fallbacks on S3:** Configured CloudFront custom error responses mapping `403` and `404` responses to `/index.html` with HTTP `200` so direct navigation and page refreshes on client-side routes (e.g., `/menu`, `/admin`) resolve cleanly.
