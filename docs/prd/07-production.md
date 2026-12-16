# PRD 07 — Produção (MES)

## Objetivo

Definir o funcionamento do módulo de produção da Agadê, responsável por transformar pedidos aprovados em armações físicas através da impressão 3D, garantindo rastreabilidade completa desde o filamento utilizado até a inspeção final.

---

# Visão Geral

Diferente de um e-commerce tradicional, a Agadê fabrica cada peça sob demanda.

Cada pedido aprovado gera automaticamente uma Ordem de Produção, que percorre todas as etapas industriais até a expedição.

O sistema deve registrar integralmente o histórico de fabricação para garantir qualidade, rastreabilidade e melhoria contínua do processo.

---

# Fluxo Geral

```text
Pedido Pago

↓

Ordem de Produção

↓

Fila de Impressão

↓

Lote de Produção

↓

Job de Impressão

↓

Controle de Qualidade

↓

Acabamento

↓

Expedição
```

---

# Entidades do Domínio

O módulo de produção é composto pelas seguintes entidades.

## Printers

Representa cada impressora disponível.

Campos mínimos:

- id
- nome
- modelo
- fabricante
- número de patrimônio
- volume útil
- diâmetro do bico
- status

Status possíveis:

- available
- printing
- maintenance
- offline

---

## Filament Batches

Representa cada lote físico de filamento.

Campos mínimos:

- id
- fornecedor
- material
- cor
- peso inicial
- peso restante
- data de fabricação
- lote do fabricante

Todo consumo deverá reduzir o peso disponível.

---

## Production Orders

Criada automaticamente após pagamento aprovado.

Representa o pedido industrial.

Campos mínimos:

- id
- order_id
- prioridade
- status
- data de criação
- previsão de conclusão

---

## Production Batches

Agrupa diversas ordens semelhantes.

Critérios sugeridos:

- mesma cor
- mesmo filamento
- mesma impressora
- mesmo perfil de impressão

Objetivos:

- reduzir trocas de material
- aumentar eficiência
- reduzir desperdício

---

## Production Jobs

Cada tentativa física de impressão.

Uma Ordem pode possuir vários Jobs.

Exemplo:

Job 01

↓

falhou

↓

Job 02

↓

sucesso

Nenhum histórico deve ser perdido.

---

# Estados da Ordem de Produção

## queued

Aguardando fila.

---

## scheduled

Alocada para uma impressora.

---

## printing

Impressão em andamento.

---

## paused

Pausada manualmente.

---

## failed

Falha de impressão.

Nova tentativa poderá ser criada.

---

## quality_check

Peça impressa.

Aguardando inspeção.

---

## finishing

Recebendo acabamento.

---

## approved

Produção concluída.

Produto liberado.

---

## rejected

Reprovada na qualidade.

Nova produção poderá ser aberta.

---

# Controle de Qualidade

Toda peça deverá passar por inspeção.

Itens avaliados:

- acabamento superficial
- fidelidade dimensional
- alinhamento
- integridade estrutural
- defeitos visuais
- resistência mecânica

Resultado:

- approved
- rejected

Nenhuma peça poderá seguir para expedição sem aprovação.

---

# Falhas de Impressão

Falhas comuns:

- descolamento da mesa
- entupimento
- quebra de filamento
- deslocamento de camada
- falha elétrica
- erro humano

Cada falha deverá registrar:

- motivo
- operador
- impressora
- horário
- observações

---

# Consumo de Material

Cada Job deverá registrar:

- peso previsto
- peso consumido
- desperdício
- tempo de impressão

Esses dados permitirão calcular:

- eficiência
- custo real
- índice de perdas

---

# Scrap (Refugo)

Peças descartadas deverão gerar registros.

Campos mínimos:

- motivo
- peso
- material
- reaproveitável

O sistema permitirá medir desperdício por:

- impressora
- operador
- modelo
- lote

---

# Impressoras

Cada impressora deverá manter histórico de:

- horas trabalhadas
- quantidade de impressões
- taxa de falhas
- manutenção realizada

Esses indicadores apoiarão decisões futuras de manutenção preventiva.

---

# Rastreabilidade

Uma armação deverá ser rastreável até:

- pedido
- cliente
- impressora
- operador
- lote de filamento
- job de impressão
- inspeção de qualidade

Nenhuma informação deverá ser perdida.

---

# Indicadores

O sistema deverá disponibilizar indicadores como:

Produção:

- peças produzidas
- peças aprovadas
- peças reprovadas

Qualidade:

- taxa de aprovação
- taxa de refugo
- retrabalho

Eficiência:

- tempo médio de impressão
- consumo médio por modelo
- utilização das impressoras

Material:

- consumo diário
- consumo por lote
- desperdício

---

# Regras de Negócio

O sistema deverá garantir que:

- toda Ordem de Produção esteja vinculada a um Pedido pago;
- toda peça possua pelo menos um Job;
- um Job nunca pertença a duas Ordens;
- falhas não apaguem o histórico;
- todo consumo de filamento seja registrado;
- nenhuma peça seja enviada sem aprovação de qualidade;
- toda movimentação permaneça auditável.

---

# Critérios de Aceite

O módulo será considerado concluído quando:

- pedidos pagos gerarem Ordens automaticamente;
- Jobs puderem ser criados e acompanhados;
- lotes de produção agruparem Ordens semelhantes;
- impressoras puderem ser controladas;
- consumo de filamento for registrado;
- falhas gerarem novas tentativas sem perda de histórico;
- inspeções aprovarem ou rejeitarem peças;
- todos os eventos permanecerem rastreáveis.


---

## Superseding operating-model note — 2026-12-16

The factory/MES model above assumes AGADE owns printers, filament batches, production jobs, operators, and internal manufacturing capacity. This is not the current operating model and must not be implemented as if AGADE owned an industrial production facility.

Current direction: AGADE develops the product and CAD; 3D printing is outsourced; optical assembly/lens supply are intended to be outsourced to a qualified optical partner. AGADE remains the intended seller and manages the commercial relationship, order coordination, quality acceptance, fulfillment, returns, and customer relationship. Raft is only a candidate printing provider: three historical PETG prototypes exist, but no contract, price, material, or capacity is approved. The proposed quotation is non-binding and is not purchase authorization.

A supplier-oriented control record may track provider, quoted material/color, actual weight, price per gram and per unit, finishing, MOQ, lead time, repeatability, hardware/channel observations, batch identifier, inspection, rework, and release decision. This is a suggested future control model, not a confirmed supplier schema.

Production strategy remains undecided: PRDs describe made-to-order after payment, while planning records also contemplate small pre-produced batches and limited inventory. Preserve this conflict pending founder decision. No new print is authorized before CAD correction of simultaneous temple closure and confirmation of hardware and lens channel. Cash reported 16/12/2026 is R$0; no spending authorized.

See ../decisions/2026-12-16-current-state-and-conflicts.md.



## Founder decision — production strategy (2026-12-16)

The founder has resolved the production-model conflict: AGADE's initial operating strategy is **small pre-produced batches (small series)**, rather than exclusively producing only after each payment. This supersedes the made-to-order assumption in this PRD and the “no frame before payment” rule in PRD 03. Batch quantities, replenishment thresholds, and inventory levels remain undefined until P01 is tested and actual supplier quotations and available capital are known. The production provider remains outsourced; no owned industrial equipment. No print purchase or production spending is authorized now (reported cash R$0).
