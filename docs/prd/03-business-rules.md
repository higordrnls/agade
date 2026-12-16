# PRD 03 — Business Rules

---

# Objetivo

Este documento centraliza todas as regras de negócio da plataforma Agadê.

Seu objetivo é garantir que decisões críticas permaneçam consistentes em qualquer implementação, independentemente da tecnologia utilizada.

Toda lógica descrita aqui deve ser considerada fonte oficial para backend, frontend e painel administrativo.

---

# Catálogo

## Produção sob demanda

Nenhuma armação é produzida antes da confirmação do pagamento.

O estoque representa disponibilidade de venda e não necessariamente peças já fabricadas.

---

## Produtos

Cada modelo pertence a uma coleção (Drop).

Um produto pode possuir:

- múltiplas cores;
- múltiplas variantes;
- múltiplos SKUs.

Cada SKU representa uma configuração vendável.

---

## Disponibilidade

Produtos podem assumir os estados:

- ativo;
- indisponível;
- arquivado.

Produtos indisponíveis permanecem acessíveis para consulta quando definido pela administração.

---

# Pedidos

## Criação

Um pedido somente pode ser criado para usuários autenticados.

Ao iniciar o checkout, o sistema cria um pedido em estado temporário.

---

## Estados do pedido (ORDERS.status — domínio comercial)

**Correção (v1.1):** o campo `status` do pedido cobre exclusivamente o ciclo comercial — criação e pagamento. Ele não representa as etapas físicas de fabricação. As versões anteriores deste documento mostravam um único fluxo linear indo até `delivered`, o que contradizia o PRD 06 (Orders) e o PRD 07 (Production), que já tratam produção como um domínio à parte. Esta versão corrige isso.

O pedido percorre os seguintes estados:

```
draft

↓

pending_payment

↓

paid
```

Fluxos alternativos:

```
pending_payment

↓

cancelled
```

```
pending_payment

↓

expired
```

```
paid

↓

refunded
```

Toda alteração de estado deve gerar histórico.

---

## Transição para produção

Ao atingir o estado `paid`, o sistema cria automaticamente uma **Ordem de Produção** (entidade `PRODUCTION_ORDERS`, vinculada por `order_id`), com seu próprio campo de status, independente do status comercial do pedido:

```
queued → scheduled → printing → quality_check → finishing → approved
```

(com os desvios `paused`, `failed` e `rejected` — ver PRD 07 para a definição completa.)

O `ORDERS.status` permanece `paid` durante toda a fabricação. É o status da Ordem de Produção que evolui até `approved`; somente então o pedido é considerado apto para expedição e entrega. A visão "aguardando pagamento → em produção → controle de qualidade → pronto para envio → enviado → entregue" que o cliente vê (PRD 02, Fluxo 09) é uma **visão composta**, derivada da combinação de `ORDERS.status` + `PRODUCTION_ORDERS.status` — não é ela própria um terceiro enum a ser armazenado.

---

# Pagamento

O gateway oficial do MVP é o Mercado Pago.

O pedido somente avança para produção após confirmação do pagamento.

Pagamentos cancelados ou expirados encerram automaticamente o pedido.

---

# Carteira Verde

## Objetivo

A Carteira Verde recompensa clientes que participam do programa de logística reversa da Agadê.

Os créditos são contabilizados em quilogramas (kg).

Nunca em reais.

---

## Origem dos créditos

Créditos podem ser gerados por:

- entrega de material reciclável;
- campanhas promocionais;
- bônus administrativos;
- ajustes operacionais.

Toda movimentação deve possuir origem identificável.

---

## Auditoria

Nenhum crédito é disponibilizado imediatamente.

Toda entrega passa por auditoria.

Estados possíveis:

- pending;
- audited;
- rejected.

Somente créditos auditados podem ser utilizados.

---

# Conversão de créditos

A conversão entre kg e desconto ocorre apenas durante o checkout.

A política vigente define:

- fator de conversão;
- percentual máximo permitido;
- período de validade.

A política deve ser versionada.

---

## Limite de desconto

Independentemente do saldo disponível, nenhum pedido poderá receber desconto superior ao limite definido pela política ativa.

No MVP:

**50% do valor do produto.**

---

## Consumo de créditos

Ao iniciar o pagamento:

os créditos deixam de estar disponíveis e passam para estado reservado.

Após confirmação do pagamento:

os créditos tornam-se consumidos.

Caso o pagamento expire:

os créditos retornam automaticamente ao estado disponível.

---

# Produção

Cada pedido aprovado gera uma ordem de produção.

Uma ordem pode possuir diversas tentativas de impressão.

