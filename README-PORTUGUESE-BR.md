# HashiCorp Vault 2.0.4 (Dev) no Kubernetes — Docker Desktop (Windows)

*[Read in English](README.md)*

Configuração mínima para subir um servidor **HashiCorp Vault 2.0.4** em modo de desenvolvimento (`-dev`) no Kubernetes do Docker Desktop e acessá-lo diretamente no navegador em `http://localhost:8200`.

> **Aviso:** O modo `-dev` armazena tudo **em memória** e já inicia inicializado e destravado (*unsealed*) com token fixo. Todos os dados são perdidos ao reiniciar, parar ou remover o pod. Use apenas para desenvolvimento local.

---

## 1. Requisitos no Windows

1. **Windows 10 ou 11** (64 bits) com **WSL 2** ou Hyper-V habilitado.
2. **Docker Desktop** instalado e em execução.
3. **Kubernetes habilitado no Docker Desktop:**
   - Abra o **Docker Desktop** -> **Settings** (engrenagem) -> **Kubernetes**.
   - Marque **Enable Kubernetes** e clique em **Apply & Restart**.
   - Aguarde o indicador do Kubernetes ficar verde no canto inferior do Docker Desktop.
4. **PowerShell ou Terminal** com `kubectl` disponível (o `kubectl` já é instalado junto com o Docker Desktop).

Para confirmar o ambiente antes do deploy:

```powershell
kubectl config use-context docker-desktop
kubectl get nodes
```

Você deve ver o(s) nó(s) (ex.: `docker-desktop` ou `desktop-control-plane`) com status `Ready`.

---

## 2. Deploy (Primeira Instalação)

Na pasta raiz do projeto, execute:

```powershell
kubectl apply -f vault-dev.yaml
```

Aguarde o pod ficar pronto (`READY 1/1`):

```powershell
kubectl wait --for=condition=ready pod -l app=vault -n vault --timeout=90s
```

*(Na primeira execução, o Docker fará o download da imagem `hashicorp/vault:2.0.4`.)*

---

## 3. Acesso pelo Browser (UI)

1. Abra no navegador: **http://localhost:8200** (redireciona automaticamente para `/ui`).
2. Em **Method**, selecione **Token**.
3. Informe o token padrão: `root`
4. Clique em **Sign In**.

> **Alternativa (caso `localhost:8200` não responda):** verifique se o `Service` já recebeu um `EXTERNAL-IP` (ex.: `localhost` ou um IP como `172.18.0.x`) com `kubectl get svc -n vault`. Se precisar encaminhar a porta manualmente, execute em um terminal:
> ```powershell
> kubectl port-forward -n vault svc/vault 8200:8200
> ```

---

## 4. Comandos Básicos de Administração

### Verificar status, pods, serviço e logs

```powershell
# Ver todos os recursos do namespace vault
kubectl get all -n vault

# Acompanhar logs do Vault em tempo real
kubectl logs -n vault -l app=vault -f

# Verificar status interno do Vault (Initialized / Sealed)
kubectl exec -n vault deploy/vault -- vault status
```

### Parar o serviço (sem remover a configuração)

Escala o Deployment para `0` réplicas (libera memória/CPU mantendo `Namespace` e `Service` criados):

```powershell
kubectl scale deployment/vault -n vault --replicas=0
```

> **Atenção:** ao parar o pod em modo dev, os segredos armazenados em memória são descartados.

### Iniciar o serviço novamente

Após ter parado com `--replicas=0`:

```powershell
kubectl scale deployment/vault -n vault --replicas=1
kubectl wait --for=condition=ready pod -l app=vault -n vault --timeout=60s
```

### Reiniciar o serviço (reset rápido dos dados em memória)

Recria o pod mantendo o Deployment e o Service:

```powershell
kubectl rollout restart deployment/vault -n vault
kubectl rollout status deployment/vault -n vault
```

### Remover completamente

Apaga o `Deployment`, `Service` e o `Namespace` `vault`:

```powershell
kubectl delete -f vault-dev.yaml
```

### Reinstalar do zero

```powershell
kubectl delete -f vault-dev.yaml --ignore-not-found
kubectl apply -f vault-dev.yaml
kubectl wait --for=condition=ready pod -l app=vault -n vault --timeout=90s
```

---

## 5. Personalização Rápida (Opcional)

- **Alterar o token root padrão (`root`):** edite o valor de `VAULT_DEV_ROOT_TOKEN_ID` em [vault-dev.yaml](vault-dev.yaml) e reaplique:
  ```powershell
  kubectl apply -f vault-dev.yaml
  ```
- **Usar a CLI do Vault dentro do container:**
  ```powershell
  kubectl exec -it -n vault deploy/vault -- sh
  ```
  Dentro do container, `VAULT_ADDR` já aponta para `http://127.0.0.1:8200`. Basta autenticar com `vault login root`.
