---
name: simular-reforma
description: >
  Simula o impacto da Reforma Tributária em preços, regimes e Simples Nacional com os simuladores da
  SAC Fiscal. Use quando o usuário pedir "simular a reforma", "quanto vai ficar meu preço", "impacto
  do IBS/CBS", "Simples puro ou híbrido", "por dentro ou por fora do DAS", "transição 2026 a 2033",
  "formar preço de venda" ou "conta de volta com ICMS-ST".
---

# Simular a Reforma Tributária

Usar os simuladores do conector sacfiscal. Se ele não estiver disponível, pedir ao usuário que o conecte e parar.

## Escolher o simulador

| Pergunta do usuário | Ferramenta |
|---|---|
| Como fica o preço depois da reforma? | `simular_pos_reforma` |
| Como a carga muda ano a ano? | `simular_transicao` |
| Qual o preço em cada regime? | `simular_regimes` |
| Simples puro ou híbrido? | `simular_simples_puro_hibrido` |
| Simples em um ano específico, de 2027 a 2033 | `simular_regime_simples_nacional` |
| Preço de venda hoje: comércio, indústria ou serviço | `simular_preco_comercio`, `simular_preco_industria`, `simular_preco_servico` |
| Do valor líquido ao valor do produto, e o inverso | `simular_ida_volta_icms_st` |

## Unidade das alíquotas

- **`simular_ida_volta_icms_st` usa fração**: 18% é `0.18`; CBS de 8,4% é `0.084`.
- **Todos os outros usam percentual**: 18% é `18`.

Conferir a unidade antes de cada chamada. Trocar as duas produz um resultado errado sem mensagem de erro.

## Alíquotas

Buscar em `listar_aliquotas_referencia` as do ano simulado e **informá-las explicitamente** quando o simulador tiver os campos. Se ficarem em branco, os simuladores usam padrões próprios, que podem diferir dessa tabela.

Em `simular_transicao`, os campos `cbs`, `ibsUf`, `ibsMun` e `is` são listas de sete posições, nesta ordem: 2026, 2027/28, 2029, 2030, 2031, 2032, 2033. Montar as listas com os valores da tabela de referência.

## Dados a pedir

- **Preço:** custo, margem desejada, setor e tributos atuais.
- **Simples puro × híbrido:** anexo (I a V), `faturamento` acumulado em 12 meses, percentual do custo que gera crédito e, no anexo V, folha de pagamento.
- **Simples por ano:** anexo, `faturamentoMensal`, compras do mês e ano. Aqui o faturamento é **mensal**; no comparativo puro × híbrido é o de 12 meses.
- **Ida e volta:** `modo` IDA (parte de `vProdLiq`) ou VOLTA (parte de `vItem`), quantidade, alíquotas e, com `aplicarSt`, MVA e alíquota de ST.

Pedir de uma vez só o que faltar. Não inventar margem, custo ou faturamento.

## Interpretar

- No Simples, mostrar os dois lados: a carga da empresa **e** o crédito transferido ao cliente. Pagar mais por fora pode compensar quando os clientes são empresas do regime regular; em venda a consumidor final, raramente.
- Repassar os avisos que o simulador devolver em `notaHtml`, `notaMemoria`, `nota` e `mensagemAlerta`, sem as marcações HTML.
- Em `simular_transicao`, `velhoIpiLabel` vem com sinal negativo por convenção: é o tributo antigo embutido no preço. Apresentar o valor sem o sinal.
- Em `simular_ida_volta_icms_st`, conferir `flags` e `dentroTolerancia`. Se houver alerta, apontá-lo e rever as entradas antes de apresentar o resultado.

## Resposta

Começar pela conclusão em uma frase, com o valor da diferença. Depois, tabela comparativa, premissas e alíquotas usadas. Deixar claro que é uma simulação e que a decisão de regime deve passar pelo contador.
