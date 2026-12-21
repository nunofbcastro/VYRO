---
name: pen-design
description: Como trabalhar corretamente em ficheiros .pen no pen.dev (MCP pencil) — ecrãs, layouts, redesigns, design systems, ícones, splash e animações. Usar SEMPRE que o utilizador mencionar pen, pen.dev, template.pen, ecrãs/layouts/mockups no pen, propostas de redesign (Duolingo, Apple, Linear, glass...), ou pedir para "passar os ecrãs para o .pen"/organizar o ficheiro. Ensina a investigar a app real e as guidelines antes de desenhar, definir tokens/tipografia antes dos ecrãs, usar o sistema de ícones próprio (nunca glifos Unicode), aplicar a direção Apple Glass atual (preto sólido, vidro, acento branco — sem azul nem roxo), e verificar por screenshot antes de guardar.
---

# pen-design — fazer .pen da maneira correta

Trabalhar em `.pen` é desenhar produto, não encher frames. A ordem importa: **investigar → tokens → fundação → ícones → shell → ecrãs → verificar → guardar**. Saltar etapas foi o que produziu layouts inconsistentes.

## 0. Ler a documentação do pen.dev primeiro

Antes do primeiro `execute`:

1. `read_skill({})` (SKILL.md), `pen-schema.md` e `execute.md` — obrigatórios.
2. Guia por tipo de trabalho: `guide/web-app.md` (ecrãs desktop), `guide/mobile-app.md` (mobile), `guide/components.md` (componentes/variantes), `guide/design-system.md` (DS), `generate.md` (imagens/ícones gerados) — só o relevante.
3. `get_app_state()` para encontrar o documento aberto e o seu `uri`; abrir com `open_document` se necessário. Trabalhar **só** no URI que o utilizador indicou.

## 1. Investigar antes de desenhar (não inventar)

- **App real primeiro:** ler as fontes de verdade do projeto — ex. Auvemio: `desktop/src/styles/globals.css` (tokens dark/light), `desktop/src/components/ui.tsx` (variantes reais de Button/Card/Badge/Tabs/Modal), `desktop/src/App.tsx` (shell, navegação, labels PT), `mobile/src/ui/theme.ts` + `mobile/src/ui/components.tsx` (tema mobile, botões/campos/pills), ecrãs reais em `desktop/src/features/*` e `mobile/app/*`. Os textos dos ecrãs devem ser os textos *reais* da app (em pt-PT quando a app é pt-PT), com dados plausíveis e consistentes entre ecrãs.
- **Guidelines externas quando há direção nova:** pesquisar antes (web) e aplicar o que se encontra, citando a fonte no ficheiro quando relevante:
  - Apple HIG (Icons/SF Symbols): metáfora familiar ligada à ação; consistência total de tamanho/detalhe/peso de traço/perspetiva; peso do ícone casa com o texto adjacente; alinhamento ótico por padding, não por centro geométrico.
  - Duolingo (design.duolingo.com): shape language de 3 formas visuais, tudo arredondado; olhos em *pill* (nunca ovais); sombras em pill; personagens com 1–2 formas simples por parte (~15 formas); fundos brancos/pastel, nunca cinzento.
  - Direções tipo Linear/Stripe/Apple: parcimónia — um acento, hairlines em vez de sombras, densidade calma.
- **Se a direção não está fechada, perguntar** (direção + âmbito) em vez de produzir várias versões rasas. Uma direção bem executada vale mais do que cinco superficiais.
- Registar decisões do utilizador que sejam permanentes (ex.: “fundo preto sólido, não aurora”, “sem azul nem roxo → acento branco”) no ficheiro (página de conceito) e cumpri-las em todos os ecrãs seguintes.

## 2. Tokens primeiro (variáveis do documento)

Definir tudo em `SetVariables` antes dos ecrãs; **nunca** espalhar hex soltos pelos ecrãs:

- Cores semânticas dark e light (`bg`, `card`, `border`, textos, estados) + paleta mobile própria quando existir (não reutilizar a do desktop à força).
- Espaçamentos (escala de 4: 4/8/12/16/20/24/32…), raios (controlos/cartões/pill), alturas de controlos (botão, input, nav item, touch target mobile), tamanhos de ícone.
- Variáveis existentes não se sobrescrevem por acidente: ler `GetVariables()` primeiro e fundir (merge), mantendo nomes que ecrãs antigos já usam.

## 3. Fundação antes dos ecrãs

Página de fundação (DS) antes de qualquer ecrã de produto:

- **Cores:** grelha de swatches com nome do token + hex + uso (dark e light).
- **Tipografia:** escala completa com nome, tamanho, peso, line-height, tracking, uso e amostra renderizada no próprio tamanho. Refletir os tamanhos *reais* da app; quando a proposta desvia (ex.: título de página maior), assinalar como desvio deliberado. Pesos usados: 400/500/600/700. Números/durações em tabular-nums.
- **Espaçamento/raios/ícones/sombras:** escala visual com valores, raios exemplificados, tamanhos de ícone, elevação/foco/opacidades de estado.
- **Anatomia:** shell desktop e mobile com medidas (titlebar, sidebar, paddings, margens, tab bar, safe areas) — é o molde de todos os ecrãs seguintes.

