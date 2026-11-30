---
title: Fluxo de pagamento (faturamento) e onde está a complexidade
author: Davisilvarafacho
date: 2026-10-23
branch: main
cost: { minutes: 3, tokens: 147230 }
touches:
  - api/settings.py
  - apps/api/autenticacao/identities.py
  - apps/api/autenticacao/passwords.py
  - apps/api/autenticacao/schema.py
  - apps/api/autenticacao/services.py
  - apps/api/autenticacao/tasks.py
  - apps/api/autenticacao/tests/google/test_login.py
  - apps/api/autenticacao/tests/google/test_race.py
  - apps/api/autenticacao/tests/mfa/test_trusted_devices.py
  - apps/api/autenticacao/tests/test_permission_cache.py
---

## Decided
- Pagamento vive em apps/assinaturas/subapps/faturamento. Caminho feliz: POST assinatura/checkouts/ (finalidade ALTERACAO/PROPOSTA) ou forma-pagamento/checkouts/ (FORMA_PAGAMENTO, Setup) -> CheckoutsCobranca.criar em 3 fases (preparar com locks + snapshot_hash, I/O no gateway fora de transação, confirmar re-travando e comparando hash) -> Stripe -> webhook faturamento/webhooks/<variante>/ -> EventosCobranca.receber (normaliza, resolve org pela referência assinada ou por AssinaturaGateway, persiste e roteia via funções SECURITY DEFINER) -> task processar_evento_cobranca -> claim com lease -> busca o estado atual no gateway -> _aplicar_checkout / _aplicar_assinatura / _aplicar_fatura.
- O evento é só gatilho: o processamento sempre recupera o recurso remoto atual antes de decidir.

## Tried and ruled out
- Procurar o chamador de FinalidadeCheckout.CONTRATACAO: não existe em produção (criar_paga só nos testes), então esse ramo e confirmar_contratacao_paga são código morto.

## Watch out
- A maior parte da complexidade é infra de ingresso: processos e logins distintos (web, billing_ingress HTTP, billing_ingress_worker), roles NOLOGIN billing_functions_owner/billing_ingress_runtime, alias billing_migration, policies RLS custom com rls.billing_ingress, ROOT_URLCONF próprio e fila Celery própria.
- Há três mecanismos de recuperação sobrepostos: retry com backoff (MAX_TENTATIVAS=8), recovery periódico (faturamento_claim_recovery) e reconciliação por events.list com CheckpointReconciliacao, mais as reaberturas e solicitações operacionais auditadas.
- CheckoutsCobranca.preparar consulta chave_idempotencia duas vezes (L216 e L264), e o papel é checado na view e de novo no preparar.
