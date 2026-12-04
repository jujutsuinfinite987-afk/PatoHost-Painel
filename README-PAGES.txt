PATOHOST — PAINEL ESTATICO PARA GITHUB PAGES

Este pacote contem somente a interface do navegador (index.html).
Nao contem agente, API, credenciais de pagamento, chave Firebase Admin ou dados locais.

COMO PUBLICAR PARA TESTE
1. Envie index.html e .nojekyll para a raiz do repositorio PatoHost-Painel.
2. GitHub > repositorio > Settings > Pages.
3. Build and deployment: Deploy from a branch.
4. Branch: main; Folder: /(root); Save.
5. O endereco de projeto sera https://SEU-USUARIO.github.io/PatoHost-Painel/
6. No Firebase Authentication > Settings > Authorized domains, adicione SEU-USUARIO.github.io.
7. Copie a origem https://SEU-USUARIO.github.io para ALLOWED_ORIGINS em pagamentos.env.

ATENCAO: GitHub Pages publica conteudo estatico. O codigo de configuracao web do Firebase
fica visivel no browser e nao e segredo. A protecao dos dados depende das regras do Firebase
e de autorizacao no servidor.

RESTRICAO DO SERVICO: os termos do GitHub Pages dizem que Pages nao pode ser usado como
hospedagem gratuita para operar negocios online, ecommerce ou SaaS comercial. Este pacote
serve para teste/demonstacao nao comercial; nao use para o portal pago de clientes sem
confirmacao escrita do GitHub.
