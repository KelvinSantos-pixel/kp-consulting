# Site K&P Consulting

## Estado atual
- **No ar (16/12/2026, preços aprovados pelo Kelvin):** vitrine com Secretária, CRM, Criação de site e Projetos sob medida + 3 kits (Atende e Vende, Estoque Inteligente, Site Vitrine 3D). Licitações saíram (ficam só no K&P Licitações). Estudos `estudo-precos-*`, `catalogo-kp-*` e `kits-kp-*` ficam só no PC (repo público).
- **Pronto, não publicado (ramo `leads-e-texto-simples`):** Busca de Clientes (R$ 490 de montagem + R$ 390/mês, até 300 empresas novas), kits Achar e Atender (R$ 1.190 + R$ 887/mês) e Funil de Vendas (R$ 1.990 + R$ 1.187/mês), textos em linguagem simples (PT e EN) e selos sem promessa de venda ("Comece aqui", "Para aparecer"). **Falta o sim do Kelvin para os preços e para publicar.**
- **Regra da busca:** a lista sai do cadastro da Receita Federal e do site da empresa. Não montar lista para vender a partir do Google Maps (os termos proíbem exportar os dados).
- **`vender-kp`:** atualizada com a vitrine no ar (commit local no `claude-skills`, sem envio). Depois de aprovar a busca, incluir os preços dela.
- Site no ar: https://kelvinsantos-pixel.github.io/kp-consulting/ (GitHub Pages, ramo `main`).
- Logo novo de 16/12/2026 (detalhes em `DESIGN.md`, seção "Logo"). Para saber se já foi publicado: `git log origin/main`.

## Mapa
| Procurar | Onde |
|---|---|
| Página (textos, estilo e scripts) | `index.html` |
| `/en.html` | só redireciona para a página principal |
| Regras de visual | `DESIGN.md` |
| Logo e ícone | `logo-claro.svg`, `logo.svg`, `icone.svg` |
| Imagem de compartilhamento | `previa.png` (mudar o `?v=` no `index.html`) |
| Imagem de telas e fontes | `telas.png`, `fontes/` |
