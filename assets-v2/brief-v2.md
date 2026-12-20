# Brief v2 — Life Captured by I & I (refação TOTAL) → para o Claude codar

> Contexto: prévia de prospecção da Amity Luna Studio para **Life Captured by I & I**
> (Ivan & Irene Cruz, fotógrafos de casamento em San Antonio, TX). A versão atual
> ("The Hinge"/dípticos/viewfinder) foi rejeitada pela Amity como a menos impressionante
> das 5 prévias. Isto é uma **refação total**: conceito, sistema, layout e animações
> novos. Não reaproveitar NADA do HTML atual além dos fatos verificados.
> Curadoria completa em `moodboard-v2.md` (mesma pasta). Fotos em `img-v2/`.

## 1. Conceito (1 frase)
**"The Unbound Album" — a página é um álbum fine-art desmontado sobre uma mesa de luz:
impressões reais com borda branca se sobrepõem em camadas vivas de profundidade, e a
tipografia editorial gigante costura uma folha à outra enquanto o visitante folheia.**

- Unidade de design = a **folha impressa**: borda branca 10–14px, leve ângulo (±2°),
  sombra de papel em 2 camadas, legenda de museu sob a foto, número de fólio no canto.
- Assinatura animada: **a pilha que se rearranja no scroll** — a folha de cima gira
  ~2° e desliza, revelando a de baixo (progresso atrelado ao scroll).
- PROIBIDO repetir da versão antiga: viewfinder/REC/timecode, díptico dividido,
  arco de missão como moldura, selo girando, marquee inclinado, claquete/call sheet.

## 2. Paleta (hex, fechada)
| Papel | Uso |
|---|---|
| `#F7F3EC` porcelana | fundo principal (papel do álbum) |
| `#16130E` tinta | texto, fundos de contraste |
| `#B3122E` rosa-vermelho | acento ÚNICO (vem dos vestidos/rosas das fotos deles) |
| `#B08D57` dourado fosco | fólios, filetes, detalhes |
| `#E5DCCB` pedra | fundos intermediários, verso das folhas |

## 3. Tipografia
- Display gigante editorial: **Cormorant Garamond** (300, com itálico nos acentos) —
  headlines de até ~18vw no desktop, sempre cruzando fotos.
- Rótulos/fólios/UI: **Jost**, caixa alta, letter-spacing largo.
- Legendas de museu: Jost 11–12px, tinta 70%.
- Google Fonts via link (única dependência externa permitida; todo o resto embutido).

## 4. Estrutura seção a seção (camadas + animação de cada uma)

### S0 — Capa do álbum (abertura)
- Fundo porcelana com grão de papel. Centro: uma única impressão (home-15) pequena,
  fólio "Nº 00", e a linha "an album, unbound" em Cormorant itálico.
- Animação: a impressão sobe por máscara (clip-path de baixo para cima) e a capa
  "abre" — a seção inteira desliza para cima revelando o hero, em ~1,2s, sem clique.

### S1 — Hero (3 camadas)
- Camada fundo: home-01 (brinde do casamento, 1500×1000) sangrada, levemente
  escurecida só com overlay tinta 20% (sem mexer na foto).
- Camada meio: home-15 (retrato do casal) como impressão com borda branca, sobreposta
  à direita, ângulo −2°, sombra de papel.
- Camada frente: "LIFE" sólido + "captured" em Cormorant itálico vazado (outline)
  cruzando AS DUAS fotos; fólio "Nº 01 — San Antonio, Texas" em Jost.
- Baixo: prova imediata "★ 5.0 · 70 reviews" + CTA primário "Check your date ↓"
  (âncora para o inquiry) e secundário "DM @lifecapturedbyii".
- Animação: parallax em 3 velocidades nos wrappers (fundo 0,3× / meio 0,6× / frente
  1×), deriva contínua das folhas (±6px, 8s), headline com reveal por linha.
  `transform: none` nos `img` — SEMPRE.

