# Checklist: repo `solidarytech-gitops` (só manifestos)

Este repo contém **apenas** YAML e Helm values. O ArgoCD observa este repo (branch `develop`) e sincroniza o cluster.
O código, o Terraform e os pipelines estão no repo `solidarytech`.

Estrutura:
```
apps/
  common/          Namespace e Ingress
  <serviço>/       Deployment, Service, ConfigMap (+ HPA/PDB, migração do banco) + kustomization.yaml
argocd/
  root.yaml        app-of-apps do primário (único manifesto aplicado pelo bootstrap)
  root-standby.yaml app-of-apps do standby (DR, us-west-2)
  apps/            uma Application por componente + kustomization.yaml
  standby/         overlay do DR: mesmas Applications, imagens do ECR de us-west-2
platform/
  observability/   Prometheus, Loki, Grafana (Helm values e dashboards)
  otel-collector/  OTel Collector (traces → New Relic, spanmetrics → Prometheus, logs → Loki)
  alerting/        regras de SLO e alertas multi-burn-rate
.github/workflows/validate.yml   valida os manifestos a cada push
```

Resumo: ✅ Etapas 3, 4, 5 e 8 · 🔲 Etapa 6 (rightsizing com dados do cluster) · 🔲 validar tudo na AWS

## 👥 Quem fez o quê (atualizado em 14/12, mesma tabela do repo `solidarytech`)

