# Personal Blog Web Application

![Node.js](https://img.shields.io/badge/Node.js-18.x-339933?logo=node.js)
![Express](https://img.shields.io/badge/Express-4.21.2-black?logo=express)
![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql)
![AWS](https://img.shields.io/badge/Cloud-AWS-232F3E?logo=amazonaws)

A full-stack personal blog application built with JavaScript and Express.
The project was developed for **CSC11006 – Introduction to Cloud Computing
Services** at the **University of Science, VNU-HCM**.

## Features

- User registration and login
- Profile viewing and editing
- Password changes
- Post creation, editing, and deletion
- Post browsing and topic filtering
- Profile image and post banner uploads
- Health checks for load-balancer monitoring

## Technology Stack

| Area | Technology |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| Styling | Tailwind CSS |
| Backend | Node.js, Express |
| Database | MySQL |
| Object storage | Amazon S3 |
| Cloud | AWS EC2, RDS, ALB, Auto Scaling Group, CloudWatch |

## Architecture

```mermaid
flowchart LR
    User["Browser"] --> ALB["Internet-facing ALB"]
    ALB --> EC2["Private EC2 instances<br/>Express on port 3000"]
    EC2 --> RDS["Private RDS MySQL"]
    EC2 --> S3["Amazon S3<br/>Images and uploads"]
    CW["CloudWatch CPU alarms"] --> ASG["Auto Scaling Group"]
    ASG --> EC2
```

The deployment is configured for AWS **ap-southeast-1 (Singapore)**.

- A VPC named `blog-web-vpc` uses the `10.0.0.0/16` address range.
- Two public subnets and two private subnets span two Availability Zones.
- EC2 instances and RDS run in private subnets.
- RDS is not publicly accessible.
- An Auto Scaling Group has a minimum of 1, a desired capacity of 1, and a
  maximum of 2 instances.
- CloudWatch CPU alarms trigger scaling actions.

> The project is intended to remain within AWS Free Tier limits. Actual
> eligibility and charges depend on the AWS account and resource usage.

## Repository Structure

```text
.
├── backend/
│   ├── db.js
│   ├── server.js
│   ├── package.json
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── categoriesRoutes.js
│   │   ├── postRoutes.js
│   │   ├── s3Routes.js
│   │   └── userRoutes.js
│   ├── services/
│   │   └── s3.js
│   └── uploads/
├── frontend/
│   ├── blog/
│   ├── dashboard/
│   ├── home/
│   ├── img/
│   ├── login/
│   ├── settings/
│   ├── style/
│   ├── write/
│   ├── config.js
│   └── index.html
├── Project1_CQ_22_4.pdf
├── Report.pdf
└── README.md
```

## API Overview

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Register a user |
| `POST` | `/api/auth/login` | Authenticate a user |
| `GET` | `/api/users/:id` | Get a user profile |
| `PUT` | `/api/users/:id` | Update a user profile |
| `PUT` | `/api/users/:id/change-password` | Change a user's password |
| `GET` | `/api/users/:userId/posts` | List a user's posts |
| `GET` | `/api/posts` | List posts |
| `POST` | `/api/posts` | Create a post |
| `GET` | `/api/posts/:id` | Get a post |
| `PUT` | `/api/posts/:id` | Update a post |
| `DELETE` | `/api/posts/:id` | Delete a post |
| `GET` | `/api/posts/topic/:topicId` | List posts by topic |
| `GET` | `/api/topics` | List topics |
| `POST` | `/api/categories/get-id` | Look up a topic ID |
| `POST` | `/api/categories/get-name` | Look up a topic name |
| `POST` | `/api/s3/upload` | Upload an image to S3 |
| `GET` | `/healthz` | Health check; returns `200 OK` |

## Local Development

### Requirements

- Node.js 18
- npm
- A reachable MySQL database
- AWS credentials for S3 operations

### 1. Configure the backend

Create `backend/.env`:

```dotenv
PORT=3000
DB_HOST=your-mysql-host
DB_USER=your-mysql-user
DB_PASSWORD=your-mysql-password
DB_NAME=your-database-name
AWS_REGION=ap-southeast-1
S3_BUCKET_NAME=cloud-blog-web
```

The repository does not include the database schema or seed data.

### 2. Install and start the backend

```powershell
cd backend
npm install
npm start
```

The backend serves the frontend static files and listens on port `3000`.

- Application: http://localhost:3000/
- Health check: http://localhost:3000/healthz

AWS credentials are loaded through the AWS SDK credential chain. For local
development, configure a profile or standard AWS environment variables.

## Deployment Notes

- Verify that the load-balancer target group forwards traffic to backend port
  `3000`.
- Configure the health-check path as `/healthz`.
- Private EC2 instances need network access to S3. An S3 VPC endpoint can
  provide that access without routing through a public NAT gateway.
- The EC2 role `BlogEc2S3` should use a bucket-scoped S3 policy instead of
  broad permissions for least-privilege security.
- Do not store AWS access keys in application source code or environment files
  committed to the repository.

## Contributors

| Name | Student ID |
| --- | --- |
| Phạm Khánh Hân | 22120091 |
| Lê Bảo Hồng Hạnh | 22120094 |

## Acknowledgment

CSC11006 – Introduction to Cloud Computing Services,
University of Science, Vietnam National University, Ho Chi Minh City.
