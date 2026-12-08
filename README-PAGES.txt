PATOHOST 5.6.5 — PAINEL ESTÁTICO (GITHUB PAGES)

Este diretório contém o index.html e os arquivos estáticos do painel.

ENDEREÇO OFICIAL FIXO
https://jujutsuinfinite987-afk.github.io/PatoHost-Painel/

O painel usa Firebase Authentication e Firestore no navegador para login, perfis, planos, metadados de sites, nós e pagamentos. O conteúdo dos sites é enviado pelo Firebase ID Token à API HTTPS do Principal e armazenado no SQLite do celular Principal. Firebase Storage não é usado.

PAGAMENTO
- A API Pix continua no Principal e usa o endpoint HTTPS dinâmico anunciado pelo nó Principal no Firestore.
- Credenciais Mercado Pago/Pix, service account e segredos de webhook nunca devem ser publicados.

ARQUIVOS DOS SITES
- Uploads de HTML, CSS, JS, imagens, fontes e mídia vão para Dados/.patohost-meta/files.sqlite3 no Principal.
- Os Hosters recebem cópias binárias pela API autenticada do Principal e mantêm cópia local para servir.
- O dispositivo Principal precisa estar acessível para novas publicações e sincronizações.

PUBLICAÇÃO
Publique o conteúdo desta pasta no repositório PatoHost-Painel mantendo o GitHub Pages no endereço oficial acima.


VERSÃO 5.6.5
Ao publicar esta atualização, envie este index.html para o repositório GitHub Pages. O painel descobre storageApiUrl no documento do Principal e valida /__patohost/storage/health antes de transferir arquivos.