| Etapa | Matheus | Perla | Andrade |
|---|---|---|---|
| 1. Fundação local | | Base do código: correções, Dockerfiles, compose, testes, OpenTelemetry | |
| 2. Terraform | EKS 1.35 e KMS da réplica (PR #1) | Módulos, tags com validação, primary e standby | Primeiro `apply` na AWS (02/12) |
| 3. CI/CD e GitOps | 3 pipelines DevSecOps (PR #2) | `validate.yml` do repo GitOps | Manifestos, ArgoCD, `up.sh`, `k8s-bootstrap.sh`, `down.sh`, primeiro deploy |
| 4. Observabilidade | | | Prometheus, Loki, Grafana, OTel Collector, New Relic, dashboard Overview |
| 5. SRE | SLI/SLO/SLA, alertas, dashboard de SLO, MTTR, falha controlada | | |
| 6. FinOps | | Forecast, recomendações, `load-test.sh`, `rightsizing.py`, endpoint S3 | |
| 7. ITSM/AIOps | Ciclo de vida do incidente, severidades, comunicação, post-mortem e roteiro do AIOps | | |
| 8. DR | | PCN, `dr-failover.sh`, overlay do standby | |

**Onde cada um parou:**
- **Matheus:** Etapas 5 e 7 concluídas no código e nos documentos, incluindo a falha controlada (14/12). Falta a evidência no cluster e ativar o AIOps no New Relic.
- **Perla:** Etapas 6 e 8 concluídas no código (08/12). Falta a evidência no cluster.
- **Andrade:** Etapas 3 e 4 concluídas e validadas no cluster (02/12).

## ✅ Feito

**Etapa 3: Manifestos e ArgoCD**
- [x] `apps/<serviço>/`: Deployment, Service e ConfigMap; o Secret `<serviço>-env` é criado pelo `k8s-bootstrap.sh` (sem senha no Git)
  - `requests` e `limits` em todos os containers (inclusive Jobs)
  - startup/readiness/liveness em `/health`; Pod Security `restricted` (não-root, rootfs read-only, sem capabilities)
  - Labels FinOps (`project`, `cost-center`) no namespace e nos pods
- [x] Migração do schema (Job hook do ArgoCD, SQL idempotente) para ngo e donation
- [x] `apps/common/`: Namespace e Ingress (`/ngos`, `/donations`, `/volunteers`)
- [x] `donation-service`: HPA (2 a 6 pods, CPU 70%) e PDB (mínimo 1)
- [x] app-of-apps com 12 Applications (sync automático, prune, selfHeal); ingress-nginx com NLB tagueado
- [x] Validado no cluster em 02/12: CI atualizou as imagens (commits `deploy(...)`) e o ArgoCD aplicou

**Etapa 4: Observabilidade**
- [x] Prometheus (cAdvisor, kube-state-metrics, node-exporter, OTel), Loki e Grafana via Helm values
- [x] OTel Collector: traces → New Relic, spanmetrics (RED) → Prometheus, logs → Loki
- [x] Dashboard Overview no Grafana (tráfego, erros, latência, CPU/memória x request/limit, HPA, logs)
- [x] Grafana com 512Mi de limit (OOMKilled com 256Mi)

**Etapa 8: DR (opção B)**
- [x] `argocd/standby/` + `argocd/root-standby.yaml`: o standby usa as mesmas Applications com as imagens da réplica do ECR em us-west-2 (mesma tag). O failover não depende de us-east-1
- [x] `kustomization.yaml` em `argocd/apps` e em cada serviço (necessário para o overlay)
- [x] Testado localmente: `kubectl kustomize argocd/standby` troca só o registry e mantém a tag

**Qualidade: `.github/workflows/validate.yml`**
- [x] Todo arquivo listado no `kustomization.yaml` (arquivo esquecido = falha)
- [x] Render (kustomize) do primário e do standby + schema Kubernetes 1.35 (kubeconform)
- [x] Regra do PDF: falha se algum container não tiver `requests` e `limits`
- [x] Falha se a conta AWS do overlay do standby for diferente da dos deployments

**Etapa 5: SRE** (branch `feat/sre-slo` mergeado em `develop`)
- [x] `platform/alerting/slo-rules.yaml`: recording rules e alertas multi-burn-rate (99,5% e 95% ≤ 300 ms), carregado pela Application do Prometheus
- [x] `platform/observability/manifests/dashboard-slo.yaml`: dashboard de SLO e Error Budget (20 painéis)

## 🔲 Falta

**Etapa 5: validar no cluster**
- [x] Dashboard de SLO com dados (`scripts/load-test.sh`)
- [x] Variável `FAULT_ERROR_PERCENT` no Deployment do `donation-service` (`"0"` = desligada)
- [x] Alerta de burn rate disparando com a falha controlada (roteiro: `solidarytech/docs/sre/README.md`, seção 9) (testado: `solidarytech/docs/evidencias/falha-controlada-slo.md`)

**Etapa 6: FinOps: rightsizing com dados reais** (ferramentas prontas no repo `solidarytech`)
- [x] Com o cluster de pé: `load-test.sh` → `rightsizing.py --out .../finops-rightsizing-antes.md`
- [x] Ajustar `resources` em `apps/<serviço>/deployment.yaml` (prévia local: volunteer precisa de **mais** memória; donation pode reduzir)
- [x] Rodar de novo e salvar o "depois" + print do painel "CPU uso x request" do Grafana (relatório "depois" salvo; falta só o print do Grafana)

**Etapa 8: validar na AWS**
- [ ] `dr-failover.sh` sincroniza o `root-standby.yaml` e os pods sobem com imagem `...us-west-2...` (print)

**Antes da entrega**
- [ ] Merge `develop` → `main` e trocar o `targetRevision` das Applications (`argocd/root.yaml`, `argocd/root-standby.yaml` e `argocd/apps/*`) para `main`
- [ ] Apagar o branch `feat/sre-slo` (já mergeado): o grupo trabalha só na `develop`

**Opcional**
- [ ] Alertmanager → canal de incidentes (ajuda a Etapa 7, ITSM)
- [ ] Velero (DR opção A): não é necessário, a opção B já cobre o requisito

## Regras
1. Nada de `kubectl apply` manual: só mudanças via commit neste repo.
2. Nunca commitar secrets, senhas ou tokens.
3. Todo pod precisa de `requests` e `limits` (o CI bloqueia).
4. Imagem sempre com tag de commit (nunca `latest`).
5. Arquivo novo em `argocd/apps/` ou `apps/<serviço>/` precisa entrar no `kustomization.yaml` da pasta (o CI avisa).