Falhas nunca devem apagar histórico.

---

## Controle de qualidade

Nenhum produto poderá seguir para expedição sem aprovação do controle de qualidade.

Produtos reprovados retornam para nova produção.

---

# Usuários

Papéis oficiais do sistema:

- customer;
- collector;
- admin.

Cada papel possui permissões específicas definidas pelo sistema de autenticação e políticas RLS.

---

# Administração

Somente administradores podem:

- cadastrar produtos;
- alterar catálogo;
- validar auditorias;
- cancelar pedidos;
- realizar ajustes manuais;
- alterar configurações globais.

---

# Integridade

As seguintes regras nunca podem ser violadas:

- saldo não pode ficar negativo;
- estoque não pode ficar negativo;
- um pedido pago nunca volta para draft;
- créditos consumidos não podem ser reutilizados;
- usuários acessam apenas seus próprios dados;
- toda movimentação financeira possui histórico.

---

# Idempotência

Operações críticas devem ser idempotentes.

Incluem:

- criação de pedidos;
- pagamento;
- webhooks;
- consumo de créditos.

Chamadas repetidas não podem gerar duplicidade.

---

# Auditoria

Toda alteração crítica deverá possuir registro permanente.

Exemplos:

- mudança de status;
- alteração de desconto;
- ajustes administrativos;
- movimentação de créditos.

Os registros de auditoria não poderão ser alterados posteriormente.

---

# Feature Flags

Funcionalidades experimentais poderão ser habilitadas ou desabilitadas sem necessidade de novo deploy.

Exemplos:

- WebAR;
- novos Drops;
- campanhas;
- Carteira Verde.

---

# Critérios Gerais

Toda regra de negócio deve obedecer aos princípios:

- consistência;
- rastreabilidade;
- segurança;
- simplicidade;
- escalabilidade.

---

# Dependências

Relaciona-se diretamente com:

- PRD 05 — Wallet
- PRD 06 — Orders
- PRD 07 — Production
- ADR 0002 — Autenticação e Segurança
- ADR 0003 — Gateway de Pagamento

---

# Status

Versão **1.1**

Este documento estabelece as regras oficiais de negócio do MVP da Agadê.

Qualquer alteração funcional futura deverá atualizar este documento antes da implementação.

**Changelog:**
- **v1.1** — Corrigida a seção "Estados do pedido": separado o status comercial (`ORDERS.status`) do status de fabricação (`PRODUCTION_ORDERS.status`, ver PRD 07), e adicionado o estado `expired` ao fluxo formal (já existia em prosa, mas não no diagrama).


---

## Superseding governance note — 2026-12-16

This PRD contains historical rules for Carteira Verde and a made-to-order production assumption. Apply these qualifications:

- **Circularity:** Carteira Verde is not the current policy. Current direction is AGADE RE:TURN, with a proposed fixed 10% coupon after physical receipt and registration of a returned frame. This is not yet an approved commercial policy. No kg conversion or 50% discount cap is currently authorized.
- **Production model:** this PRD says frames are produced only after payment. Other planning records contemplate small pre-produced batches and limited owned inventory. The conflict is unresolved; founder decision required. Do not implement final inventory logic, lead times, or customer promises until decided.
- **Seller and suppliers:** AGADE intends to be the seller and invoice the consumer. Printing and optical assembly are outsourced.
- **Finance:** use only the canonical Google Sheet for suppliers, SKUs, costs, and scenarios: https://docs.google.com/spreadsheets/d/1LXnACGbYA642f9MSwvV7pNQN-HCToPWW_o9xPi09wgc/edit. No parallel spreadsheet. Unquoted values remain pending.

See ../decisions/2026-12-16-current-state-and-conflicts.md. Historical sections remain for traceability, not as automatic authorization to implement.



## Founder decision — production and RE:TURN (2026-12-16)

The founder has confirmed that initial production will use **small pre-produced batches (small series)**, not exclusively made-to-order after payment. Therefore the historical rule “Nenhuma armação é produzida antes da confirmação do pagamento” is superseded. The PRD must eventually be revised so inventory represents actual finished/accepted stock and replenishment is batch-based. Batch quantities and reorder thresholds remain undefined and must be grounded in P01 validation, supplier quotations, and available capital. No production spending is authorized while cash is R$0.

AGADE RE:TURN's initial **10% return coupon is approved**. Preserve the previously discussed site concept and mechanics as the program basis. Carteira Verde, kg credits, and the progressive/50% discount mechanism are not current policy. Operational eligibility, receipt/registration and coupon issuance should follow the existing approved site concept; do not invent additional benefits or change the 10% initial benefit.