## 4. Ícones — sistema próprio, nunca glifos

**Proibido:** usar caracteres Unicode como ícones (⌂ ▦ ☑ ♪ ● ✦ ⚙ ⛉ ◆…). Não têm grelha, variam por fonte/SO e misturam traços.

Regras (ver `references/icons.md` para o dicionário de paths e o builder):

- Grelha 24×24, padding seguro de 2px, caps/joins arredondados, sem fill.
- Traço proporcional ao tamanho: `tamanho/12` (24→2, 20→1.7, 16→1.3, 14→1.15); exceção documentada só para estilos chunky (ex.: Duolingo, `tamanho/8.5`).
- Cor = cor do texto adjacente (herdar do contexto; em tiles coloridas, branco ou preto conforme o fundo).
- Metáforas familiares e diretas: casa=início, calendário=reuniões, check-square=tarefas, sliders=definições (como na app), escudo=privacidade, chama=streak, relógio=prazos, gauge=utilização.
- Tamanhos nomeados: 14 (denso), 16 (padrão), 20 (nav/tab bar), 24 (destaque), 32 (hero/spec).
- Para imagens/ilustrações (mascote, hero): `Generate` (ai/svg/icons) conforme `generate.md` — uma frame placeholder por asset, nunca redesenhar por cima de geração pendente, e verificar chegada com leitura pequena, espaçada.
- Ao substituir glifos antigos: recolher os nós `Ícone*`, inserir a frame do ícone no mesmo índice do pai, apagar o glifo, e confirmar contagem (restantes = 0).

## 5. Shell consistente em todos os ecrãs

Replicar exatamente a mesma shell; só muda o conteúdo:

- **Desktop:** titlebar (altura, pesquisa, ação primária, controlos), sidebar (largura, grupos, item 32px com ícone+label+contador, secção de projetos, Definições + chip de privacidade no fundo), conteúdo com padding e gap constantes, `PageHeader` uniforme (título + subtítulo + ações).
- **Mobile:** status bar, header de marca (símbolo + título) ou botão voltar, margens laterais, tab bar inferior — se for flutuante em pill, aumentar o padding inferior das listas para não ficarem por baixo.
- Um ecrã = uma pergunta dominante + uma ação primária. Estados sempre que existam: hover/selecionado, disabled (40–50%), loading (spinner, não texto), vazio (EmptyState com ação), erro junto ao campo.
- Hierarquia por tamanho+peso, não por cor. Cor semântica só onde muda uma decisão (atraso, sucesso, aviso).

## 6. Tabelas e listas principais: full-height com scroll interno

Quando uma tabela/lista é o **único conteúdo abaixo do cabeçalho**, ela ocupa **toda a altura restante** do ecrã (não fica curta com vazio em baixo):

- Cartão da tabela com `height: "fill_container"` dentro da coluna de conteúdo.
- Linhas suficientes para encher (clonar a última linha e renomear textos com `renameIn`); o excesso fica cortado pelo `clip` — é esse o “scroll”.
- Scrollbar fina dentro do cartão, à direita (rect absoluto 5×110, branco 20–30%, radius 999), mantendo o rodapé fixo quando existir (inserir clones antes do rodapé).
- Se houver conteúdo abaixo (ex.: briefing, sugestões), a lista flexiona e esse conteúdo fica visível no fundo — não forçar full-height nesses casos.

## 7. Direção Apple Glass atual (preferência registada do utilizador)

Quando a direção for Apple Glass, aplicar exatamente isto (foi o resultado de várias correções do utilizador):

- **Fundo preto sólido `#000000`** em todos os ecrãs — nada de aurora/mesh/gradientes decorativos (como o Notes da Apple em dark).
- **Materiais de vidro:** cartões `fill #FFFFFF0F` (6%) + `background_blur` 20 + borda `#FFFFFF24` (14%), raio 20; toolbar/sidebar em vidro mais forte (`#FFFFFF12–14`, blur 24, raio pill/28).
- **Acento branco neutro:** primários brancos com texto preto, links em branco suave, seleção em branco translúcido. **Sem azul (`#0A84FF`) e sem roxo/violeta (`#7C5CFF`)** — o utilizador rejeitou ambos. Cor só em pills de estado (verde/âmbar/vermelho com ponto).
- Tipografia grande e leve nos títulos (Large Title ~27–28/700), secundários em branco 60%/40%.
- Ícones monocromáticos (branco 100% ativo / 60% inativo), sem tiles coloridos — exceção: tiles coloridas sólidas só na variante Apple Dark (não-Glass), se for pedida.

## 8. Motion e splash (com valores reais, não inventados)

