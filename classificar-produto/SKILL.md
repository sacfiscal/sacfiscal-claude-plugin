---
name: classificar-produto
description: >
  Classifica produtos e serviços para IBS/CBS com as ferramentas da SAC Fiscal. Use quando o usuário
  pedir "classificar este NCM", "qual o cClassTrib", "qual CST de IBS/CBS", "esse produto tem redução",
  "tem CEST?", "é monofásico?", "tributação do produto", ou enviar uma lista de produtos, NCMs ou NBS
  para classificar.
---

# Classificar produto ou serviço

Obter a classificação sempre pelas ferramentas do conector sacfiscal. Nunca informar CST, cClassTrib, anexo, redução ou CEST de memória. Se o conector não estiver disponível, pedir ao usuário que o conecte e parar.

## Dados necessários

- **Produto:** NCM (8 dígitos) e CFOP.
- **Serviço:** NBS.

Sem CFOP, perguntar qual é a operação. Se o usuário só quiser uma visão geral, usar 5102 (venda interna de mercadoria de terceiros) e declarar que foi uma suposição.

Sem NCM, usar `pesquisar_produtos` (`busca`, `pagina` a partir de 0) para levantar candidatos e pedir que o usuário confirme. Não escolher o NCM por ele: a descrição comercial não basta para definir o enquadramento.

## Sequência para produto

1. `consultar_ncm`: confirmar que o código existe e que a descrição corresponde ao produto. Se não corresponder, avisar antes de seguir.
2. `classificar_ncm_cfop`: obter CST, cClassTrib, anexo e redução.
3. `consultar_cclasstrib`, para cada cClassTrib candidato: obter a descrição e as condições de uso.
4. Somente quando for pertinente ou pedido:
   - `consultar_cest_por_ncm`: CEST e possível ICMS-ST.
   - `consultar_monofasico`: PIS/COFINS monofásico. Exige `segmento` (1 indústria, 2 atacado, 3 varejo) e `regime` (1 Simples, 2 Presumido, 3 Real). Perguntar se não souber.
   - `consultar_tabela_icms`: ICMS por UF.
   - `regras_fiscais_por_cclasstrib`: regras ligadas ao código.

## Sequência para serviço

1. `consultar_nbs_lc116_por_nbs`: correlação com a LC 116 e classificação.
2. `consultar_cclasstrib`: condições do código retornado.

## Como ler `classificar_ncm_cfop`

- A resposta traz **três linhas por classificação**: CBS, IBSUF e IBSMUN. Agrupar por `classificacaoTributaria` e não contar como três resultados.
- **Um NCM pode devolver várias classificações.** Exemplo: 30049099 com 5102 retorna 200005 (redução de 100%), 200030 (60%), 200038 (60%, insumo agropecuário) e 515001 (diferimento). Quando houver mais de uma:
  1. listar todas;
  2. explicar o que diferencia cada uma, com base em `observacao` e em `consultar_cclasstrib`;
  3. perguntar o dado que decide (destinatário, finalidade, registro do produto);
  4. nunca escolher sozinho a de maior redução.
- `percentualReducao` é a redução da alíquota, não a alíquota.
- **As alíquotas retornadas podem ser as de 2026** (CBS 0,9 e IBS UF 0,1), mesmo quando a operação é de outro ano. Para outro ano, buscar em `listar_aliquotas_referencia` a linha cuja vigência contém a data e calcular: efetiva = alíquota × (1 − redução ÷ 100).

## Listas

Antes de classificar mais de 20 itens, chamar `consultas_restantes` (não consome consulta) e informar quantas consultas serão usadas. Eliminar combinações repetidas de NCM + CFOP. Entregar em tabela e separar os itens com mais de uma classificação para o usuário decidir.

## Resposta

Começar pelo resultado: CST, cClassTrib, anexo, redução e alíquota efetiva, com o ano de referência. Depois, a condição que justifica o enquadramento e as pendências. Informar que a definição final cabe ao responsável fiscal quando houver mais de uma classificação possível.
