# Ícones — dicionário de paths, builder e retrofit

 paths SVG em viewBox `0 0 24 24`, desenhados à maneira Lucide (a biblioteca que a app usa): traço arredondado, sem fill. Usar com a regra do SKILL.md §4 (traço = tamanho/12; Proposta A chunky = tamanho/8.5).

## Dicionário (24 grid)

```js
ICONS = {
  home: ["M3 10.5L12 3l9 7.5M5 9.8V21h14V9.8M9.5 21v-6.5h5V21"],
  calendar: ["M5.5 5h13a1.5 1.5 0 0 1 1.5 1.5V19a1.5 1.5 0 0 1-1.5 1.5h-13A1.5 1.5 0 0 1 4 19V6.5A1.5 1.5 0 0 1 5.5 5zM4 10h16M8 3v4M16 3v4"],
  "check-square": ["M5.5 4h13A1.5 1.5 0 0 1 20 5.5v13a1.5 1.5 0 0 1-1.5 1.5h-13A1.5 1.5 0 0 1 4 18.5v-13A1.5 1.5 0 0 1 5.5 4zM8.5 12.5l2.5 2.5 4.7-5.2"],
  presentation: ["M3.5 4h17a1 1 0 0 1 1 1v10a1 1 0 0 1-1 1h-17a1 1 0 0 1-1-1V5a1 1 0 0 1 1-1zM12 16v3M8.5 21h7"],
  "file-audio": ["M6.5 2.5h7L18 7v13.5a1 1 0 0 1-1 1H6.5a1 1 0 0 1-1-1v-17a1 1 0 0 1 1-1zM13.5 2.5V7H18M9.5 17.5v-5M12.5 17.5v-8M15.5 17.5v-3"],
  image: ["M4.5 4h15a1 1 0 0 1 1 1v14a1 1 0 0 1-1 1h-15a1 1 0 0 1-1-1V5a1 1 0 0 1 1-1zM4 17l4.5-4.5 3.5 3.5 3-3 5 5"],
  users: ["M12 3a4 4 0 1 0 0 8 4 4 0 0 0 0-8z", "M4.5 21c.8-3.8 3.9-5.8 7.5-5.8s6.7 2 7.5 5.8"],
  sparkles: ["M11 3.5l1.7 5.8 5.8 1.7-5.8 1.7L11 18.5l-1.7-5.8L3.5 11l5.8-1.7z", "M19 15l.9 2.1L22 18l-2.1.9L19 21l-.9-2.1L16 18l2.1-.9z"],
  mic: ["M12 3a3 3 0 0 1 3 3v5a3 3 0 0 1-6 0V6a3 3 0 0 1 3-3z", "M5.5 11a6.5 6.5 0 0 0 13 0M12 17.5V21"],
  search: ["M11 4a7 7 0 1 0 0 14 7 7 0 0 0 0-14z", "M16.2 16.2L21 21"],
  settings: ["M3.5 6h10M18.5 6h2M3.5 12h4M12.5 12h8M3.5 18h12",
    "M13.5 6a2.5 2.5 0 1 0 0 5 2.5 2.5 0 0 0 0-5z",
    "M7.5 12a2.5 2.5 0 1 0 0 5 2.5 2.5 0 0 0 0-5z",
    "M15.5 18a2.5 2.5 0 1 0 0 5 2.5 2.5 0 0 0 0-5z"],
  folder: ["M3.5 6.5A1.5 1.5 0 0 1 5 5h4l2 2.5h8A1.5 1.5 0 0 1 20.5 9v9A1.5 1.5 0 0 1 19 19.5H5A1.5 1.5 0 0 1 3.5 18z"],
  shield: ["M12 3l7 2.8v5.4c0 4.6-3 7.9-7 9.8-4-1.9-7-5.2-7-9.8V5.8zM9 11.8l2.2 2.2L15.5 9.7"],
  flame: ["M12 2.8c.6 3.2-2.2 4.7-2.2 7.2a4.4 4.4 0 0 0 8.8 0c0-1.2-.5-2.3-1.1-3.3 2 1.6 3.3 4.1 3.3 6.8a7.3 7.3 0 0 1-14.6 0C6.2 9.7 10.4 7.4 12 2.8z"],
  download: ["M12 4v11M7 11l5 5 5-5M4.5 20h15"],
  trash: ["M4 6.5h16M9.5 6V4.2A1.2 1.2 0 0 1 10.7 3h2.6a1.2 1.2 0 0 1 1.2 1.2V6M6.5 6.5l1 13a1.5 1.5 0 0 0 1.5 1.4h6a1.5 1.5 0 0 1 1.5-1.4l1-13M10 10v6M14 10v6"],
  "arrow-left": ["M20 12H4.5M10 6l-6 6 6 6"],
  play: ["M7.5 4.8v14.4c0 .9 1 1.5 1.8 1L20 13a1.2 1.2 0 0 0 0-2L9.3 3.8c-.8-.5-1.8.1-1.8 1z"],
  pause: ["M8 5v14M16 5v14"],
  check: ["M4.5 12.5l5 5L19.5 7"],
  x: ["M5.5 5.5l13 13M18.5 5.5l-13 13"],
  plus: ["M12 5v14M5 12h14"],
  edit: ["M4 20l4.5-1L20 7.5a2.1 2.1 0 0 0-3-3L5.5 16zM14.5 6l3 3"],
  "file-text": ["M6.5 2.5h7L18 7v13.5a1 1 0 0 1-1 1H6.5a1 1 0 0 1-1-1v-17a1 1 0 0 1 1-1zM13.5 2.5V7H18M9 12h6M9 15.5h6"],
  bookmark: ["M7 3.5h10A1.5 1.5 0 0 1 18.5 5v15.5L12 16.5 5.5 20.5V5A1.5 1.5 0 0 1 7 3.5z"],
  clock: ["M12 4a8 8 0 1 0 0 16 8 8 0 0 0 0-16z", "M12 8v4.5l3 2"],
  gauge: ["M4 20.5h16.5M7 20v-5M12 20V6M17 20v-8"],
  "chevron-right": ["M9 5.5l6.5 6.5L9 18.5"],
  external: ["M7 17L17 7M8.5 7H17v8.5"],
  "record-dot": ["M12 4.5a7.5 7.5 0 1 0 0 15 7.5 7.5 0 0 0 0-15z", "M12 10a2 2 0 1 0 0 4 2 2 0 0 0 0-4z"],
  copy: ["M9 9h10a1.5 1.5 0 0 1 1.5 1.5V19a1.5 1.5 0 0 1-1.5 1.5H9A1.5 1.5 0 0 1 7.5 19v-8.5A1.5 1.5 0 0 1 9 9z",
    "M5 15h-.5A1.5 1.5 0 0 1 3 13.5v-9A1.5 1.5 0 0 1 4.5 3h9A1.5 1.5 0 0 1 15 4.5V5"],
  alert: ["M12 4a8 8 0 1 0 0 16 8 8 0 0 0 0-16z", "M12 8v4.5M12 15.8v.2"],
  sync: ["M7.5 4v13M4.5 14l3 3 3-3M16.5 20V7M13.5 10l3-3 3 3"]
};
```

