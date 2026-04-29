# Microservices (Spring Boot + Angular) for k3s

Production-oriented microservices application focusing on stability, Kubernetes compatibility (k3s + Traefik), and safe startup when PostgreSQL is slow or empty.

## Services

- `backend/auth-service`: Register/Login, JWT issuance, roles (USER/ADMIN)
- `backend/user-service`: Secured CRUD users
- `backend/business-service`: Secured CRUD projects/tasks linked to `userId`
- `backend/api-gateway`: Spring Cloud Gateway, central JWT validation
- `frontend`: Angular app (Login/Register/Dashboard)
- `k8s`: k3s-ready manifests (Postgres StatefulSet + all services + Traefik ingress)

## Local run (Docker Compose)

1. Add local host entry:
   - Windows (Admin): edit `C:\Windows\System32\drivers\etc\hosts` and add:
     - `127.0.0.1 app.local`
2. Start everything:

```bash
docker compose up --build
```

3. Open:
   - Frontend: `http://app.local/`
   - Gateway API: `http://app.local/api/...`

## Build images

```bash
docker compose build
```

## Deploy to k3s

1. Ensure Traefik is installed (default on k3s).
2. Add host entry pointing to your k3s ingress IP:
   - `app.local -> <node-ip>` (or your load balancer IP)
3. Apply manifests:

```bash
kubectl apply -f k8s/
```

4. Verify:

```bash
kubectl get pods,svc,ingress
```

