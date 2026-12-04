# Checklist — repo `solidarytech-gitops` (só manifestos)

Este repo contém **apenas** YAML e Helm values. O ArgoCD observa este repo e sincroniza o cluster.
O código, o Terraform e os pipelines estão no repo `solidarytech`.

Estrutura:
```
apps/
  common/        Namespace e Ingress
  <serviço>/     Deployment, Service, ConfigMap (+ HPA/PDB, migração do banco)
argocd/
  root.yaml      app-of-apps (único manifesto aplicado à mão, pelo bootstrap)
  apps/          uma Application por componente
platform/
  observability/ Prometheus, Loki, Grafana (Helm values e dashboards)
  otel-collector/ OTel Collector
  alerting/      regras de alerta
  velero/        backup (opcional, DR opção A)
```

## ✅ Feito
- [x] Esqueleto de pastas criado

**Etapa 3 — Manifestos (validados com `helm lint`/`helm template`; ainda não aplicados em cluster)**
- [x] `apps/<serviço>/`: Deployment, Service e ConfigMap; o Secret `<serviço>-env` é criado pelo `scripts/k8s-bootstrap.sh` do repo `solidarytech` a partir dos outputs do Terraform (sem senha no Git)
  - `requests` e `limits` em todos os containers (inclusive Jobs)
  - startup/readiness/liveness em `/health`, portas 8081 (ngo), 8082 (donation), 8083 (volunteer)
  - Pod Security `restricted`: não-root, rootfs read-only, sem capabilities, seccomp
  - Labels FinOps (`project`, `cost-center`) no namespace e nos pods
- [x] Migração do schema (Job `db-migration` como hook do ArgoCD, SQL idempotente) para ngo e donation
- [x] `apps/common/`: Namespace e Ingress (`/ngos`, `/donations`, `/volunteers`)
- [x] `donation-service`: HPA (2 a 6 pods, CPU 70%) e PDB (mínimo 1)
- [x] `argocd/root.yaml` (app-of-apps) → `argocd/apps/`: ingress-nginx 4.15.1 (NLB com tags FinOps), metrics-server 3.14.0, common e os 3 serviços, com sync automático, prune e selfHeal

**Etapa 4 — Observabilidade**
- [x] `platform/observability/`: Prometheus, Loki e Grafana (Helm values) e dashboard geral como código
- [x] `platform/otel-collector/`: OTLP → traces no New Relic, spanmetrics (RED) no Prometheus, logs no Loki
- [x] Applications do ArgoCD para cada componente

**Etapa 5 — SRE**
- [x] `platform/alerting/slo-rules.yaml`: recording rules dos SLIs (janelas 5m a 3d) e 4 alertas de burn rate (multi-janela)
- [x] `platform/observability/manifests/dashboard-slo.yaml`: dashboard exclusivo de SLO e Error Budget do `donation-service`
- [x] Definições formais (SLI, SLO, SLA e MTTR) em `solidarytech/docs/sre/README.md`

## 🔲 Falta

**Etapa 3 — Validar no cluster (depende do apply)**
- [ ] Antes da gravação final: merge `develop` → `main` nos dois repos e trocar o `targetRevision` das Applications para `main` (hoje o ArgoCD e o CI usam `develop`)
- [ ] `bash scripts/k8s-bootstrap.sh primary` (repo solidarytech) e ver as 7 Applications "Synced / Healthy" (print)
- [ ] Primeiro CI com `ENABLE_DEPLOY=true` troca `ACCOUNT_ID...:bootstrap` pela imagem real (até lá, ImagePullBackOff)
- [ ] Testar pelo NLB: `curl http://<nlb>/ngos`, `POST /donations`, `GET /volunteers/1`

**Etapa 5 — SRE: validar no cluster**
- [ ] Teste de carga no `POST /donations` e print do dashboard de SLO com dados reais
- [ ] Falha controlada e print do alerta em `pending`/`firing`

**Etapa 6 — FinOps (PDF p.4)**
- [ ] Rightsizing: olhar o consumo real de CPU e memória no Prometheus e ajustar `requests` e `limits` de cada serviço
- [ ] Registrar o antes e depois (print) para o relatório

**Etapa 8 — DR (PDF p.5), opcional**
- [ ] `platform/velero/`: Velero com backup agendado para bucket S3 (a opção B, standby no Terraform, já cobre o requisito)
- [ ] O standby deve usar este mesmo repo: apontar o ArgoCD do cluster de us-west-2 para ele (`k8s-bootstrap.sh standby` já cria os Secrets com os endpoints da região)
- [ ] As imagens apontam para o ECR de us-east-1: no failover real, trocar o registry para a réplica de us-west-2 (ex.: overlay Kustomize do standby)

## Regras
1. Nada de `kubectl apply` manual: só mudanças via commit neste repo.
2. Nunca commitar secrets, senhas ou tokens.
3. Todo pod precisa de `requests` e `limits`.
4. Imagem sempre com tag de commit (nunca `latest`).