## Builder (redefinir em cada chamada `execute` — funções não persistem)

```js
function icon(parent, subject, size, color, swd) {
  const g = Insert(parent, {type:"frame", name:"Ícone " + subject, layout:"none", width:size, height:size});
  for (const d of (ICONS[subject] || []))
    Insert(g, {type:"path", name:"Traço " + subject, width:size, height:size,
      viewBox:[0,0,24,24], geometry:d, fill:"#00000000", stroke:color,
      strokeWidth: swd || size/12, strokeLinecap:"round", strokeLinejoin:"round"});
  return g;
}
```

Tamanhos: 14 (denso) · 16 (padrão) · 20 (nav/tab bar) · 24 (destaque) · 32 (hero). Traço = `size/12` (chunky Duolingo: `size/8.5`).

## Retrofit: glifo → ícone de traço (padrão que funcionou)

1. Recolher numa só passagem por ecrã/página: nós de texto cujo `content` está em `GLYPH` e cujo nome contém “con” (`Ícone…`), guardando pai, índice, `fill` e `fontSize`.
2. Resolver cores-variável para hex via `GetVariables()` (stroke com `$token` falhou nalguns contextos).
3. Para cada um: `iconFrame` no pai → `Move` para o índice original → `Delete` do glifo. Tamanho = `max(14, round(fontSize*1.35))`.
4. Confirmar no fim: contagem de restantes = 0 e contagem de frames `Ícone …` coerente. Fazer por lotes de páginas (1–3 de cada vez) para não ser interrompido; cada chamada redefine `iconFrame`.

Mapa glifo → sujeito:

```js
GLYPH = {"⌂":"home","▦":"calendar","☑":"check-square","▷":"presentation","♪":"file-audio",
"▣":"image","●":"users","✦":"sparkles","⚙":"settings","⌕":"search","⛉":"shield","◆":"flame",
"✎":"edit","▤":"file-text","▸":"folder","✓":"check","✕":"x","▶":"play","⏸":"pause",
"◷":"clock","▥":"gauge","›":"chevron-right","🔖":"bookmark","↗":"external","◉":"record-dot",
"⧉":"copy","⚠":"alert","⇅":"sync","＋":"plus","!":"alert"};
```

## Mascote/ilustração (lições Duolingo)

- Formas base: retângulo arredondado, círculo e triângulo arredondado; cantos sempre arredondados.
- Olhos: forma **pill** (rect com `cornerRadius = height/2`), nunca ovais; pupilas não centradas verticalmente (subir ~3px).
- Sombra no chão: **pill** larga e baixa, nunca oval com perspetiva.
- Poucas formas (~15 no total), silhueta legível a pequeno tamanho, poses expressivas em vez de estático.
