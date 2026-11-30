# DriveOS

Painel de KM e saldo do cartão de abastecimento. Funciona no navegador e pode ser instalado no celular como app.
Os seus lançamentos ficam **somente no seu aparelho** (não vão para o GitHub).

## Colocar no ar (GitHub Pages, grátis)
1. Crie uma conta em github.com.
2. Clique em **+** (canto superior direito) > **New repository**. Nome: `driveos`. Marque **Public** e clique em **Create repository**.
3. Na página do repositório, clique em **uploading an existing file**.
4. Descompacte o zip e arraste para a página **todo o conteúdo da pasta** (index.html, manifest.json, sw.js, README.md e as pastas icons e worker). Clique em **Commit changes**.
5. Vá em **Settings > Pages**. Em **Branch**, escolha `main` e `/ (root)`, depois **Save**.
6. Espere 1 a 2 minutos. O endereço será `https://SEU-USUARIO.github.io/driveos/`.

## Instalar no celular
- **Android (Chrome):** abra o endereço, toque nos três pontinhos e em **Instalar app**.
- **iPhone (Safari):** abra o endereço, toque em **Compartilhar** e em **Adicionar à Tela de Início**.

## Atualizar depois
No repositório, abra o arquivo, clique no lápis, cole a nova versão e faça **Commit changes**. Feche e abra o app duas vezes para ele pegar a atualização.

## Backup
Em **Novo lançamento > Ajustar limites do mês** use **Salvar backup** de vez em quando. Se trocar de celular, use **Restaurar backup**.

## Ler KM por foto (opcional, mais avançado)
O botão da câmera só aparece depois de configurar um servidor próprio, para a chave do Claude não ficar exposta:
1. Crie uma conta grátis em cloudflare.com e vá em **Workers & Pages > Create > Worker**.
2. Cole o conteúdo de `worker/worker.js` e faça o **Deploy**.
3. Em **Settings > Variables and Secrets**, crie o segredo `ANTHROPIC_API_KEY` com a sua chave da Anthropic (console.anthropic.com). Opcional: crie `ALLOWED_ORIGIN` com `https://SEU-USUARIO.github.io` para só o seu app poder usar.
4. Copie a URL do Worker, abra o `index.html` no GitHub, procure `const API_URL=''` (no começo do script) e cole a URL entre as aspas.
Cada leitura gasta uma pequena quantia da sua conta de API.
