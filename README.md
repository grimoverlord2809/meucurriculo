# Currículo Profissional — Valdeney Sousa Amaral — Documentação Técnica

Este projeto é a **Atividade Prática 01** da disciplina **Introdução à Programação Web** — Professor: Duany Dreyton.
Contém duas versões do mesmo currículo: uma em HTML puro e outra com CSS3 e JavaScript.

---

## Sobre o autor

**Valdeney Sousa Amaral** — Desenvolvedor Web em Formação | Análise e Desenvolvimento de Sistemas

- E-mail: [waldiney99@gmail.com](mailto:waldiney99@gmail.com)
- WhatsApp: (86) 99950-4284
- GitHub: [github.com/grimoverlord2809](https://github.com/grimoverlord2809)
- LinkedIn: [linkedin.com/in/valdiney-sousa-63757767](https://www.linkedin.com/in/valdiney-sousa-63757767/)
- YouTube: [youtube.com/@PoderDigital](https://www.youtube.com/@PoderDigital)
- Facebook: [facebook.com/neysousabr1702](https://www.facebook.com/neysousabr1702)
- Endereço: Rua Edécio Bona Filho, 7991 — Teresina, PI

---

## Arquivos do projeto

| Arquivo | Descrição |
| :--- | :--- |
| `index.html` | Currículo somente em HTML5 semântico, sem CSS ou JS |
| `index-css-js.html` | Currículo completo com tema dark, animações e ícones SVG |
| `README.md` | Esta documentação técnica |

---

## Comparação rápida

| Característica | `index.html` | `index-css-js.html` |
| :--- | :---: | :---: |
| Estrutura semântica HTML5 | ✅ | ✅ |
| Conteúdo sincronizado | ✅ | ✅ |
| Links clicáveis | ✅ | ✅ |
| Estilização visual (CSS3) | ❌ | ✅ |
| Animações e interatividade (JS) | ❌ | ✅ |
| Ícones SVG de marcas | ❌ | ✅ |
| Cards de habilidades (glassmorphism) | ❌ | ✅ |
| Botões de redes sociais | ❌ | ✅ |
| Botão imprimir / salvar PDF | ❌ | ✅ |

---

## Como visualizar

Não é necessário servidor local — basta dar dois cliques no arquivo `.html`.

```text
curriculo/
├── index.html           ← versão HTML puro
├── index-css-js.html    ← versão com CSS e JS
└── README.md            ← este arquivo
```

---

---

## Documentação técnica — `index-css-js.html`

Esta seção explica **em detalhes** cada recurso de CSS, JavaScript e ícone utilizado no arquivo estilizado, organizado pelas seções do currículo.

---

## Base global — Reset, variáveis e fontes

### Reset universal

```css
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}
```

**O que faz:** Remove toda margem e espaçamento padrão que os navegadores aplicam automaticamente nos elementos. O seletor `*` cobre todos os elementos; `::before` e `::after` cobrem os pseudo-elementos criados via CSS. `box-sizing: border-box` faz com que `padding` e `border` sejam incluídos dentro da largura total do elemento, evitando transbordamentos inesperados de layout.

---

### Variáveis CSS (Custom Properties)

```css
:root {
  --accent:   #6c63ff;
  --accent2:  #48cfad;
  --dark:     #0d0d1a;
  --dark2:    #151528;
  --card-bg:  #1a1a35;
  --text:     #e2e8f0;
  --muted:    #8892a4;
  --border:   rgba(108,99,255,0.18);
  --radius:   14px;
  --shadow:   0 8px 32px rgba(0,0,0,0.45);
}
```

**O que faz:** O seletor `:root` representa o elemento raiz do documento (`<html>`). As propriedades declaradas com `--nome` são **variáveis CSS** — valores reutilizáveis em qualquer parte da folha de estilo usando `var(--nome)`. Isso garante consistência visual e facilita alterações: mudando uma variável, toda a paleta do site é atualizada automaticamente.

| Variável | Cor / Valor | Uso |
| :--- | :--- | :--- |
| `--accent` | roxo `#6c63ff` | Títulos `h2`, bordas ativas, botão imprimir |
| `--accent2` | verde-água `#48cfad` | Subtítulo, títulos `h3`, links hover |
| `--dark` | azul-escuro `#0d0d1a` | Fundo do `body` |
| `--dark2` | azul-noturno `#151528` | Fundo do cartão `.container` |
| `--card-bg` | `#1a1a35` | Cor de fundo dos cards de habilidade |
| `--text` | cinza-claro `#e2e8f0` | Texto principal |
| `--muted` | cinza-médio `#8892a4` | Textos secundários e legendas |
| `--border` | roxo semitransparente | Bordas dos cards e do container |
| `--radius` | `14px` | Arredondamento padrão dos cards |
| `--shadow` | sombra escura | Sombra do `.container` |

---

### Fontes — Google Fonts

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700
            &family=Space+Grotesk:wght@500;700&display=swap" rel="stylesheet" />
```

**O que faz:**

- `rel="preconnect"` — instrui o navegador a abrir a conexão com os servidores do Google Fonts **antes** de precisar dos arquivos, reduzindo o tempo de carregamento das fontes.
- `crossorigin` — necessário porque `fonts.gstatic.com` é um domínio diferente (CORS).
- **Inter** — fonte sem serifa moderna com variações de peso 300 a 700, usada em todo o texto do currículo.
- **Space Grotesk** — fonte geométrica com personalidade, usada nos títulos `h1` e `h2` para diferenciação visual.
- `display=swap` — o navegador exibe o texto imediatamente com uma fonte do sistema e troca para Inter/Space Grotesk assim que carregar, evitando texto invisível.

```css
body {
  font-family: 'Inter', 'Segoe UI', sans-serif;
  background: var(--dark);
  color: var(--text);
  line-height: 1.75;
  min-height: 100vh;
}
```

**O que faz:** Define Inter como fonte principal com fallback para Segoe UI (Windows) e qualquer `sans-serif` disponível. `line-height: 1.75` aumenta o espaço entre linhas para melhor legibilidade. `min-height: 100vh` garante que o fundo escuro cubra toda a tela mesmo em conteúdo curto.

---

### Ícones de tecnologia — Devicons CDN

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/devicon.min.css" />
```

**O que faz:** Carrega a biblioteca [Devicons](https://devicon.dev/) — uma coleção de ícones oficiais de tecnologias (linguagens, frameworks, ferramentas) em formato de **fonte de ícones** (icon font). Cada ícone é inserido com uma tag `<i>` e classes CSS específicas:

```html
<i class="devicon-html5-plain colored"></i>
```

- `devicon-html5-plain` — seleciona o ícone do HTML5 em estilo simples/sólido.
- `colored` — aplica as cores oficiais da tecnologia (laranja do HTML5, azul do CSS3, etc.).
- O tamanho é controlado por `font-size: 2.4rem` no CSS dos `.skill-card`.

---

## Container central

```css
.container {
  max-width: 900px;
  margin: 48px auto;
  background: var(--dark2);
  border-radius: 20px;
  box-shadow: var(--shadow);
  overflow: hidden;
  border: 1px solid var(--border);
}
```

**O que faz:** Cria o cartão central da página. `max-width: 900px` limita a largura para não esticar demais em monitores grandes. `margin: 48px auto` centraliza horizontalmente com espaço acima e abaixo. `border-radius: 20px` arredonda os cantos. `overflow: hidden` garante que o cabeçalho (com seu fundo degradê) não ultrapasse os cantos arredondados. `box-shadow` adiciona a sombra profunda que dá sensação de profundidade.

---

## Cabeçalho (`<header>`)

### Fundo com gradiente linear

```css
header {
  background: linear-gradient(135deg, #0d0d1a 0%, #1a0533 60%, #0d1a33 100%);
}
```

**O que faz:** `linear-gradient` cria uma transição de cores em linha reta. O ângulo `135deg` direciona o gradiente da parte superior-esquerda para inferior-direita. As três cores criam uma progressão do azul-escuro → roxo-profundo → azul-noturno, dando um visual premium ao cabeçalho.

---

### Efeito de brilho radial — pseudo-elemento `::before`

```css
header::before {
  content: '';
  position: absolute;
  inset: 0;
  background:
    radial-gradient(ellipse 60% 50% at 20% 30%, rgba(108,99,255,0.18) 0%, transparent 70%),
    radial-gradient(ellipse 40% 40% at 80% 70%, rgba(72,207,173,0.12) 0%, transparent 70%);
  pointer-events: none;
}
```

**O que faz:** `::before` cria um elemento visual invisível **antes** do conteúdo do `<header>`, sem adicionar HTML. `content: ''` é obrigatório para o pseudo-elemento aparecer. `position: absolute; inset: 0` faz ele cobrir 100% do cabeçalho. São dois `radial-gradient` sobrepostos — o primeiro cria um brilho roxo suave no canto superior-esquerdo; o segundo cria um brilho verde-água no canto inferior-direito, simulando luz ambiente. `pointer-events: none` garante que o pseudo-elemento não bloqueie cliques nos botões abaixo.

```css
header > * { position: relative; }
```

**O que faz:** Coloca todos os filhos diretos do `<header>` acima do pseudo-elemento `::before` (que está em `position: absolute`). Sem isso, o brilho radial ficaria em cima do texto.

---

### Nome com texto gradiente (clip de texto)

```css
header h1 {
  font-family: 'Space Grotesk', sans-serif;
  font-size: 2.6rem;
  background: linear-gradient(90deg, #fff 0%, #c4b5fd 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}
```

**O que faz:** Uma técnica CSS avançada que aplica um **gradiente visível só dentro das letras**. `background: linear-gradient(90deg, ...)` cria a transição branco → lilás. `background-clip: text` recorta o fundo no formato exato do texto. `-webkit-text-fill-color: transparent` torna o preenchimento das letras transparente, deixando o gradiente aparecer "por dentro" delas. O prefixo `-webkit-` garante compatibilidade com Chrome e Safari.

---

### Subtítulo

```css
.subtitulo strong {
  color: var(--accent2);
  font-weight: 600;
}
```

**O que faz:** Destaca a palavra "Desenvolvedor Web em Formação" em verde-água (`--accent2`), criando contraste visual dentro do subtítulo cinza.

---

### Contatos no topo (`.contato-topo`)

```css
.contato-topo {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 8px 24px;
}
```

**O que faz:** `display: flex` organiza e-mail, telefone e endereço em linha horizontal. `flex-wrap: wrap` permite que os itens quebrem para a linha de baixo em telas menores. `justify-content: center` centraliza o grupo. `gap: 8px 24px` define espaçamento vertical de 8px e horizontal de 24px entre os itens.

```css
.contato-topo span {
  display: flex;
  align-items: center;
  gap: 5px;
}
```

**O que faz:** Cada `<span>` vira um mini-flex-container para alinhar verticalmente o emoji e o texto no centro.

---

## Botões de redes sociais (`.redes-sociais`)

### Estrutura dos botões

```css
.btn-rede {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  padding: 8px 18px;
  border-radius: 999px;
  font-weight: 600;
  text-decoration: none;
  transition: filter 0.2s, transform 0.2s, box-shadow 0.2s;
  backdrop-filter: blur(4px);
}
```

**O que faz:** `inline-flex` permite que o botão seja inline (ocupa só o espaço necessário) mas com poder de flex internamente para alinhar ícone e texto. `border-radius: 999px` cria o formato "pílula" arredondado. `transition` suaviza as mudanças de `filter`, `transform` e `box-shadow` em 0.2 segundos ao passar o mouse. `backdrop-filter: blur(4px)` cria um leve desfoque do fundo atrás do botão.

### Efeito hover dos botões

```css
.btn-rede:hover {
  filter: brightness(1.15);
  transform: translateY(-3px);
  box-shadow: 0 6px 20px rgba(0,0,0,0.4);
}
```

**O que faz:** Ao passar o mouse, `filter: brightness(1.15)` clareia o botão em 15%. `transform: translateY(-3px)` move o botão 3 pixels para cima, criando efeito de "levantar". `box-shadow` adiciona sombra profunda abaixo, reforçando a sensação de elevação.

### Cores individuais por rede

```css
.btn-rede.youtube  { background: linear-gradient(135deg, #ff0000, #cc0000); }
.btn-rede.facebook { background: linear-gradient(135deg, #1877f2, #0c5dc7); }
.btn-rede.github   { background: linear-gradient(135deg, #333, #111); border: 1px solid #444; }
.btn-rede.whatsapp { background: linear-gradient(135deg, #25d366, #128c3e); }
```

**O que faz:** Cada botão recebe as cores oficiais da respectiva rede social via `linear-gradient`. O GitHub usa borda cinza porque seu fundo escuro não cria contraste suficiente sozinho.

### Ícones SVG nos botões de redes sociais

Cada botão contém um `<svg>` embutido diretamente no HTML (SVG inline), representando o logotipo oficial da rede:

| Rede | Origem do SVG | Detalhe técnico |
| :--- | :--- | :--- |
| **WhatsApp** | SVG oficial do WhatsApp | Path com o símbolo do balão de chat |
| **YouTube** | SVG oficial do YouTube | Retângulo arredondado + triângulo de play |
| **Facebook** | SVG oficial do Facebook | Círculo + letra "f" estilizada |
| **GitHub** | SVG oficial do GitHub (Octicons) | Marca "octocat" simplificada |

Todos têm `fill="#fff"` (branco) para combinar com o fundo colorido dos botões. As dimensões são definidas diretamente nos atributos `width` e `height` do `<svg>`.

---

## Animação de entrada das seções (CSS + JavaScript)

### CSS — estado inicial e transição

```css
section {
  opacity: 0;
  transform: translateY(24px);
  transition: opacity 0.55s ease, transform 0.55s ease;
}

section.visivel {
  opacity: 1;
  transform: translateY(0);
}
```

**O que faz:** Cada `<section>` começa invisível (`opacity: 0`) e deslocada 24px para baixo (`translateY(24px)`). Quando a classe `.visivel` é adicionada pelo JavaScript, a seção vai suavemente para `opacity: 1` e `translateY(0)` — o elemento aparece "subindo" e aparecendo ao mesmo tempo. `transition: 0.55s ease` define que essa mudança leva 0.55 segundos com aceleração natural (`ease`).

### JavaScript — Intersection Observer API

```javascript
const secoes = document.querySelectorAll('section');

const observador = new IntersectionObserver((entradas) => {
  entradas.forEach((entrada) => {
    if (entrada.isIntersecting) {
      entrada.target.classList.add('visivel');
    }
  });
}, { threshold: 0.15 });

secoes.forEach((secao) => observador.observe(secao));
```

**O que faz, passo a passo:**

1. `document.querySelectorAll('section')` — seleciona todas as `<section>` do HTML e retorna uma NodeList.
2. `new IntersectionObserver(callback, options)` — cria um observador que "vigia" elementos e detecta quando eles entram ou saem da área visível da tela (viewport).
3. **`callback`** — função executada toda vez que a visibilidade de um elemento muda. Recebe um array `entradas`, onde cada `entrada` representa um elemento observado.
4. `entrada.isIntersecting` — retorna `true` quando o elemento está visível na tela.
5. `entrada.target.classList.add('visivel')` — adiciona a classe CSS `.visivel` ao elemento, disparando a animação de fade-in e slide-up definida no CSS.
6. `{ threshold: 0.15 }` — o callback só é disparado quando pelo menos **15%** do elemento está visível, evitando que a animação comece antes do usuário realmente ver a seção.
7. `secoes.forEach((secao) => observador.observe(secao))` — registra cada seção para ser monitorada pelo observador.

**Por que usar isso em vez de `scroll` event?** O `IntersectionObserver` é executado de forma assíncrona e nativa pelo navegador, sem travar o fio principal de execução — muito mais eficiente que ouvir o evento `scroll` a cada pixel rolado.

---

## Títulos e separadores

### `h2` com linha decorativa (`::after`)

```css
h2 {
  font-family: 'Space Grotesk', sans-serif;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 2.5px;
  font-weight: 700;
  color: var(--accent);
  display: flex;
  align-items: center;
  gap: 10px;
}

h2::after {
  content: '';
  flex: 1;
  height: 1px;
  background: linear-gradient(90deg, var(--border), transparent);
}
```

**O que faz:** Os títulos de seção (`h2`) são exibidos em caixa alta (`text-transform: uppercase`) com espaçamento entre letras (`letter-spacing: 2.5px`), tamanho reduzido e cor roxa, criando um visual de "rótulo de categoria". `display: flex` com `align-items: center` permite que o pseudo-elemento `::after` fique alinhado ao lado do texto. `h2::after` usa `flex: 1` para crescer e preencher todo o espaço restante à direita com uma linha fina que vai de roxo semitransparente a completamente transparente — efeito de linha que "desaparece" no horizonte.

### `h3` — Subseções

```css
h3 {
  font-size: 0.97rem;
  font-weight: 600;
  color: var(--accent2);
  margin: 18px 0 5px;
}
```

**O que faz:** Títulos de subseção em verde-água (`--accent2`), diferenciando visualmente da cor roxa dos `h2`. A margem assimétrica (`18px` acima, `5px` abaixo) cria proximidade maior com o parágrafo que vem logo abaixo (princípio de proximidade do design).

### Separadores `<hr>`

```css
hr {
  border: none;
  border-top: 1px solid rgba(255,255,255,0.07);
  margin: 0 0 32px;
}
```

**O que faz:** Remove o estilo padrão do `<hr>` (que exibe uma linha cinza grossa) e substitui por uma linha fina e quase invisível — branca com apenas 7% de opacidade — que separa as seções de forma discreta sem poluir o layout.

---

## Seção — Resumo Profissional

Não possui CSS exclusivo. Utiliza os estilos globais de `section`, `h2` e `p`.

```css
p {
  margin-bottom: 10px;
  font-size: 0.93rem;
  color: #cbd5e1;
}
```

**O que faz:** Parágrafos levemente menores que o corpo do texto, em cinza-claro suave para não competir com títulos. `margin-bottom: 10px` cria respiro entre parágrafos consecutivos.

---

## Seção — Formação Acadêmica

Utiliza `h2`, `h3`, `p`, `ol` e `h4` com estilo inline.

```css
ul, ol {
  padding-left: 20px;
  font-size: 0.93rem;
  color: #cbd5e1;
}

ul li, ol li {
  margin-bottom: 6px;
}
```

**O que faz:** Recua listas 20px para mostrar os marcadores/numeradores. `margin-bottom: 6px` nos itens cria espaçamento confortável entre cada linha da lista.

Os subtítulos dos grupos de cursos usam estilo **inline** diretamente no HTML:

```html
<h4 style="font-size:0.85rem; color:var(--muted); margin:12px 0 8px; font-weight:500;">
  Instituto Federal do Rio Grande do Sul (IFRS)
</h4>
```

**O que faz:** Rótulos menores e na cor `--muted` (cinza suave), sinalizando que são cabeçalhos de grupo dentro da seção, sem a proeminência de um `h3`.

---

## Seção — Cursos Complementares

Faz parte da mesma `<section>` de Formação Acadêmica no HTML. Utiliza `<ol>` numerado com 24 itens do IFRS e 1 item adicional, todos estilizados pelos mesmos seletores `ol li`.

---

## Seção — Habilidades Técnicas

### Grade de cards (`.skills-grid`)

```css
.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(108px, 1fr));
  gap: 14px;
}
```

**O que faz:** `display: grid` cria uma grade bidimensional. `repeat(auto-fill, minmax(108px, 1fr))` é a instrução central: o navegador cria automaticamente quantas colunas couberem na tela, desde que cada coluna tenha no mínimo 108px e no máximo todo o espaço disponível (`1fr`). Isso torna o grid **totalmente responsivo** sem media queries — em telas largas aparecem mais cards por linha, em telas estreitas menos. `gap: 14px` define o espaçamento entre todos os cards.

### Cards individuais (`.skill-card`)

```css
.skill-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 9px;
  background: rgba(255,255,255,0.04);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 18px 10px 14px;
  backdrop-filter: blur(8px);
  transition: transform 0.25s, box-shadow 0.25s, border-color 0.25s, background 0.25s;
  cursor: default;
}
```

**O que faz:** Cada card é uma coluna flex (`flex-direction: column`) para empilhar ícone, nome e descrição verticalmente. `background: rgba(255,255,255,0.04)` — fundo branco com apenas 4% de opacidade cria o efeito **glassmorphism** (vidro fosco), deixando o fundo escuro "vazar" levemente. `backdrop-filter: blur(8px)` — desfoca o que está atrás do card, intensificando o efeito de vidro. `transition` suaviza todas as mudanças visuais do hover.

### Efeito hover dos cards

```css
.skill-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 12px 28px rgba(108,99,255,0.2);
  border-color: rgba(108,99,255,0.5);
  background: rgba(108,99,255,0.08);
}
```

**O que faz:** Ao passar o mouse, o card sobe 5px (`translateY(-5px)`), ganha uma sombra roxa abaixo, sua borda fica mais visível em roxo e o fundo muda para um lilás sutil — efeito de "ativação" elegante.

### Ícone de Telegram Bots — SVG inline com gradiente

O card do Telegram não usa Devicons (não há ícone oficial lá). Em vez disso, usa um SVG inline personalizado:

```html
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 240 240" width="2.4rem" height="2.4rem">
  <defs>
    <linearGradient id="tg-grad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#2AABEE"/>
      <stop offset="100%" stop-color="#229ED9"/>
    </linearGradient>
  </defs>
  <circle cx="120" cy="120" r="120" fill="url(#tg-grad)"/>
  <path fill="#fff" d="M81.5 130.7l-5.8 32.4..."/>
</svg>
```

**O que faz:** O `<defs>` define um gradiente reutilizável chamado `tg-grad`, que vai do azul-claro ao azul-médio (cores oficiais do Telegram). O `<circle>` cria o fundo circular preenchido com esse gradiente (`fill="url(#tg-grad)"`). O `<path>` com `fill="#fff"` desenha o logotipo branco do Telegram (o avião de papel) dentro do círculo.

---

## Seção — Habilidades Interpessoais

Usa `<ul>` com os mesmos estilos globais de lista. Não possui CSS exclusivo.

---

## Seção — Metas Profissionais

Usa `<ol>` com os estilos globais. O texto usa `<strong>` para destacar o horizonte temporal (Curto / Médio / Longo prazo) e `<em>` para enfatizar tecnologias específicas dentro de cada meta.

---

## Seção — Informações de Contato

### Grade de dois em dois (`.contato-lista`)

```css
.contato-lista {
  list-style: none;
  padding: 0;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4px 24px;
}
```

**O que faz:** `list-style: none` remove os pontos padrão da lista. `display: grid` com `1fr 1fr` cria duas colunas de tamanho igual para exibir os contatos lado a lado. `gap: 4px 24px` — 4px verticalmente (itens quase sem espaço entre si) e 24px horizontalmente (separação clara entre as duas colunas).

### Itens da lista

```css
.contato-lista li {
  padding: 9px 0;
  border-bottom: 1px solid rgba(255,255,255,0.06);
  display: flex;
  align-items: center;
  gap: 8px;
}
```

**O que faz:** Cada item tem padding vertical e uma linha separadora finíssima (branca com 6% opacidade). `display: flex` com `align-items: center` alinha o ícone SVG e o texto no centro vertical. `gap: 8px` cria espaço entre o ícone e o texto.

### Links na lista de contato

```css
.contato-lista a {
  color: var(--accent);
  text-decoration: none;
  transition: color 0.2s;
}

.contato-lista a:hover {
  color: var(--accent2);
  text-decoration: underline;
}
```

**O que faz:** Links exibidos em roxo (`--accent`) sem sublinhado por padrão. No hover, mudam para verde-água (`--accent2`) e ganham sublinhado — feedback visual claro de que é clicável.

### Ícones SVG inline na lista de contato

Cada item de contato possui um `<svg>` embutido diretamente no HTML, sem dependência de biblioteca externa:

| Contato | Ícone | Cor |
| :--- | :--- | :--- |
| E-mail | Envelope retangular com "V" interno (stroke) | Roxo `#6c63ff` |
| WhatsApp | Logotipo oficial do WhatsApp | Verde `#25d366` |
| LinkedIn | Logotipo oficial do LinkedIn | Azul `#0077b5` |
| GitHub | Logotipo oficial do GitHub | Branco `#e2e8f0` |
| YouTube | Logotipo oficial do YouTube | Vermelho `#ff0000` |
| Facebook | Logotipo oficial do Facebook | Azul `#1877f2` |
| Endereço | Pin de mapa (stroke arredondado) | Verde-água `#48cfad` |

Os ícones de **e-mail** e **endereço** usam `fill="none"` com `stroke` (traço de contorno), enquanto os de redes sociais usam `fill` sólido (preenchimento) — técnica diferente dentro do mesmo padrão SVG.

---

## Botão imprimir

```html
<button class="btn-imprimir" onclick="window.print()">
  &#128438; Imprimir / Salvar como PDF
</button>
```

```css
.btn-imprimir {
  background: linear-gradient(135deg, var(--accent), #8b5cf6);
  border-radius: 999px;
  box-shadow: 0 4px 18px rgba(108,99,255,0.35);
  transition: filter 0.25s, transform 0.25s, box-shadow 0.25s;
}

.btn-imprimir:hover {
  filter: brightness(1.12);
  transform: translateY(-2px);
  box-shadow: 0 8px 24px rgba(108,99,255,0.5);
}
```

**O que faz:** `onclick="window.print()"` chama a função nativa do navegador que abre a caixa de diálogo de impressão — a mesma que permite salvar como PDF. `&#128438;` é o código HTML do emoji da impressora. O botão usa gradiente roxo, sombra colorida e os mesmos efeitos de hover dos botões de redes sociais (clarear + subir).

---

## Impressão — `@media print`

```css
@media print {
  body { background: #fff; color: #111; }
  .container { box-shadow: none; margin: 0; border-radius: 0; }
  .btn-imprimir { display: none; }
  section { opacity: 1 !important; transform: none !important; }
  .btn-rede { border: 1px solid #ccc; color: #111 !important; background: #eee !important; }
  header { background: #1a1a2e !important; -webkit-print-color-adjust: exact; print-color-adjust: exact; }
  .contato-lista { grid-template-columns: 1fr; }
}
```

**O que faz:** Regras aplicadas **somente ao imprimir** (ou ao salvar como PDF). Converte o fundo escuro para branco, o texto para preto, remove sombras e bordas arredondadas do container, oculta o botão de impressão (que não faz sentido no PDF), força todas as seções a ficarem visíveis (`opacity: 1 !important` sobrescreve o estado inicial da animação) e simplifica a lista de contato para uma coluna só. `print-color-adjust: exact` instrui o navegador a manter as cores do cabeçalho mesmo na impressão.

---

## Responsividade — `@media (max-width: 700px)`

```css
@media (max-width: 700px) {
  header { padding: 36px 24px 28px; }
  main { padding: 28px 20px; }
  header h1 { font-size: 1.9rem; }
  .contato-lista { grid-template-columns: 1fr; }
}
```

**O que faz:** Em telas com menos de 700px de largura (celulares e tablets pequenos), o padding do cabeçalho e do conteúdo principal é reduzido para aproveitar melhor o espaço. O título `h1` encolhe de `2.6rem` para `1.9rem` para caber sem quebrar. A lista de contato passa de duas colunas para uma coluna só.

---

## Rodapé

```css
footer {
  background: #0a0a16;
  color: #4a5568;
  text-align: center;
  padding: 18px;
  font-size: 0.8rem;
  border-top: 1px solid var(--border);
}
```

**O que faz:** Fundo levemente mais escuro que o container para criar profundidade. Texto em cinza muito escuro (`#4a5568`) para ser discreto. `border-top` com a cor `--border` (roxo semitransparente) cria separação visual sutil entre o conteúdo e o rodapé.

---

Disciplina: Introdução à Programação Web — Professor: Duany Dreyton
Última atualização: 23/04/2026
