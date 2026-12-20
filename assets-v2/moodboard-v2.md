# Moodboard v2 — Life Captured by I & I (refação TOTAL)

> Pedido da Amity (20/12/2026): a prévia atual ("The Hinge", dípticos + viewfinder) é a menos
> impressionante das 5. Refazer do zero, outro conceito, front-end em várias camadas,
> animações ricas, fotos reais. Cliente com alto potencial de fechar — nível máximo.
> Este documento é a curadoria + direção. O brief de execução está em `brief-v2.md`.

## Ficha reconfirmada (20/12/2026)
- Ivan & Irene Cruz, San Antonio, TX — fotografia editorial de casamento (também proposals,
  engagements, maternity, família, branding).
- Instagram @lifecapturedbyii — 2.447 seguidores, 3.319 seguindo (lido 20/12/2026);
  bio/link aponta para o Pixieset. Contato = DM no Instagram (sem telefone público).
- Pixieset público: lifecapturedbyiandi.mypixieset.com — galerias reais + 26 depoimentos.
- Zola: casamentos **from US$ 999**; prova social **5.0 · 70 avaliações (Zola + Google)**
  — número corrigido na curadoria de 20/12/2026 (crawls antigos variavam 70–76; usar 70).
- Eles TÊM Pixieset + Zola (não é "sem presença") — o site vende o salto: casa própria
  que impressiona e converte, além da galeria alugada.

---

## CONCEITO NOVO (1 frase)

**"The Unbound Album" — a página é um álbum fine-art desmontado sobre uma mesa de luz:
impressões reais com borda branca se sobrepõem em camadas vivas de profundidade, e a
tipografia editorial gigante costura uma folha à outra enquanto o visitante folheia.**

Por que é o oposto do atual: sai o viewfinder/REC/díptico dividido (v2), sai o arco +
selo girando + marquee (v1). Entra o objeto físico que todo casal de fotógrafo entende —
a **folha impressa** — como unidade de design: borda branca de impressão, leve ângulo,
sombra real de papel sobre papel, legenda de museu embaixo, número de fólio. Nada de
grade, nada de moldura digital: é papel sobre papel, em camadas.

Elemento-assinatura: **a pilha de impressões que se rearranja** — ao rolar, as folhas
deslizam umas sobre as outras (a de baixo aparece, a de cima gira 1–2° e estaciona),
como mãos folheando o álbum. O texto gigante cruza POR CIMA das fotos (sólido) e
POR BAIXO de outras (vazado), criando a terceira camada.

---

## Referências reais (o que pegar / o que evitar)

1. **ADOVASIO — Awwwards Site of the Day (05/03/2026), destination wedding, Itália**
   (awwwards.com / post do @awwwards)
   - Pegar: abertura cinematográfica com a foto como capa de revista; "Featured Weddings"
     como capítulos nomeados por casal; hierarquia visual de masterclass — uma foto manda,
     o resto respira.
   - Evitar: minimalismo europeu frio e distante; o público texano deles é caloroso e
     latino — o site precisa de calor, não de gelo.

2. **OBSESD — Wedding Photography, Awwwards Honorable Mention (mai/2025)**
   - Pegar: pôster tipográfico forte + fotografia editorial sem medo de ocupar a tela;
     prova de que nicho casamento ganha prêmio com tipografia, não só com foto bonita.
   - Evitar: escurecer tudo; a v2 atual já pecou por ser "díptico escuro" — a v3 é clara,
     papel porcelana, luz de mesa.

3. **KT Merry (ktmerry.com) — via Zarla/Rosetta, fotógrafos de luxo**
   - Pegar: wordmark gigante SOBRE a foto (a marca vira camada do layout, não logo no
     canto); uma única frase de posicionamento embaixo, sem tagline empilhada.
   - Evitar: depender de venues de luxo nomeados como prova — a prova deles é review
     real (5.0/70) e depoimento nomeado, e é isso que entra.

4. **Jose Villa (josevilla.com) — via Rosetta Systems, "Best Wedding Photographer Websites 2026"**
   - Pegar: portfólio sequenciado como edição de revista — imagens grandes, sem pressa,
     em pares curados em vez de grade de thumbnails brigando. É a lógica do "folhear".
   - Evitar: ritmo lento demais para celular; aqui cada "folha" chega com movimento
     contínuo, não espera clique.

