PATOHOST 5.3.0 — CÓDIGO-FONTE DO PAINEL

Esta pasta contém somente o painel web estático (HTML/CSS/JavaScript) para versionamento no GitHub.

ATENÇÃO: não publique o painel comercial da PatoHost pelo GitHub Pages. A política oficial do GitHub Pages não permite usar o Pages como hospedagem gratuita para operar negócio online ou software comercial como serviço (SaaS). Use uma hospedagem apropriada para o produto, como Cloudflare Pages/Workers, mantendo o código-fonte aqui no GitHub.

O painel usa Firebase Authentication/Firestore. Não envie Config/, Dados/, tokens, service-account JSON, pagamentos.env ou host.env para este repositório. Revise as regras de segurança do Firestore junto do adendo fornecido no pacote do backend.

Backend: repositório separado. A arquitetura usa um celular Principal (único com acesso ao Firestore e credenciais privadas de pagamentos) e dispositivos Hoster (sem Firebase/Pix, autenticados por token individual limitado). Todos hospedam somente sites estáticos; código de clientes não é executado. A Firebase Web API key embutida no painel é configuração pública; nunca publique service account, tokens privados ou pagamentos.env.
