# SAC Fiscal para Claude

![Logo da SAC Fiscal](.claude-plugin/icon.png)

Consulte, calcule e simule tributos brasileiros conversando com o Claude. O plugin conecta o Claude à plataforma da SAC Fiscal e ensina a usar as ferramentas na ordem certa, da classificação de IBS/CBS ao diagnóstico de notas rejeitadas.

Feito para software houses, desenvolvedores de ERP e profissionais fiscais e contábeis.

> **English summary:** This plugin connects Claude to SAC Fiscal, a Brazilian tax platform. It includes four skills: product tax classification, tax calculation, tax reform simulation (IBS/CBS), and e-invoice rejection diagnosis. It connects only to `https://api.sacfiscal.io/mcp`, signs in with OAuth, runs no local code, and requires a SAC Fiscal subscription.

## O que você pode pedir

| Skill | O que faz | Exemplo de pedido |
|---|---|---|
| Classificar produto | Encontra CST, cClassTrib, anexo e redução de IBS/CBS por NCM e CFOP, além de CEST e NBS | "Qual o cClassTrib do NCM 30049099 na venda interna?" |
| Calcular tributos | Calcula IPI, ICMS, ICMS-ST, FCP, PIS, COFINS, IBS e CBS por item | "Calcule os tributos de um item de R$ 1.000 com ICMS de 18%" |
| Simular reforma | Compara preços, regimes e a transição de 2026 a 2033 | "Simples puro ou híbrido para o meu faturamento?" |
| Diagnosticar rejeição | Explica a causa e a correção de rejeições de NF-e, NFC-e e CT-e | "Minha NF-e voltou com a rejeição 1132" |

Quando um produto admite mais de um enquadramento, o Claude mostra as opções e pergunta o que falta para decidir.

## Requisitos

- Conta no Claude com suporte a plugins.
- Assinatura da SAC Fiscal com acesso ao MCP. Conheça em [sacfiscal.com.br](https://sacfiscal.com.br).

## Instalação

1. No Claude, abra **Plugins** e escolha **Add > Add marketplace**.
2. Cole `https://github.com/sacfiscal/sacfiscal-claude-plugin` e confirme.
3. Adicione o plugin **sacfiscal**.
4. Na página do plugin, em **Connectors**, conecte o servidor **sacfiscal**.
5. Entre com a sua conta da SAC Fiscal.

No Claude Code, instale com um comando:

```
/plugin install sacfiscal --marketplace sacfiscal/sacfiscal-claude-plugin
```

Para testar, pergunte: "Qual o cClassTrib do NCM 30049099 na venda interna?"

## Limite de consultas

Consultas, cálculos e simulações são descontados do limite diário do seu plano. Para ver o saldo, pergunte: "Quantas consultas ainda tenho hoje?" Essa pergunta não consome consulta.

## Dados e privacidade

- O plugin se conecta apenas a `https://api.sacfiscal.io/mcp`.
- Ele não executa programas nem instala nada no seu computador.
- O servidor recebe somente os parâmetros de cada pedido, como NCM, CFOP, valores, alíquotas e textos de busca. Ele não recebe a sua conversa.
- O login usa OAuth, na página da SAC Fiscal. A sua senha não passa pelo Claude.

Leia a [Política de Privacidade](https://sacfiscal.com.br/politica-de-privacidade/).

## Problemas comuns

| Situação | O que fazer |
|---|---|
| O Claude responde sem consultar a SAC Fiscal | Confira se o servidor está conectado em **Connectors** e peça: "use a SAC Fiscal" |
| O login falha | Tente conectar de novo. Se continuar, escreva para o suporte com a mensagem de erro |
| O conector aparece duplicado | Remova o que você adicionou manualmente por URL e mantenha o do plugin |
| O limite do dia acabou | Aguarde a renovação diária ou fale com o suporte |

## Aviso importante

Os resultados apoiam a análise fiscal e não substituem o contador ou o responsável técnico. As alíquotas vêm das tabelas da plataforma, que podem ser revisadas. Confirme a legislação vigente antes de usar um valor em documento fiscal.

## Suporte

Dúvidas, problemas ou questões de segurança: [sacfiscal@sacfiscal.com.br](mailto:sacfiscal@sacfiscal.com.br). Não publique senhas, tokens nem dados de clientes nas issues deste repositório.

## Licença

Copyright (c) 2026 Marco Polo Monteiro Viana ME (SAC Fiscal). Todos os direitos reservados.

Você pode instalar, usar e adaptar o plugin dentro da sua organização. Não é permitido revender nem redistribuir. Veja os termos em [LICENSE](LICENSE).

Este plugin é desenvolvido pela SAC Fiscal. Claude é uma marca da Anthropic.