5. **Sam Hurd (samhurd.com) — via Rosetta Systems**
   - Pegar: imagem experimental e EM CAMADAS combinando com texto igualmente específico
     e confiante — a cópia acompanha a ousadia visual ("in layers" vira linguagem da página).
   - Evitar: experimentalismo que esconde preço/contato; aqui preço real e DM ficam a
     um toque, sempre.

6. **"Beyond Photography — Designing a Cinematic Wedding Website" (Medium, dez/2026)**
   - Pegar (técnica): reveal de imagem por máscara (clip que abre de baixo para cima),
     parallax com camadas em velocidades diferentes, galeria horizontal movida pelo
     scroll, headline com reveal por linha. GSAP ScrollTrigger é o padrão da indústria
     para isso — no nosso caso, recriar a lógica em JS puro (arquivo único, sem CDN pesada).
   - Evitar: a sugestão nº 1 deles é "slow scale 1.08 → 1" na foto — **PROIBIDO aqui**
     (regra da casa: zoom/scale em foto cropa e buga). Todo movimento acontece nas
     MOLDURAS e nas camadas (translate/rotate/clip), nunca no `img`.

7. **Alyssa Nikole Photography — via Zarla (Austin, TX)**
   - Pegar: hero em 3 colunas/camadas com a foto central mandando e serifa grande
     misturada com acento itálico manuscrito — calor editorial texano, não template.
   - Evitar: seção de história longa demais; a história aqui é contada pelas folhas
     do proposal (foto 01 → 06 → 07), não por textão.

8. **O próprio acervo deles (Pixieset oficial)** — a referência mais importante
   - Pegar: o vermelho vivo dos vestidos e das rosas (vira o acento da paleta), o arco
     de missão de San Antonio (home-12), o gesto "shhh" com a caixinha do anel
     (proposal-01) — storytelling que nenhum banco de imagem entrega.
   - Evitar: as fotos de branding/quinceañera/maternidade no hero — casamento manda;
     os outros capítulos entram só na faixa de capítulos, sem roubar a capa.

---

## Sistema visual

- **Paleta (nova — sai vinho/champagne/blush da v2, sai ferrugem da v1):**
  - Porcelana (papel): `#F7F3EC`
  - Tinta (quase-preto quente): `#16130E`
  - Rosa-vermelho (dos vestidos/rosas deles — acento único): `#B3122E`
  - Dourado fosco (detalhes, fólios): `#B08D57`
  - Pedra (fundos intermediários): `#E5DCCB`
- **Tipo (nova — sai Bodoni Moda/Space Grotesk):**
  - Display editorial gigante: **Cormorant Garamond** 300 + itálico (linhas de até 18vw)
  - Rótulos, fólios e UI: **Jost** (geométrica tipo Futura), caixa alta espaçada
- **Logo autoral:** monograma de impressões — dois retângulos de "foto" sobrepostos em
  ângulo (um porcelana, um tinta) com o `&` em Cormorant itálico dourado na interseção.
  Nada de viewfinder, nada de arco, nada de círculo.
- **Textura:** sombra de papel realista (2 camadas de box-shadow), borda branca de
  impressão de 10–14px em toda foto, leve grão de papel no fundo porcelana (SVG noise
  embutido, opacidade baixa).

## Camadas & animação (regras da casa, inegociáveis)
- **3 profundidades sempre:** fundo (foto sangrada ou pedra) → meio (impressões
  sobrepostas) → frente (tipografia gigante cruzando). Parallax por camada:
  translateY em velocidades diferentes nos WRAPPERS — `transform: none` no `img`, sempre.
- **Contínuo, mesmo com reduced-motion:** deriva lenta das folhas (±6px, 7–9s),
  faixa de impressões em movimento perpétuo, fólios com count-up ao entrar, setas e
  o `&` respirando. NENHUM bloco `@media (prefers-reduced-motion)` desligando nada;
  conferir emulado no aparelho antes de mostrar.
- **Reveals por máscara:** cada folha entra com clip-path abrindo de baixo para cima
  + deslize da camada — nunca fade genérico sozinho, nunca scale na foto.
- **A pilha se rearranja no scroll:** na seção de capítulos, a folha de cima gira
  ~2° e desliza, revelando a de baixo (progresso atrelado ao scroll, não a clique).

---

## Fotos reais — 23 novas baixadas (Pixieset oficial, 1500px, EXIF Canon deles)