### S2 — Manifesto
- Linha gigante em Cormorant itálico sobre porcelana: *"Two hearts. / Every layer
  of the day."* — com home-03 (close testa-com-testa) como impressão pequena
  sobreposta à segunda linha, e uma faixa horizontal de impressões mini (home-02,
  home-13, proposal-05) deslizando em movimento perpétuo atrás do texto.
- Animação: faixa perpétua (loop 40s), reveal por linha da headline, deriva da folha.

### S3 — Capítulos (a pilha que se rearranja)
- Três pilhas de impressões, uma por capítulo, cada uma com 2 folhas sobrepostas:
  - **Weddings** — home-13 (noite/festa) sobre home-01 (reuso ok, menor)
  - **Proposals** — proposal-07 ("SHE SAID YES") sobre proposal-01
  - **Engagements** — home-02 sobre home-12
- Ao rolar, a folha de cima de cada pilha gira ~2° e desliza 24px, revelando a de
  baixo (scroll-linked). Rótulo do capítulo em Jost + "from $999" SÓ em Weddings
  (preço real do Zola); Proposals/Engagements = "Ask us".
- Faixa secundária discreta: "Also: maternity · family · branding" com home-09 e
  home-06 como miniaturas — sem virar seção.

### S4 — A mesa de luz (galeria em camadas)
- Colagem livre (sem grade): home-12 (arco de missão, retrato, folha âncora grande),
  home-08 (P&B do véu), home-04 (vermelho dramático), proposal-03 (mão beijada),
  home-03 (reuso do close, outro corte de moldura) — tamanhos e ângulos variados,
  sobreposições reais de papel, legendas de museu com nomes reais dos casais
  (Samantha & Fernando; Marisol & Herbert; Salma & Nicholas; Petra & David;
  Mark & Dayana).
- Animação: parallax por folha (velocidades alternadas), reveals por máscara,
  deriva contínua. Desktop: a colagem "respira" em 2 colunas deslocadas;
  mobile: pilha vertical com sobreposição parcial (folha cobre ~18% da anterior).

### S5 — A história do proposal (centro narrativo)
- Sequência de 3 atos em impressões grandes, ligadas por filete dourado:
  1. proposal-01 — "He had the ring. She had no idea." (o "shhh")
  2. proposal-06 — "One knee. One question."
  3. proposal-07 — "She said yes." (a foto já diz o resto)
- Animação: cada ato entra por máscara conforme o scroll; o filete dourado se
  desenha (scaleY no filete, não em foto). Esta seção vende o diferencial deles:
  eles fotografam proposals completos, não só casamentos.

### S6 — Prova social
- Fundo tinta. Numerais gigantes em Cormorant: "5.0" (count-up) + "70 reviews on
  Zola & Google" + "from $999".
- Três depoimentos reais, como legendas de museu ampliadas, com nome do casal:
  - Salma & Nicholas — "They captured our beautiful wedding day, can't recommend
    them enough… 10/10!" (fonte: Pixieset público)
  - Kevin & Raquel — "…every detail we could ever imagine was captured!"
    (fonte: Pixieset público)
  - Petra & David — "The photos came out amazing and perfectly captured the whole
    vibe of the day." (fonte: Pixieset público)
- proposal-05 (anel na tulipa) como impressão lateral pequena. Nada de estrelas
  decorativas inventadas além da nota real; nada de review sem nome/fonte.

### S7 — Collections (ledger sobre porcelana)
- Tabela editorial simples, linhas com filete pedra:
  - Weddings — from $999 (real, Zola)
  - Proposals — Ask us
  - Engagements — Ask us
  - Maternity & Family — Ask us
- Nota honesta em Jost pequeno: "Every date is quoted personally by Ivan & Irene."
- PROIBIDO inventar pacote, hora de cobertura, entregáveis ou desconto.

### S8 — About (Ivan & Irene)
- Sem retrato real deles (não existe em fonte oficial acessível — NÃO inventar,
  NÃO usar foto de banco, NÃO repetir desenho de linha da v2).
- Solução: impressão do trabalho deles (home-15, reuso pequeno) + texto curto e
  factual: casal de fotógrafos em San Antonio, estilo editorial, "two shooters,
  one story" como fato do formato (são dois fotógrafos), reviews como prova.
