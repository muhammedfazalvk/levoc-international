# Levoc International — Electronics E-commerce

Full-stack starter store for computers, laptops, phones, speakers and accessories.

## Stack
- React + Vite storefront and admin dashboard
- Node.js + Express REST API
- PostgreSQL
- JWT authentication and admin role checks
- Razorpay integration (test mode; optional)
- Docker Compose

## Run locally
1. Install Docker Desktop.
2. Copy `backend/.env.example` to `backend/.env` and `frontend/.env.example` to `frontend/.env`.
3. Set a long random `JWT_SECRET` in `backend/.env`.
4. Run `docker compose up --build`.
5. Visit http://localhost:5173. API: http://localhost:4000/api/health

Demo admin: `admin@levoc.local` / `ChangeMe123!`
Change this immediately. Demo credentials are for local development only.

## Payments
Set `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET` in backend/.env and `VITE_RAZORPAY_KEY_ID` in frontend/.env. Without Razorpay credentials, checkout uses Cash on Delivery. The backend verifies Razorpay payment signatures. Configure and verify Razorpay webhooks before production use.

## OpenShift
Build and deploy frontend and backend as separate containers. Use a managed PostgreSQL service or a PostgreSQL deployment with a PersistentVolumeClaim. Configure secrets (`DATABASE_URL`, `JWT_SECRET`, Razorpay keys) in OpenShift Secrets. Set `VITE_API_URL` to the public API URL at frontend build time, and set backend `CORS_ORIGIN` to the frontend Route. Review the example manifests in `openshift/` and replace image names and route hostnames.

OpenShift Sandbox is intended for development/testing and is not guaranteed as permanent production hosting.

## Production checklist
Use HTTPS, strong secrets, database backups, monitoring, rate limiting, audit logging, email notifications, shipping/tax/refund workflows, payment webhooks and automated tests. Review stock reservation/refund handling before accepting live orders. Do not store card details.