Pasta: `img-v2/home/` (15, da home/depoimentos do Pixieset) e `img-v2/proposal/`
(8, da galeria pública "Mark & Dayana's Proposal"). Inspeção visual feita foto a foto.

### Escalação principal (onde cada uma entra)
| Arquivo | O que é | Entra em |
|---|---|---|
| home-01.jpg | Casamento Kevin & Raquel brindando, fundo preto, alegria explodindo (1500×1000) | **Hero — camada de fundo** |
| home-15.jpg | Casamento Salma & Nicholas, ângulo baixo, véu e terno (1500×2251, retrato) | **Hero — impressão sobreposta** |
| home-12.jpg | Casal sob o arco de missão de pedra, San Antonio (1500×2249, retrato) | Galeria "mesa de luz" — folha âncora |
| home-08.jpg | Beijo sob o véu em P&B, Marisol & Herbert (1500×1000) | Galeria — folha P&B de contraste |
| home-03.jpg | Close testa-com-testa, noiva de renda, Petra & David (1500×1000) | Manifesto — detalhe íntimo em camada |
| home-04.jpg | Casal de vermelho com rosa em chamas, noturno (1500×2249, retrato) | Galeria — folha dramática (origem do acento `#B3122E`) |
| proposal-01.jpg | O "shhh": ele com a caixinha do anel atrás dela, arco de rosas (1500×1000) | História do proposal — ato 1 |
| proposal-06.jpg | De joelhos, o pedido (1500×2250, retrato) | História do proposal — ato 2 |
| proposal-07.jpg | "SHE SAID YES" em peças + o anel, sobre vermelho (1500×1000) | História do proposal — ato 3 / fecho gráfico |
| proposal-05.jpg | Macro: anel sobre tulipa (1500×2250, retrato) | Detalhe entre seções / fundo da prova social |
| proposal-03.jpg | Ele beijando a mão dela, chapéu preto, dramático (1500×2250, retrato) | Galeria — folha retrato |
| home-02.jpg | Casal entre folhagem verde, leve (1500×1000) | Capítulos — Engagements |
| home-13.jpg | Casal à noite com buquê de balões de coração (1500×1000) | Capítulos — Weddings (noite/festa) |
| home-06.jpg | Família em contraluz dourado (1500×2249, retrato) | Faixa de capítulos — Family & more |
| home-09.jpg | Maternidade de vermelho no campo (1500×1000) | Faixa de capítulos — Maternity |

### Baixadas e NÃO escaladas (ficam na pasta, uso futuro)
home-05 (ultrassom/maternidade), home-07 (branding cílios), home-10 (casal na pedra,
escura e distante), home-11 (branding escritório), home-14 (retrato quinceañera),
proposal-02, proposal-04, proposal-08 (repetem o arco de rosas do proposal).

### Fontes e bloqueios (honesto)
- ✅ **Pixieset oficial** (lifecapturedbyiandi.mypixieset.com): download direto em
  1500px funcionou para home + galeria do proposal — é a fonte de TODAS as 23.
- ⚠️ **Instagram @lifecapturedbyii**: perfil abre (2.447 seguidores), mas as fotos dos
  posts não vêm no acesso sem login neste ambiente — nada foi baixado de lá nesta etapa.
  Se a Luz principal quiser posts específicos, precisa da sessão logada dela.
- ⚠️ **Zola**: usado só para prova social e preço (texto), sem download de foto.
- ⚠️ Retrato real do Ivan & da Irene: segue sem fonte oficial acessível (mesmo achado
  da curadoria de 20/12) — a seção About usa foto do trabalho deles + texto, sem inventar.

## Prova social real (para o brief)
- **5.0 · 70 avaliações (Zola + Google)** — reconfirmado na curadoria de 20/12/2026.
- Depoimentos reais nomeados (Pixieset público deles):
  - Salma & Nicholas: *"They captured our beautiful wedding day, can't recommend them
    enough… 10/10!"*
  - Kevin & Raquel: *"…every detail we could ever imagine was captured!"*
  - Petra & David: *"The photos came out amazing and perfectly captured the whole vibe
    of the day."*
  - Dayana C. (Zola, já usada na v2, conferir palavra por palavra na execução).
- Preço real único: **Weddings from US$ 999 (Zola)**. Todo o resto = "Ask us".
