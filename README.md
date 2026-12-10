# UberSky — primeira versão funcional (PWA Android)

Cliente independente do Bluesky/AT Protocol, com interface escura e colunas individuais por perfil.

## Recursos desta versão
- Login no Bluesky usando **senha de aplicativo** (nunca use a senha principal).
- Sessão persistida no dispositivo e renovação automática de access token.
- Coluna da timeline Seguindo.
- Colunas independentes por handle (`app.bsky.feed.getAuthorFeed`).
- Coluna de notificações.
- Coluna de pessoas que você segue; botão para abrir uma coluna individual.
- Curtir/descurtir, repostar/remover repost, responder e copiar link.
- Adicionar/remover colunas e salvar a configuração localmente.
- PWA instalável pelo Chrome no Android.

## Instalar no Android
1. Hospede os arquivos em um endereço HTTPS (por exemplo, GitHub Pages, Cloudflare Pages ou outro host estático).
2. Abra o endereço no Chrome do Android.
3. Faça login com seu handle e uma **senha de aplicativo** criada em Bluesky → Configurações → Privacidade e segurança → Senhas de aplicativo.
4. No menu ⋮ do Chrome, escolha **Instalar app** ou **Adicionar à tela inicial**.

Um site HTTPS é necessário para o Service Worker e a instalação PWA. Abrir `index.html` diretamente como arquivo não oferece a experiência instalável completa.

## Segurança e limitações
- Esta versão inicial usa App Password porque a autenticação OAuth nativa exige registro de cliente e fluxo PKCE/DPoP apropriado. A documentação oficial recomenda OAuth para aplicativos com login próprio. Planejar OAuth antes de distribuição pública.
- A sessão e o token de atualização são armazenados no `localStorage` deste navegador. Use somente em aparelho pessoal e protegido; a opção Sair remove a sessão salva.
- As colunas consultam a API ao abrir/atualizar. Atualização automática contínua e notificações push em segundo plano ainda não estão implementadas.
- Colunas individuais são feeds de autor; a lista de perfis seguidos permite criar cada coluna pelo botão `+ Criar coluna`.
- Esta é uma primeira versão PWA, não um APK nativo assinado. Pode ser instalada como aplicativo pelo Chrome após hospedagem HTTPS.
- Não é afiliado ao Bluesky Social nem à antiga UberMedia.

## Desenvolvimento
Arquivos estáticos: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`.

API utilizada: `https://bsky.social/xrpc/` e endpoints oficiais `com.atproto.server.*`, `app.bsky.feed.*`, `app.bsky.graph.*`, `app.bsky.notification.*` e `com.atproto.repo.*`.
