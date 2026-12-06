# HashiCorp Vault 2.0.4 (Dev) on Kubernetes — Docker Desktop (Windows)

*[Leia em Português (PT-BR)](README-PORTUGUESE-BR.md)*

Minimal setup to run **HashiCorp Vault 2.0.4** in development mode (`-dev`) on Docker Desktop Kubernetes — an easy way to spin up a local Vault cluster to test your projects at `http://localhost:8200`.

> **Warning:** `-dev` mode stores everything **in memory** and starts already initialized and unsealed with a fixed token. All data is lost when the pod is restarted, stopped, or deleted. Use for local development only.

---

## 1. Windows Requirements

1. **Windows 10 or 11** (64-bit) with **WSL 2** or Hyper-V enabled.
2. **Docker Desktop** installed and running.
3. **Kubernetes enabled in Docker Desktop:**
   - Open **Docker Desktop** -> **Settings** (gear icon) -> **Kubernetes**.
   - Check **Enable Kubernetes** and click **Apply & Restart**.
   - Wait until the Kubernetes status indicator turns green at the bottom of Docker Desktop.
4. **PowerShell or Terminal** with `kubectl` available (`kubectl` is bundled with Docker Desktop).

Verify your environment before deploying:

```powershell
kubectl config use-context docker-desktop
kubectl get nodes
```

You should see your node(s) (e.g., `docker-desktop` or `desktop-control-plane`) with status `Ready`.

---

## 2. Deploy (First Installation)

From the project root directory, run:

```powershell
kubectl apply -f vault-dev.yaml
```

Wait until the pod is ready (`READY 1/1`):

```powershell
kubectl wait --for=condition=ready pod -l app=vault -n vault --timeout=90s
```

*(On the first run, Docker will pull the `hashicorp/vault:2.0.4` image.)*

---

## 3. Browser Access (UI)

1. Open in your browser: **http://localhost:8200** (automatically redirects to `/ui`).
2. Under **Method**, select **Token**.
3. Enter the default token: `root`
4. Click **Sign In**.

> **Fallback (if `localhost:8200` does not respond):** check whether the `Service` has received an `EXTERNAL-IP` (such as `localhost` or an IP like `172.18.0.x`) using `kubectl get svc -n vault`. If you need to forward the port manually, run in a terminal:
> ```powershell
> kubectl port-forward -n vault svc/vault 8200:8200
> ```

---

## 4. Basic Admin Commands

### Check status, pods, service, and logs

```powershell
# View all resources in the vault namespace
kubectl get all -n vault

# Stream Vault logs
kubectl logs -n vault -l app=vault -f

# Check internal Vault status (Initialized / Sealed)
kubectl exec -n vault deploy/vault -- vault status
```

### Stop the service (without removing the configuration)

Scales the Deployment to `0` replicas (frees memory/CPU while keeping the `Namespace` and `Service`):

```powershell
kubectl scale deployment/vault -n vault --replicas=0
```

> **Note:** stopping the pod in dev mode discards any secrets stored in memory.

### Start the service again

After stopping it with `--replicas=0`:

```powershell
kubectl scale deployment/vault -n vault --replicas=1
kubectl wait --for=condition=ready pod -l app=vault -n vault --timeout=60s
```

### Restart the service (quick in-memory data reset)

Recreates the pod while keeping the Deployment and Service:

```powershell
kubectl rollout restart deployment/vault -n vault
kubectl rollout status deployment/vault -n vault
```

### Remove completely

Deletes the `Deployment`, `Service`, and `vault` `Namespace`:

```powershell
kubectl delete -f vault-dev.yaml
```

### Clean reinstall

```powershell
kubectl delete -f vault-dev.yaml --ignore-not-found
kubectl apply -f vault-dev.yaml
kubectl wait --for=condition=ready pod -l app=vault -n vault --timeout=90s
```

---

## 5. Quick Customization (Optional)

- **Change the default root token (`root`):** edit `VAULT_DEV_ROOT_TOKEN_ID` in [vault-dev.yaml](vault-dev.yaml) and reapply:
  ```powershell
  kubectl apply -f vault-dev.yaml
  ```
- **Run Vault CLI commands inside the container:**
  ```powershell
  kubectl exec -it -n vault deploy/vault -- sh
  ```
  Inside the container, `VAULT_ADDR` is already set to `http://127.0.0.1:8200`. Authenticate with `vault login root`.
