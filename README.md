# Healthcare Consultation Assistant

Next.js frontend + FastAPI backend, served from a single Docker container.

## Stack

- **Frontend:** Next.js 16 (static export) + Clerk auth
- **Backend:** FastAPI + OpenAI
- **Deployed:** AWS App Runner (`eu-central-1`) via Amazon ECR

## Local Development

**Prerequisites:** Node.js, Python 3.12, Docker Desktop

**1. Install dependencies:**
```bash
npm install
pip install -r requirements.txt
```

**2. Set up environment variables:**
```bash
cp .env.local .env
```

Required variables in `.env`:
```
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
CLERK_JWKS_URL=https://...
OPENAI_API_KEY=sk-...
AWS_ACCOUNT_ID=...
DEFAULT_AWS_REGION=eu-central-1
```

**3. Run locally (without Docker):**
```bash
npm run dev          # frontend on http://localhost:3000
uvicorn api.server:app --reload  # backend on http://localhost:8000
```

**4. Run locally (with Docker):**
```bash
export $(cat .env | grep -v '^#' | xargs)

docker build \
  --build-arg NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="$NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY" \
  -t consultation-app .

docker run -p 8000:8000 \
  -e CLERK_SECRET_KEY="$CLERK_SECRET_KEY" \
  -e CLERK_JWKS_URL="$CLERK_JWKS_URL" \
  -e OPENAI_API_KEY="$OPENAI_API_KEY" \
  consultation-app
```

App runs on http://localhost:8000

## Deploying Changes to AWS

**1. Load env and authenticate Docker to ECR:**
```bash
export $(cat .env | grep -v '^#' | xargs)

aws ecr get-login-password --region eu-central-1 | \
  docker login --username AWS --password-stdin \
  $AWS_ACCOUNT_ID.dkr.ecr.eu-central-1.amazonaws.com
```

**2. Build, tag, and push:**
```bash
docker build \
  --build-arg NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="$NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY" \
  -t consultation-app .

docker tag consultation-app:latest \
  $AWS_ACCOUNT_ID.dkr.ecr.eu-central-1.amazonaws.com/consultation-app:latest

docker push \
  $AWS_ACCOUNT_ID.dkr.ecr.eu-central-1.amazonaws.com/consultation-app:latest
```

**3. Redeploy on App Runner:**

App Runner does not auto-deploy on push. Trigger a new deployment manually:
- Go to AWS App Runner console → select your service → click **Deploy**

Or via CLI:
```bash
aws apprunner start-deployment \
  --service-arn <your-service-arn> \
  --region eu-central-1
```

## Health Check

```
GET /health
```

Returns `{"status": "healthy"}` — used by App Runner to verify the container is running.
