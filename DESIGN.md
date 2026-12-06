# DESIGN.md — K&P Consulting

Ponto de partida: estrutura do DESIGN.md do x.ai (skill awesome-design-md, análise de terceiros, MIT), adaptada. Só o método, nunca a marca.

## Mundo visual
Azul-marinho futurista com vidro líquido (skill menus-de-vidro). Página de tipo **software/serviço de tecnologia** (design-taste-frontend): pode ter fundo de grade e um diagrama com pulsos.

## Cores
| Token | Valor | Uso |
|---|---|---|
| canvas | `#050d24` | fundo da página |
| midnight | `#071433` | fim do degradê do fundo, círculos do mapa |
| ink | `#eef3ff` | texto principal |
| mute | `#a3b3d9` | texto secundário (contraste ≥ 4,5:1 no canvas) |
| accent | `#5cc8ff` | ação principal, destaque do título, botões de vidro |
| hairline | `rgba(255,255,255,.12)` | divisórias e bordas |
| linhas do mapa | `#5cc8ff #6ea8ff #3DDC97 #F2B705 #c08cff #ff6fa3` | uma cor por serviço |

## Tipografia
- Títulos e botões: **Sora** (variável, hospedada em `fontes/`, OFL), 600–800, tracking −0,025 a −0,035em.
- Texto: Segoe UI / system-ui, 17px, linha 1,6, medida até 68ch.

## Superfícies
- Vidro: degradê translúcido em OKLCH + `backdrop-filter: blur(16–20px) saturate(160–180%)`, borda 1px branca a 14%, brilho interno no topo.
- Sem `backdrop-filter`: fundo opaco `#0c1a40`.
- Raio: 22px em cartões, 999px em botões e abas.
- Sombra só com deslocamento (nada de halo colorido).

## Movimento (emil-design-eng)
- Curvas: `--ease-out: cubic-bezier(.23,1,.32,1)`; nunca ease-in.
- Botão: sobe 2px no hover, `scale(.97)` ao pressionar (100–160ms).
- Hover só em `(hover:hover) and (pointer:fine)`.
- Um momento: o mapa do topo desenha as linhas e pulsos correm até "Seu negócio".
- Entrada única do topo ao carregar. `prefers-reduced-motion` desliga tudo.

## Proibido (impeccable)
Rótulo acima de título, texto em degradê, barra lateral em caixa, emoji como ícone, halo colorido.
