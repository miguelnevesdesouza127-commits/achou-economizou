# Achou, Economizou – como publicar e atualizar

## Publicar grátis (Netlify)
1. Entre em app.netlify.com/drop.
2. Arraste a pasta `achou-economizou` inteira. Pronto: o site sai com HTTPS.
Alternativa: GitHub Pages (crie um repositório, envie os arquivos, Settings → Pages).

## Atualizar produtos
Abra `index.html` num editor de texto e procure "EDITE OS PRODUTOS AQUI". Mude nome, preco, descricao, categoria, link ou foto entre as aspas duplas. Para um produto novo, copie um bloco `{ ... }` e coloque uma vírgula entre os blocos (sem vírgula depois do último).
- Preço no formato `"23,99"`. Se ficar vazio, aparece "Preço em breve".
- Fotos: salve em `img/` (jpg, png ou webp, nome sem espaços) e escreva `"foto": "img/potes.jpg"`. Use só fotos suas ou com licença.
- Links: só são aceitos `https://s.shopee.com.br` e `https://shopee.com.br`. Link inválido vira botão "EM BREVE".
- Não edite o script abaixo da lista: ele é protegido por um hash de segurança e para de funcionar se for alterado.
- O arquivo `_headers` aplica proteções extras no Netlify. Mantenha-o na pasta.

## Antes de publicar
- Peça revisão jurídica da Política de Privacidade e dos Termos. Os textos não garantem proteção contra processos.
- Se adicionar Google Analytics, Pixel ou formulário, a Política de Privacidade precisa mudar.
