---
name: calcular-tributos
description: >
  Calcula os tributos de itens de documento fiscal com as ferramentas da SAC Fiscal. Use quando o
  usuário pedir "calcular ICMS", "calcular ST", "calcular IBS e CBS", "base de cálculo do IBS/CBS",
  "calcular PIS/COFINS", "calcular IPI", "FCP", "conferir os impostos desta nota" ou informar valores
  de um item para calcular os impostos.
---

# Calcular tributos

Fazer os cálculos pelas ferramentas do conector sacfiscal, não de cabeça. Se o conector não estiver disponível, pedir ao usuário que o conecte e parar.

## Regras gerais

- As ferramentas `calcular_*` recebem uma lista `itens`; numerar com `nItem`.
- Alíquotas em **percentual**: 18 significa 18%.
- Campo não informado é tratado como zero. Antes de calcular, confirmar frete, seguro, outras despesas, desconto e IPI quando o usuário não os mencionar, ou declarar que foram considerados zero.
- Não supor alíquota de ICMS, MVA, FCP ou redução de base. Perguntar ou consultar `consultar_tabela_icms`.

## Ordem de cálculo

Cada etapa usa o resultado da anterior:

1. **IPI**: `calcular_ipi_ad_valorem` ou `calcular_ipi_especifico`.
2. **ICMS**: ferramenta do CST ou CSOSN (tabela abaixo). Já calcula a base.
3. **PIS e COFINS**: `calcular_pis0102` e `calcular_cofins0102` (CST 01/02), ou `calcular_pis03` e `calcular_cofins03` (por unidade). Informar `vIcms`: a ferramenta exclui o ICMS da base.
4. **Base do IBS/CBS**: `calcular_base_ibs_cbs`, com `vProd` ou `vServ`, frete, seguro, outras despesas, desconto e os tributos já calculados. A ferramenta soma os valores da operação e deduz ICMS, FCP, ISSQN, PIS e COFINS.
5. **IBS e CBS**: `calcular_cbs`, `calcular_ibs_uf` e `calcular_ibs_municipal`, com a `vBC` da etapa 4. Informar a redução em `pRedAliq` e o diferimento em `pDif`.

### Calendário de 2027

Conforme o comunicado conjunto do CGIBS e da Receita Federal de 23/12/2026:

- **Até 28/02/2027:** PIS, COFINS e IPI continuam sendo cobrados como em 2026. IBS e CBS são destacados na nota em caráter de teste, sem recolhimento.
- **A partir de 01/01/2027:** o destaque de IBS e CBS na nota usa as alíquotas de 2027, não mais as de 2026.
- **A partir de 01/03/2027:** começa a cobrança de CBS, IBS e Imposto Seletivo. Não incluir PIS e COFINS sem confirmar com o usuário que ainda se aplicam ao caso.

Em janeiro e fevereiro de 2027, separar na resposta o que é destacado do que é efetivamente pago. Se o usuário informar uma norma posterior a esse comunicado, seguir a norma.

| Situação do ICMS | Ferramenta |
|---|---|
| CST 00 | `calcular_icms00` |
| CST 10 | `calcular_icms10` |
| CST 20 | `calcular_icms20` |
| CST 30 | `calcular_icms30` |
| CST 51 | `calcular_icms51` |
| CST 70 | `calcular_icms70` |
| CSOSN 101 | `calcular_icms101` |
| CSOSN 201 | `calcular_icms201` |
| CSOSN 202 | `calcular_icms202` |

Para outros CST ou CSOSN, avisar que não há ferramenta específica e não improvisar o cálculo com a de outro código.

## Alíquotas de IBS e CBS

Buscar em `listar_aliquotas_referencia` e usar a linha cuja vigência contém a **data do fato gerador**. As alíquotas mudam a cada ano: não reaproveitar as de 2026 em operações de 2027 em diante. Se o CST ou o cClassTrib não for conhecido, classificar o produto antes.

## Conferência de nota

Se o usuário enviar um XML ou os valores de uma nota, recalcular por item e comparar com o que está no documento. Mostrar apenas as diferenças acima de R$ 0,01 e indicar em qual campo começou a divergência, pois um erro na base se propaga para os tributos seguintes.

## Resposta

Entregar uma tabela com tributo, base, alíquota e valor. Em seguida, listar as premissas adotadas e, se útil, a memória de cálculo.
