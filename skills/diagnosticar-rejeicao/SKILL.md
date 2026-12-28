---
name: diagnosticar-rejeicao
description: >
  Diagnostica rejeições de NF-e, NFC-e e CT-e com a base de regras de validação da SAC Fiscal. Use
  quando o usuário informar "rejeição 1132", "nota rejeitada", "erro da SEFAZ", "cStat", colar a
  mensagem de uma rejeição, perguntar "como corrigir esta rejeição" ou enviar um XML rejeitado.
---

# Diagnosticar rejeição

Consultar as regras pelo conector sacfiscal. Nunca explicar um código de rejeição de memória. Se o conector não estiver disponível, pedir ao usuário que o conecte e parar.

## Sequência

1. **Identificar** o código (cStat) ou o texto da rejeição e o modelo do documento. Se houver XML de retorno, extrair `cStat`, `xMotivo` e o número do item (`nItem`).
2. **Consultar** `consultar_regras_validacao` com `busca` e `modelo`:
   - `55`: NF-e e NFC-e
   - `57`: CT-e
   - `*`: todos, quando o modelo for desconhecido
3. **Sem resultado**, consultar `consultar_regras_validacao_legado`, que cobre as regras anteriores à reforma. Se o código não trouxer nada, repetir a busca com um trecho do texto.
4. **Ainda sem resultado**, dizer que a regra não foi localizada na base e pedir a mensagem completa. Não supor a causa.
5. **Conferir o código tributário** quando a regra depender dele: `consultar_cst_ibs_cbs` e `consultar_cclasstrib` mostram os indicadores que tornam um grupo obrigatório ou proibido.

A busca pode devolver mais de uma regra. Comparar o campo `mensagem` com o código informado e `rejeicao` com o texto recebido antes de escolher.

NFS-e não é coberta por esta base: avisar em vez de aproximar com regras de NF-e.

## Com XML

Localizar no arquivo o item e o grupo citados pela regra, mostrar o trecho com problema e o trecho corrigido. Usar valores do próprio documento. Os números em `exemploValido` são ilustrativos: não copiá-los para o XML do usuário.

Não orientar a trocar CST ou cClassTrib só para a nota passar. Se o código estiver errado, confirmar a classificação do produto; se estiver certo, corrigir o grupo.

## Resposta

1. **O que aconteceu**: a causa em uma frase, sem jargão.
2. **Onde**: item, grupo e campo.
3. **Como corrigir**: ação objetiva e exemplo de XML.
4. **Regra**: código da regra (`codigo`) e número da rejeição (`mensagem`).

Se a correção depender de uma decisão fiscal, dizer qual é e perguntar.