- Extrair durações/curvas do código da app quando existirem (ex.: `fade-up 180ms cubic-bezier(.16,1,.3,1)` no desktop; breathe 1600ms, ripple 2000ms com delays 0/650/1300ms e blink 500ms no microfone mobile) e documentá-las numa página Motion & Splash.
- Splash: mobile (390×844, logo + onda + loading + versão) e desktop (janela), fundo preto sólido, logo em tile branca com barras pretas.
- Storyboards representam sequências com estados datados (0ms → 300ms → 900ms → 1200ms) e anéis do microfone em t=0/+650/+1300ms — nunca “animações” decorativas sem timing.
- Loops só onde há atividade real (a gravar, a sincronizar, a carregar). Respeitar `prefers-reduced-motion` (documentar o comportamento ~0ms).

## 9. Construir com o `execute` sem partir o ficheiro

Lições operacionais (cada uma custou uma chamada falhada):

- **Ajuda não persiste:** funções e `const`/`let` definidos numa chamada `execute` não estão disponíveis na seguinte. Só dados atribuídos **sem declaração** (ex.: `ICONS = {...}`) persistem — e mesmo esses podem reiniciar entre sessões/turnos. **Redefinir helpers (txt/fr/rect/icon) em cada chamada** e verificar `typeof ICONS` antes de reutilizar.
- **`txt()`:** aceitar peso passado na posição da largura (`(…, "fill_container", "600")` ou `(…, "600")`): se `w` for `"400"|"500"|"600"|"700"`, é peso; se for string numérica, é largura. Texto com largura usa sempre `textGrowth: "fixed-width"` para quebrar linhas (sem isto, textos longos transbordam e ficam cortados).
- **Validações do schema:** `alignItems` só `"start"|"center"|"end"` (nunca `"baseline"`); raios/valores numéricos não podem vir como strings soltas — coagir com `+w` quando necessário; `rect()` com (x,y) não existe — para rects absolutos usar `Insert` direto com `x/y/width/height`.
- **Traversals:** `Get` no documento inteiro com visitor pode ser interrompido (timeout) em ficheiros grandes. Trabalhar por ecrã/página (`Get(screenId, visitor)`), recolher primeiro e mutar depois, e manter cada chamada pequena (1–4 ecrãs). Se uma chamada falhar, é transacional: nada fica aplicado — corrigir com `edits` + `editId` quando houver, ou reenviar em lotes menores.
- **Frame de ícone:** `layout:"none"` com paths filhos (viewBox 0 0 24 24); em pais com layout, inserir primeiro e `Move` para o índice certo; cor em variável (`$token`) pode não ser aceita em todo o lado — resolver para hex via `GetVariables()` quando falhar.
- **Nomes sempre** em todos os nós criados; nunca definir `id` à mão.
- **Componentes/variantes:** quando houver matriz real (ex.: Button kind×size), usar nó `variants` com eixos e instanciar com `ref`+`variant` em vez de repetir frames — e demonstrar pelo menos uma instância.
- **Guardar no fim de cada lote** (`save`) e só declarar “feito” depois de screenshot.

## 10. Verificação obrigatória antes de dizer “feito”

1. **Screenshot por ecrã-chave** (`TakeScreenshot` com ids dos frames criados) e olhar de facto: hierarquia, alinhamentos, overflow, ícones presentes, textos cortados.
2. **Scan de clips** por página (`problems` no visitor) — com cautela: em layouts muito aninhados podem surgir falsos positivos de bounds; confirmar sempre visualmente antes de “corrigir”.
3. **Coerência:** mesma shell em todos os ecrãs, mesmos tokens, textos sem overflow, contagem de frames/páginas conferida com `Pages()`/`Get(depth:1)`.
4. **Grelha e ordem:** desktop em grelha de 2 colunas (passo 1360×880 para 1280×800), mobile em 3 colunas (470×924), DS em pilha única; camadas na ordem de leitura (mover frames para os índices certos dentro da página).
5. **Índice/capa atualizada** quando entram páginas novas (linhas do mapa + contagem), e nomes de página por área quando uma página antiga é substituída.

## 11. Organização e limpeza do ficheiro

- Ordem de páginas com sentido de leitura de produto: Capa → ecrãs do produto (principal → detalhe → definições/overlays/onboarding/mobile) → Motion/Splash → Styles → DS (fundação → componentes) → base/legado no fim.
- Ao converter tudo para uma direção: construir primeiro as versões novas em páginas separadas; **só no fim** apagar propostas e originais substituídos, e só apagando páginas inteiras já confirmadas por inventário (nunca frames soltas sem querer).
- Ao apagar: confirmar por nome em `Pages()`, apagar, reordenar as que ficam, atualizar capa/contagens e registar o total final de frames/páginas na resposta ao utilizador.

## 12. Resposta ao utilizador

- Dizer o que foi criado/alterado com nomes de frames/páginas entre crases (o chat liga-os aos nós), onde estão no ficheiro (página e posição na grelha — o canvas é grande e “não vejo” quase sempre é “está noutra página/posição”), e o que foi verificado (screenshots, contagens).
- Ser honesto sobre limites: o que é redesenho simplificado vs. paths oficiais, o que ficou por converter, gerações pendentes.
- Se o utilizador não gostar, não defender cegamente: diagnosticar o porquê (hierarquia? ícones? cor?) e redesenhar **uma** direção bem, em vez de multiplicar variantes.