- Qualquer fato biográfico além disso só entra com fonte citada no código
  (comentário HTML) — na dúvida, fora.

### S9 — Inquiry (o "check your date")
- Formulário em 3 passos (um por vez, com progresso em fólios "01 · 02 · 03"):
  1. Data do evento (input date)
  2. Capítulo (Weddings / Proposal / Engagement / Other)
  3. Local/venue + nomes do casal (texto livre)
- Saída: monta a mensagem completa em inglês, mostra para copiar com um toque e
  botão "Open Instagram DM" → https://ig.me/m/lifecapturedbyii (DM deles; sem
  WhatsApp — não há número público, NÃO inventar).
- Fólio final: "Nº ∞ — your date here" + logo-monograma (dois retângulos
  sobrepostos com `&` dourado).

## 5. Fotos por seção (arquivos em `img-v2/`, 1500px, EXIF Canon dos próprios)
- Hero: `home/home-01.jpg` (fundo) + `home/home-15.jpg` (impressão)
- Capa: `home/home-15.jpg` (mini)
- Manifesto: `home/home-03.jpg` + faixa (`home/home-02.jpg`, `home/home-13.jpg`,
  `proposal/proposal-05.jpg`)
- Capítulos: `home/home-13.jpg`, `proposal/proposal-07.jpg`, `proposal/proposal-01.jpg`,
  `home/home-02.jpg`, `home/home-12.jpg`; miniaturas `home/home-09.jpg`, `home/home-06.jpg`
- Galeria: `home/home-12.jpg`, `home/home-08.jpg`, `home/home-04.jpg`,
  `proposal/proposal-03.jpg`, `home/home-03.jpg`
- Proposal story: `proposal/proposal-01.jpg`, `proposal/proposal-06.jpg`,
  `proposal/proposal-07.jpg`
- Prova: `proposal/proposal-05.jpg`
- About: `home/home-15.jpg` (pequena)
- Otimização: converter para WebP q≈74 nos tamanhos de exibição (retratos ~760px,
  paisagens ~1100px), embutir em base64 no HTML único. Alvo: arquivo total ≤ 1,6 MB.

## 6. Restrições técnicas (inegociáveis)
1. **Um único arquivo HTML autocontido** (fotos base64; só o Google Fonts é externo).
2. **Mobile 390×844 e desktop 1366×900 sem overflow horizontal** (conferir os dois).
3. **Sem zoom/scale em foto, nunca:** `transform: none` em todo `img`; movimento só
   em wrappers/molduras (translate/rotate) e em clip-path das máscaras.
4. **Animação contínua obrigatória mesmo com `prefers-reduced-motion`:** NÃO incluir
   bloco de reduced-motion que desligue animações (o aparelho da Amity usa essa
   configuração e ela precisa VER o movimento). Deriva, faixa perpétua, parallax e
   count-ups rodam sempre; JS com fallback se `IntersectionObserver` falhar.
5. **Inquiry funcional ponta a ponta:** 3 passos, mensagem montada, copiar + link
   de DM reais e testados.
6. **Nada inventado:** preço só o real (from $999, Zola); prova só a real
   (5.0 · 70, Zola + Google; depoimentos nomeados do Pixieset); sem telefone/
   WhatsApp (não há público); sem pacote/entregável não publicado.
7. Inglês em toda a página (mercado EUA), tom editorial caloroso — sem cara de
   template Showit bege, sem "book now!!!" genérico.
8. Performance: lazy-decoding nas fotos fora da primeira tela, `width/height`
   declarados, total ≤ 1,6 MB.

## 7. Entrega esperada do Claude
- O `index.html` completo + lista do que foi verificado (overflow nos 2 tamanhos,
  animações com reduced-motion emulado, inquiry testado) e do que ficou pendente.
- A Luz (maestrina) revisa contra este brief e o `moodboard-v2.md` antes de publicar
  e antes de qualquer contato com o cliente. **Não contatar o cliente.**
