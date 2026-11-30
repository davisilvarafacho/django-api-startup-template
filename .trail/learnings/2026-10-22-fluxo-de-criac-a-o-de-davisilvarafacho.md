---
title: Fluxo de criação de organização e assinatura
author: Davisilvarafacho
date: 2026-10-22
branch: main
cost: { minutes: 2, tokens: 106224 }
touches:
  - ".devcontainer/docker-compose.yml"
  - ".env.example"
  - ".github/workflows/ci.yml"
  - CLAUDE.md
  - Makefile
  - api/settings.py
  - api/tests/test_database_settings.py
  - apps/api/autenticacao/passwords.py
  - apps/api/autenticacao/tasks.py
  - apps/api/autenticacao/tests/passwords/test_password_reset.py
---

## Decided
- Organização + Vínculo PROPRIETARIO + workspace "Principal" + contrato inicial nascem numa única transação em `OrganizationOnboarding.criar` (apps/organizacoes/onboarding.py), chamada por `OrganizacaoViewSet.create`.
- Contrato inicial é sempre `criar_gratuita` (ATIVA/ISENTO) ou `criar_trial` (EM_TRIAL, SEM_FORMA_PAGAMENTO), conforme SUBSCRIPTION_ONBOARDING_MODE/_PLAN/_BILLING_PERIOD. `Assinaturas.criar` é o único caminho que instancia AssinaturaOrganizacao (idempotente por chave_idempotencia, recusa se já houver contrato corrente).
- Virar pago = AlteracaoAssinatura (AlteracoesAssinaturaView) -> CheckoutCobranca finalidade ALTERACAO -> webhook Stripe -> processo de ingresso -> `_aplicar_checkout` -> `confirmar_alteracao`.
- Trial sem cartão vencido vira gratuito no mesmo contrato pela task `assinaturas.encerrar_trials_vencidos` (Beat, de hora em hora).

## Tried and ruled out
- Procurar um fluxo de "contratar pago no cadastro": `criar_paga` (status PENDENTE) não tem chamador em produção, só nos testes; portanto o checkout CONTRATACAO e o `confirmar_contratacao_paga` ficam inalcançáveis pela API.

## Watch out
- MODE=trial com PLAN=gratuito (o default) levanta ValueError na criação da organização (o plano gratuito tem duracao_trial_dias=0); nada valida isso no boot.
- Sem `sync_plans --apply` não existe Plano no banco e o onboarding falha com DoesNotExist.
- Organização ativa sem contrato corrente responde 503 billing.subscription_required (resolver_contexto_comercial em apps/organizacoes/middleware.py); para orgs antigas, rode `initialize_subscriptions`.
