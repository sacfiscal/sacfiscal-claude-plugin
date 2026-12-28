# SAC Fiscal para Claude

Conecta o Claude à SAC Fiscal e ensina a usar as consultas, os cálculos e os simuladores da plataforma.

## O que inclui

| Skill | Exemplo de pedido |
|---|---|
| Classificar produto | "Qual o cClassTrib do NCM 30049099 na venda interna?" |
| Calcular tributos | "Calcule ICMS, PIS, COFINS, IBS e CBS deste item" |
| Simular reforma | "Simples puro ou híbrido para o meu faturamento?" |
| Diagnosticar rejeição | "Minha NF-e voltou com a rejeição 1132" |

## Como usar

1. No Claude, abra **Plugins** e escolha **Add > Add marketplace**.
2. Cole o endereço deste repositório no GitHub e confirme.
3. Adicione o plugin **sacfiscal**.
4. Na página do plugin, em **Connectors**, conecte o servidor sacfiscal.
5. Entre com a sua conta da SAC Fiscal.

Para testar, pergunte: "Qual o cClassTrib do NCM 30049099 na venda interna?"

É necessária uma assinatura com acesso ao MCP. As consultas são descontadas do limite diário do seu plano. Para saber o saldo, pergunte ao Claude: "quantas consultas ainda tenho hoje?".

## Dados e privacidade

O plugin se conecta apenas a `api.sacfiscal.io` e não executa programas no seu computador. O servidor recebe os parâmetros de cada consulta (NCM, CFOP, valores, alíquotas e textos de busca), não a conversa. O login é feito na página da SAC Fiscal.

[Política de Privacidade](https://sacfiscal.com.br/politica-de-privacidade/)

## Suporte

sacfiscal@sacfiscal.com.br

## Licença

Uso permitido nos termos do arquivo LICENSE.

## Aviso

Os resultados apoiam a análise fiscal e não substituem a validação do responsável técnico ou do contador.
