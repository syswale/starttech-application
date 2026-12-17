# StartTech Application: CI/CD to AWS

The application code for **StartTech** (a React to-do frontend and a Go backend), plus the GitHub Actions pipelines that ship each half to AWS on every push to `main`.

The AWS infrastructure (VPC, ALB, Auto Scaling Group, S3, CloudFront, Redis) is defined in Terraform in [starttech-infra](https://github.com/syswale/starttech-infra).

> **Status:** the AWS environment was taken down after the project to avoid ongoing costs, so the demo URLs no longer respond. Everything can be recreated from the two repos.

## Architecture and delivery flow

```mermaid
flowchart LR
    dev([git push to main])

    subgraph gha["GitHub Actions"]
        fe["frontend-ci-cd.yml<br/>npm ci, npm audit, vite build"]
        be["backend-ci-cd.yml<br/>go test, docker build, Trivy scan"]
    end

    dev -->|frontend/**| fe
    dev -->|backend/**| be

    fe -->|aws s3 sync --delete| s3[(S3 bucket)]
    fe -->|create-invalidation| cf[CloudFront]
    be -->|push :sha and :latest| ecr[(Amazon ECR)]
    be -->|start-instance-refresh| asg

    user([User]) -->|HTTPS| cf --> s3
    user -->|API calls| alb[ALB] --> asg["Auto Scaling Group<br/>EC2 + Docker"]
    asg -->|pull image| ecr
    asg --> redis[(ElastiCache Redis)]
    asg --> atlas[(MongoDB Atlas)]
```

## Pipelines

| | Frontend (`frontend-ci-cd.yml`) | Backend (`backend-ci-cd.yml`) |
|---|---|---|
| Trigger | push to `main` touching `frontend/**`, or manual | push to `main` touching `backend/**`, or manual |
| Build | Node 20, `npm ci`, `npm run build` | Go 1.25, `go test -v ./...`, `docker build` |
| Security | `npm audit --audit-level=high` (report only) | Trivy image scan for CRITICAL and HIGH (report only) |
| Ship | `aws s3 sync dist/ --delete` | push to ECR as `:latest` and `:<commit-sha>` |
| Release | CloudFront invalidation `/*` | ASG **instance refresh**, rolling, `MinHealthyPercentage: 50`, 60 s warm-up |

Path filters keep the two pipelines independent. A CSS change doesn't rebuild the API, and the reverse is true too.

**Zero-downtime backend releases:** the instance refresh replaces EC2 instances in batches. Each new instance runs `user_data`, pulls the new `:latest` image, and has to pass the ALB `/health` check before the next batch starts. `scripts/rollback.sh` cancels a refresh that's going wrong.

## Repository layout

```text
backend/
  main.go, main_test.go, Dockerfile   lightweight Go service built and deployed by CI (/health and /)
  Server/MuchToDo/                    full MuchToDo REST API (Gin, MongoDB, Redis, JWT, Swagger); see its README
frontend/Client/                      React 19 + Vite + TanStack Router + Tailwind
scripts/
  deploy-backend.sh                   manual: build, push to ECR, instance refresh
  deploy-frontend.sh                  manual: build, S3 sync, invalidation
  health-check.sh <alb-dns>           exits non-zero unless /health returns 200
  rollback.sh                         cancels an in-progress instance refresh
.github/workflows/                    the two pipelines above
```

## Run locally

**Backend (full API with MongoDB and Redis):** see [backend/Server/README.md](backend/Server/README.md). In short:

```bash
cd backend/Server/MuchToDo
cp .env.example .env
docker compose up -d      # MongoDB, Redis, mongo-express
make run                  # API on :8080
```

**Frontend:**

```bash
cd frontend/Client
cp .env.example .env      # VITE_API_BASE_URL=http://localhost:8080
npm ci
npm run dev
```

## Secrets

Nothing sensitive is in the repo. The pipelines read these GitHub Actions secrets:

| Secret | Used by |
|---|---|
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | both pipelines |
| `S3_BUCKET`, `CLOUDFRONT_DIST_ID` | frontend |

The MongoDB connection string lives in SSM Parameter Store and is read by the instances at boot (see starttech-infra), never by CI.

## Known limitations and next steps

- **The deployed image is the lightweight service.** `backend/Dockerfile` builds `backend/main.go` (health and root endpoints only). The full MuchToDo API in `backend/Server/MuchToDo` runs locally but isn't wired into the image yet. Next step: point the Dockerfile at `./Server/MuchToDo/cmd/api`.
- **The scans don't block anything.** Trivy runs with `exit-code: 0` and `npm audit` ends with `|| true`. Next step: fail the build on fixable CRITICAL and HIGH findings, and pin `trivy-action` to a commit SHA instead of `@master` (as in [API-db](https://github.com/syswale/API-db)).
- **Long-lived AWS keys.** Next step: GitHub OIDC with a short-lived deploy role.
- **Rollback is manual.** Tag-based rollback (redeploying a known-good `:<sha>`) would be more reliable than retagging `latest`.
