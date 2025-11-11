#OBYn — Landing “Anunciar imóvel”

Landing estática para anúncios de proprietários (Luanda), hospedada no GitHub Pages.  
Mede PageView e Lead via Meta Pixel.

## Como funciona
- Pixel ID: 1496243298298825
- PageView: dispara no carregamento da página
- Lead: dispara no clique do botão “Anunciar grátis”
- Botão leva ao Google Forms com UTMs

## Publicação (GitHub Pages)
1. Settings → Pages → Source: Deploy from a branch → main (/root)
2. Aguarde 1–3 min e abra o URL gerado

## Testar eventos
- No Gestor de Eventos → “Testar eventos”
- Abrir a landing em janela anónima → ver “PageView”
- Clicar “Anunciar grátis” → ver “Lead”

## Estrutura
- `index.html` — HTML com Pixel e botão (Lead)
- `README.md` — este guia
- `.gitignore` — ignora ficheiros locais
