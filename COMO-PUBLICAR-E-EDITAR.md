# Como publicar e editar o site da paróquia

## 1. O que deve ir para o GitHub

Envie o conteúdo inteiro da pasta `paroquia-lourdes-site`.

Não envie só o `index.html`, porque as imagens ficam dentro da pasta `assets`.

Arquivos importantes:

- `index.html`
- `padre-joao-maria.html`
- `oracoes-padre-bianor.html`
- `styles.css`
- `script.js`
- `config.js`
- `assets`
- `.nojekyll`

## 2. Como publicar no GitHub Pages

1. Entre em https://github.com
2. Clique em `New repository`.
3. Dê um nome ao repositório, por exemplo: `paroquia-lourdes`.
4. Marque o repositório como `Public`.
5. Crie o repositório.
6. Envie todos os arquivos da pasta `paroquia-lourdes-site`.
7. Entre em `Settings`.
8. Clique em `Pages`.
9. Em `Source`, escolha `Deploy from a branch`.
10. Em `Branch`, escolha `main`.
11. Em pasta, escolha `/(root)`.
12. Clique em `Save`.

Depois de alguns minutos, o GitHub vai mostrar o link do site.

## 3. Como editar com o passar do tempo

Para trocar links de WhatsApp, Instagram, mapa ou grupo de liturgia:

1. Abra o arquivo `config.js`.
2. Troque o link entre aspas.
3. Salve.
4. Envie o arquivo atualizado para o GitHub.

Para mudar textos:

1. Edite o arquivo da página desejada.
2. Página principal: `index.html`.
3. Página do Padre João Maria: `padre-joao-maria.html`.
4. Página das orações: `oracoes-padre-bianor.html`.
5. Salve e envie para o GitHub.

Para trocar imagens:

1. Coloque a nova imagem dentro da pasta `assets`.
2. Use nomes simples, sem acentos e sem espaços.
3. Exemplo: `nova-foto-igreja.jpg`.
4. Troque o nome da imagem no arquivo da página.

## 4. Cuidados importantes

- Mantenha a pasta `assets` junto dos arquivos do site.
- Não apague `index.html`, pois ele é a entrada principal do site.
- Depois de editar no GitHub, aguarde alguns minutos para a mudança aparecer no site.
- Se a imagem não aparecer, confira se o nome no código está igual ao nome do arquivo.
