PATOHOST 5.4.2 — CÓDIGO-FONTE DO PAINEL

Esta pasta contém somente o painel web estático (HTML/CSS/JavaScript) para versionamento no GitHub.

ATENÇÃO: não use o GitHub Pages gratuito para operar o SaaS comercial. Mantenha o código-fonte no GitHub e publique o painel em uma hospedagem apropriada para o produto.

O painel usa Firebase Authentication/Firestore. Não envie Config/, Dados/, tokens, service-account JSON, pagamentos.env ou host.env para este repositório. A Firebase Web API Key embutida é configuração pública de cliente; service account, Access Tokens e segredos de webhook são privados.

O pagamento se comunica somente com a URL fixa PAY_API HTTPS do Principal. O Access Token Pix e o Access Token Cartão ficam exclusivamente no Principal. O painel não recebe credenciais do Mercado Pago.

ATUALIZAÇÕES 5.4.2
- Backend separa Access Token Pix e Access Token de assinatura/cartão.
- Webhooks usam endpoints distintos /webhook/pix e /webhook/card, com segredos separados.
- API bloqueia cobranças se os dois tokens não pertencerem à mesma conta recebedora.
- PAY_API continua vazio no arquivo de distribuição até o operador configurar o domínio HTTPS estável do Principal.
