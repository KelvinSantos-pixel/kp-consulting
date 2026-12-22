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
- Texto: **Instrument Sans** 400 e 700 (hospedada em `fontes/`, OFL), 18px no computador e 17px no celular, linha 1,6, medida até 68ch. Nada abaixo de 0,8rem; textos de apoio a partir de 0,92rem.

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

## Reforma de 13/12/2026 (vale acima do que estiver diferente aqui)
- Abertura: promessa, um botão principal (WhatsApp) e uma conversa de exemplo, sempre marcada como fictícia.
- Cartões planos e opacos (`#0c1a3a`, `#0f1f44` em faixa clara, `#102a5a` em destaque), sem vidro nem brilho.
- Texto secundário: `#b8c5e6`. Botão principal azul claro com texto escuro; os demais, só contorno.
- Catálogo em abas, um objetivo por vez. Preços: 4 principais abertos, o resto recolhido.
- Cada cartão fechado cabe na área visível (631px no notebook, 763px no celular).

## Página curta (13/12/2026, vale acima do que estiver diferente)
- Duas telas no mesmo `index.html`: `data-v="i"` (início, curta) e `data-v="c"` (todos os serviços). Sem `data-v`, aparece nas duas. Links diretos como `/#edital` abrem a tela certa.
- Preços do início em carrossel (Kelvin, 16/12/2026: não trocar por grade): produtos em `#precos` e kits em `#combos-precos`, cada um com título, fundo e controle próprios (`.carrossel`, `.trilho`). Anda devagar, para com mouse, dedo, foco ou Pausar, e não anda com movimento reduzido. A tabela completa é `#valores`.
- Cartão do carrossel: nome, uma frase, preço, duas linhas curtas e dois botões. Nada além disso.
- A faixa diagonal "Em alta" fica no canto da conversa da abertura.

## Logo (16/12/2026)
- "K" formado por barra branca em duas lâminas e seta azul em dois braços, com filetes de circuito; "K&P" e "CONSULTING" em letras próprias, desenhadas em vetor (não dependem de fonte).
- Arquivos: `logo-claro.svg` (fundo escuro), `logo.svg` (fundo claro), `icone.svg` (aba do navegador, sem os filetes externos).
- O degradê é só do logo; a página continua sem texto em degradê. Ao trocar o logo, atualizar também `previa.png` e o `?v=` no `index.html`.

## Regra 60/30/10 (22/12/2026, reel de @aegiscro enviado pelo Kelvin; vale acima do que estiver diferente)
- 60% azul-marinho do fundo; 30% azul dos cartões e texto claro; 10% azul claro `#5cc8ff`, só no botão que queremos que cliquem e em uma expressão do título da abertura.
- Etiquetas, faixa "Em alta", números dos passos, valores e links de apoio ficam neutros. Verde só para economia e confirmação.
