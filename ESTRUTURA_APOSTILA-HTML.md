# Estrutura da Apostila — Apostila de Introdução à Linguagem HTML (FACCAT)

> Fonte: `livreto.pdf` (20 folhas impressas, 37 páginas numeradas + capa). Profa. Flávia Pereira de Carvalho.
> Este arquivo mapeia PÁGINA A PÁGINA o conteúdo do livreto. Cada bloco = 1 página real da apostila.
> Uso futuro: cada bloco vira 1 arquivo HTML (ex: `pagina-08.html`) + trecho de CSS correspondente em `style.css`.
> Ordem aqui é ORDEM LÓGICA de leitura (não ordem de impressão física, que é intercalada frente/verso).

---

## Capa (sem numeração)

**Conteúdo:** Título "Apostila de Introdução à Linguagem HTML - Disponibilização de Conteúdos na WEB". Autora: Profa. Flávia Pereira de Carvalho. Local: Taquara - RS. Logo FACCAT.

**Para o projeto:** vira a página inicial (`index.html` ou `capa.html`). Bloco simples: logo + título + subtítulo centralizados. Sem conteúdo técnico ainda — é só apresentação.

---

## Página 2 — Sumário

**Conteúdo:** Lista de todos 19 capítulos e subcapítulos com número de página.

**Para o projeto:** vira página de índice/menu de navegação (`sumario.html`). Cada linha do sumário = 1 link `<a href="pagina-XX.html">`. É o mapa de navegação do site inteiro.

---

## Página 3 — 1. Introdução à Linguagem HTML

**Conteúdo:**
- HTML = HyperText Markup Language, junção dos padrões HyTime + SGML.
- Definições: HyTime (estrutura hipermídia/tempo), SGML (ISO 8879, formatação de textos), DTD (regras de formatação).
- HTML é definido segundo um DTD de SGML.
- Elementos ficam entre `< >` (parênteses angulares), chamados etiquetas/tags.
- Tag de abertura + fechamento: `<etiqueta> texto </etiqueta>`.
- Elementos "vazios" não têm fechamento: `<etiqueta>`.
- Todo elemento pode ter atributos: `<etiqueta atributo1=valor1 atributo2=valor2>...</etiqueta>`.
- Dica: HTML não é linguagem de programação, é formatação/marcação — não existem "programadores" de HTML.

**Para o projeto (passo 1 do estudante leigo):** primeiro conceito a fixar — o que é uma tag, abertura/fechamento, atributo. Bloco teórico puro, sem código ainda além dos exemplos genéricos acima.

---

## Página 4 — 2. Edição de Documentos HTML

**Conteúdo:**
- Editores WYSIWYG (what you see is what you get): FrontPage, Dreamweaver.
- Editores de Texto comuns (Word etc.) permitem exportar/salvar como HTML.
- Extensão de arquivo: `.html` ou `.htm`.
- Editores HTML Online: Online HTML Editor, Mozilla Thimble.

**Para o projeto:** define QUAL FERRAMENTA o aluno vai usar para escrever os arquivos (editor de texto simples/VS Code, já que projeto real usa `.html`+`.css` separados).

---

## Página 5 — 3. Publicação de Documentos na Internet (Sites)

**Conteúdo:**
- Página só fica disponível permanentemente se hospedada em servidor com endereço fixo.
- Hosting gratuito/pago.
- Envio de arquivos: FTP (File Transfer Protocol), ex. WinSCP.
- Arquivo padrão de uma pasta: `index.html` — é o que o navegador busca automaticamente ao acessar um diretório sem especificar arquivo.

**Para o projeto:** justifica por que o arquivo principal do projeto se chama `index.html` (já existe no diretório atual). Introduz conceito de "arquivo default do servidor".

---

## Página 6 — 4. Documento HTML Básico e seus Componentes

**Conteúdo:** Estrutura mínima de um documento HTML:

```html
<html>
  <head>
    <meta charset="utf-8">
    <title> Título do Documento </title>
  </head>
  <body>
    textos,
    imagens,
    links, etc...
  </body>
</html>
```

- Tags HTML não são case-sensitive (`<HTML>`, `<Html>`, `<html>` tudo igual), mas boa prática usa minúsculas.
- Documento se divide em seções (`head`, `body`), tratadas nos capítulos seguintes.

**Para o projeto (passo 2 do estudante leigo):** ESTE é o esqueleto base que todo `.html` do projeto vai usar. Primeiro código real a copiar/entender.

---

## Página 7 — 5. Seção `<HEAD>`

**Conteúdo:**
- `<HEAD>` contém informações sobre o documento (metadados).
- `<meta charset="utf-8">`: define codificação de caracteres (acentuação correta).
- `<TITLE>`: define o título mostrado na aba/janela do browser.
- Título deve ser sugestivo (evitar genéricos como "Introdução") — importante para Favoritos/Bookmarks e buscadores.

```html
<head>
  <title> Página do Fulano de Tal </title>
</head>
```

**Para o projeto:** cada página HTML do site precisa de `<title>` próprio e descritivo — regra a aplicar em todas as páginas futuras do projeto.

---

## Página 8 — 6. Seção `<BODY>` + 6.1 Atributos de `<BODY>`

**Conteúdo:**
- `<BODY>` = tudo visível na janela principal: cabeçalhos, parágrafos, listas, tabelas, links, imagens, formulários, animações, sons, scripts.
- Atributos de `<BODY>`:

```html
<body bgcolor="#rrggbb" text="#rrggbb" link="#rrggbb"
      alink="#rrggbb" vlink="#rrggbb" background="url">
```

- `BGCOLOR`: cor de fundo (default cinza/branco).
- `TEXT`: cor do texto (default preto).
- `LINK`: cor dos links (default azul).
- `ALINK`: cor do link enquanto clicado (default vermelho).
- `VLINK`: cor do link já visitado (default azul escuro/roxo).
- `BACKGROUND`: URL de imagem de fundo (marca d'água), fixa (não padrão, só IE).
- Cores em hexadecimal RGB ou por nome (16 nomes desde HTML 3.2: aqua, black, blue, fuchsia, gray, green, lime, maroon, navy, olive, purple, red, silver, teal, white, yellow).

**Para o projeto:** aqui entra a PRIMEIRA sobreposição com CSS. Hoje esses atributos são obsoletos em HTML puro — no projeto devem ser convertidos para `style.css` (`background-color`, `color`, `a { color }`, `a:visited`, `a:active`). Anotar isso como nota de modernização.

---

## Página 9 — 7. Fontes (Cores)

**Conteúdo:**
- Elemento `<FONT>`, atributo `color`, sistema RGB.

```html
<font color="red"> Texto </font>
```

- Atributo `size` (tamanho, padrão 3), aceita valores relativos:

```html
<font size=+2> Letra maior </font>
<font size=-2> Letra menor </font>
```

**Para o projeto:** `<font>` é tag obsoleta em HTML5 — mapear para CSS `color` e `font-size` no `style.css`. Ótimo ponto para introduzir "por que separamos HTML de CSS": aqui a apostila ainda mistura estilo dentro do HTML, e no projeto vamos migrar isso pro `.css`.

---

## Página 10 — 7. Fontes (Tipos de Letra) + Mais exemplos

**Conteúdo:**
- Atributo `face` escolhe fonte/tipografia:

```html
<font face="arial"> Texto </font>
```

- Exemplos combinando `face` + `color`: Verdana Azul, Arial Verde, Courier New Vermelha.

**Para o projeto:** mapear `face` → propriedade CSS `font-family`. Reforça o mesmo padrão da página 9.

---

## Página 11 — 8. Cabeçalhos + 8.1 Aninhamento de cabeçalhos

**Conteúdo:**
- 6 níveis de cabeçalho: `<H1>` a `<H6>`.

```html
<H1>Este é um cabeçalho de nível 1</H1>
...
<H6>Este é um cabeçalho de nível 6</H6>
```

- Cabeçalhos NÃO podem ser aninhados. Escrever `<H2>Este é <H1>...</H1> dentro...</H2>` produz fechamento/abertura implícitos e resultado inesperado.

**Para o projeto:** regra estrutural importante — cada página HTML do projeto deve usar hierarquia H1→H6 sem aninhar, para SEO e acessibilidade.

---

## Página 12 — 8.2 Alinhamento de cabeçalhos

**Conteúdo:**
- Atributo `align`: `center`, `right`, `left` (default).

```html
<h2 align=center> Cabeçalho Centralizado </h2>
<h3 align=right> Cabeçalho alinhado à direita </h3>
<h4 align=left> Cabeçalho alinhado à esquerda </h4>
```

**Para o projeto:** `align` é atributo obsoleto → migrar para CSS `text-align`. Mesmo padrão de modernização das págs. 9-10.

---

## Página 13 — 9. Separadores (9.1 Quebra de linha, 9.2 Parágrafos)

**Conteúdo:**
- Enter no código-fonte NÃO gera quebra de linha visual — precisa de separadores explícitos.
- `<BR>` (break): quebra de linha pontual.
- `<P>...</P>`: separa blocos de texto (parágrafo).

```html
<p>Parágrafo 1;</p> <p>Parágrafo 2.</p>
```

- Combinação de `<P>` + `<BR>` permite estruturar parágrafos com quebras internas.

**Para o projeto:** primeiro contato do aluno com estruturação de texto real dentro do `<body>`.

---

## Página 14 — 9.2 Parágrafos (continuação): atributo `align`

**Conteúdo:**
- `<P>` também tem atributo `align`: `center`, `right`, `left` (default).

```html
<p align=center> ... </p>
<p align=right> ... </p>
<p align=left> ... </p>
```

**Para o projeto:** mesma observação das págs. 9/10/12 — `align` vira `text-align` no CSS.

---

## Página 15 — 10. Linha Horizontal + 11. Comentários

**Conteúdo:**
- `<HR>`: insere linha horizontal. Atributos: `size` (espessura em pixels), `width` (largura, absoluta ou %), `align`, `noshade` (remove efeito 3D).

```html
<hr size=10>
<hr width=50%>
<hr width=30% align=right noshade>
```

- Dica: `<DIV>` marca divisão lógica de documento (uso atual comum); `<CENTER>` centraliza conteúdo (obsoleto).
- Comentários no código-fonte:

```html
<!-- blá blá blá -->
```

**Para o projeto:** `<hr>` estilizável via CSS (`border`, `width`); `<div>` é a base de toda estruturação de layout moderna — ponto de partida para pensar em blocos/seções no projeto.

---

## Página 16 — 12. Listas em HTML + 12.1 Listas com Marcadores

**Conteúdo:**
- Dois tipos de lista em HTML.
- Lista com marcadores (não numerada):

```html
<UL>
  <LI> item de uma lista
  <LI> item
</UL>
```

- Listas podem ser aninhadas (listas compostas), gerando sub-níveis de marcadores automaticamente.

**Para o projeto:** `<ul>/<li>` é base de menus de navegação — muito usado depois em CSS para criar menus horizontais/verticais.

---

## Página 17 — 12.2 Listas Numeradas

**Conteúdo:**
- Lista numerada:

```html
<OL>
  <LI> item de uma lista numerada
</OL>
```

- Numeração aninhada por padrão vira 1, 2, 3 repetido em cada nível (não 1.1, 1.2).
- Atributo `TYPE` (HTML 3.2) controla formato de numeração: `I` (romano maiúsculo), `a` (letra minúscula), `i` (romano minúsculo), etc. Pode-se combinar níveis diferentes de `TYPE`.

**Para o projeto:** `type` de lista também migrável para CSS `list-style-type`.

---

## Página 18 — Atributo START + 12.3 Listas e sub-listas

**Conteúdo:**
- Atributo `START` indica número inicial da lista:

```html
<OL START=4 TYPE=A>
  <LI> um item
</OL>
```

- `<DL>` (definition list): listas de termo+definição, combináveis com `<OL>`/`<UL>` aninhadas.

```html
<DL>
  <DT> termo a ser definido
  <DD> definição
</DL>
```

- Dica: se atributos `TYPE` não aparecerem visualmente, é por causa de browser desatualizado — nem todo usuário verá o resultado das marcações novas.

**Para o projeto:** `<dl>/<dt>/<dd>` útil para glossários dentro do próprio site do projeto.

---

## Página 19 — 13. Formatação de Frases + 14. Marquee

**Conteúdo:**
- Tags de formatação inline:
  - `<b>` negrito
  - `<i>` itálico
  - `<u>` sublinhado (cuidado: confunde com link)
  - `<strike>` ou `<s>` texto riscado
  - `<big>` fonte maior
  - `<small>` fonte menor
  - `<sub>` subscrito (ex. H₂O)
  - `<sup>` sobrescrito (ex. Km²)
- `<marquee behavior=efeito>`: efeito de animação de texto (scroll, slide + direction).
- Atenção: Marquee só funciona no IE/Netscape antigos — tag obsoleta, fora de uso.

**Para o projeto:** `<b>/<i>/<u>/<sub>/<sup>` seguem válidos em HTML5. `<marquee>` NÃO deve ser usado no projeto — se precisar de animação, usar CSS `animation`/`@keyframes`.

---

## Página 20 — 15. Ligações (uso de Links) + 15.1 Atributos

**Conteúdo:**
- Link cria ligação de uma região (texto/imagem) a outro documento/parte do documento.

```html
<a href="arquivo_destino"> âncora </a>
```

- `arquivo_destino`: endereço do documento de destino.
- `âncora`: texto/imagem clicável.
- Atributos de `<a>`:
  - `HREF`: destino da ligação.
  - `TARGET`: define em qual quadro/aba abre (ex. `target="_blank"`).
  - `NAME`: marca um indicador (destino de outro link) — detalhado na pág. 22.

**Para o projeto:** `<a href>` é a espinha dorsal da navegação entre as páginas HTML que serão criadas (index → sumário → cada página de conteúdo).

---

## Página 21 — 15.2 Caminhos

**Conteúdo:**
- **Caminho relativo:** usado para referenciar documento no MESMO servidor. Exemplo: de `apostila_de_informatica.html` (na pasta `apostilas`) para `doc.html` (na pasta `apostilas/documentos/`):

```html
<a href="documentos/doc.html"> exemplo de caminho relativo </a>
```

- Exige conhecer a estrutura de diretórios do servidor.
- **Caminho absoluto:** referencia documento em OUTRO servidor:

```html
<a href="http://www.faccat.br"> FACCAT - Faculdades de Taquara </a>
```

**Para o projeto:** decisão prática — como as páginas HTML do projeto vão ficar todas na mesma pasta, usar caminhos relativos simples (`pagina-08.html`) entre elas; caminho absoluto só para links externos.

---

## Página 22 — 15.3 Indicadores

**Conteúdo:**
- Atributo `NAME` marca um trecho como ponto de chegada de um link (âncora interna):

```html
<a name="inicio"> Indicadores (uso de links) </a>
```

- Link para esse ponto dentro do mesmo documento:

```html
<a href="#inicio"> Topo do Documento </a>
```

**Para o projeto:** útil para criar botão "voltar ao topo" em páginas longas do site do projeto.

---

## Página 23 — 16. Inserção de Imagens + 16.1 Atributos Básicos

**Conteúdo:**
- `<img src="URL_imagem">`: insere imagem. `SRC` obrigatório.
- Caminho relativo (mesma pasta ou subpasta) ou absoluto (outro servidor, não recomendado).

```html
<img src="arvore.gif">
```

- Extensões comuns: `.gif`, `.jpg`, `.png`, `.bmp`.
- `ALT`: texto alternativo (acessibilidade, aparece se imagem não carrega) — recomendado sempre presente.
- `TITLE`: texto de tooltip ao passar o mouse.

```html
<img src="newred.gif" alt="Novo!!!" title="Novo Vermelho!!!">
```

**Para o projeto:** regra de acessibilidade a aplicar em toda imagem do projeto: sempre `alt`.

---

## Página 24 — WIDTH/HEIGHT, BORDER (continuação 16.1)

**Conteúdo:**
- `width`/`height`: dimensões da imagem em pixels — acelera carregamento pois browser já reserva espaço.

```html
<img src="endereço" alt="descrição" width="largura" height="altura">
```

- `border`: imagem-âncora de link ganha borda por padrão indicando que é link; controla espessura ou remove (`border=0`).

```html
<a href="URL"><img src="imagem" alt="descrição" border=4></a>
<a href="URL"><img src="imagem" alt="descrição" border=0></a>
```

- Pode aplicar borda mesmo sem ser link: `<img src="figura1.gif" alt="minha foto" border=2>`.

**Para o projeto:** `width/height` seguem válidos em HTML5 (boa prática p/ performance); `border` de imagem hoje deve ir para CSS (`border`, `box-shadow`).

---

## Página 25 — ALIGN de imagens

**Conteúdo:**
- Atributo `align` controla como texto flui ao redor da imagem:
  - `TOP`: alinha texto com topo da imagem.
  - `MIDDLE`: alinha texto com meio da imagem.
  - `BOTTOM`: alinha com base (default).
  - `RIGHT`: imagem à direita, texto flui ao redor a partir do topo.
  - `LEFT`: imagem à esquerda, idem.
- Duas imagens lado a lado: uma `align=left` + outra `align=right` na mesma linha.
- Atributo `CLEAR` em `<BR>` libera o texto do alinhamento: `<BR CLEAR=RIGHT>`, `<BR CLEAR=LEFT>`, `<BR CLEAR=ALL>`.

**Para o projeto:** todo esse comportamento de fluxo de texto/imagem é hoje resolvido com CSS `float`/`clear` ou, melhor, `flexbox`/`grid`. Ponto-chave para introduzir layout moderno no projeto.

---

## Página 26 — 17. Molduras de Imagem

**Conteúdo:**
- `vspace`/`hspace`: espaço vertical/horizontal entre imagem e texto ao redor.

```html
<img src="foto.gif" width="148" height="95" align=left vspace="30">
<img src="foto.gif" width="160" height="71" align=right hspace="30">
```

- Combinação dos dois atributos junto de `align`.

**Para o projeto:** `vspace/hspace` → migrar para CSS `margin`.

---

## Página 27 — 18. Tabelas (intro) + 18.1 Elementos básicos + 18.2 Títulos/linhas/elementos

**Conteúdo:**
- Tabelas HTML são definidas em termos de LINHAS (não colunas), diferente do Word.
- Hoje NÃO se deve usar tabela para layout de página — pesquisar conceito "tableless".
- `<TABLE>...</TABLE>`: delimita tabela. Atributo `border` controla exibição de borda.

```html
<table border="borda"> ... </table>
```

- `<CAPTION>...</CAPTION>`: título da tabela.
- `<TR>...</TR>`: delimita uma linha.
- `<TH>...</TH>`: cabeçalho de coluna/linha (dentro de `<TR>`).
- `<TD>...</TD>`: célula/elemento (dentro de `<TR>`).

**Para o projeto:** REGRA IMPORTANTE a repassar ao aluno: tabela só para dados tabulares (ex. horários, notas), nunca para estruturar layout do site.

---

## Página 28 — 18.3 Uma tabela simples + 18.4 Títulos com mais de uma coluna/linha

**Conteúdo:**

```html
<table border=4>
  <caption>Primeiro Exemplo</caption>
  <tr><th>Coluna 1</th> <th>Coluna 2</th></tr>
  <tr><td>Linha 1, Coluna 1</td> <td>Linha 1, Coluna 2</td></tr>
  <tr><td>Linha 2, Coluna 1</td> <td>Linha 2, Coluna 2</td></tr>
</table>
```

- `COLSPAN`: célula ocupa várias colunas.
- `ROWSPAN`: célula ocupa várias linhas.

```html
<table border=1>
  <tr><th colspan=2>colunas 1 e 2</th></tr>
  ...
  <tr><th rowspan=3>3 linhas</th><td>uma linha</td></tr>
</table>
```

**Para o projeto:** primeira tabela real que o aluno vai copiar/testar no HTML do projeto.

---

## Página 29 — 18.5 Tabelas sem borda + 18.6 Extensões de Tabelas (cor de fundo)

**Conteúdo:**
- Tabela sem borda: `<table border="0">`.
- Cor de fundo por célula (`bgcolor`):

```html
<table border=5 cellspacing=5 cellpadding=10>
  <tr>
    <td bgcolor="#e1ffd9">janeiro</td>
    <td>fevereiro</td>
    <td bgcolor="#e1ffd9">março</td>
  </tr>
  ...
</table>
```

- Dica: formatação de tabela complexa fica ilegível no código-fonte puro — editores WYSIWYG ajudam na criação, mas edição de tabela existente precisa ser manual.

**Para o projeto:** `bgcolor` de célula → migrar para CSS (`td { background-color }` ou classes específicas).

---

## Página 30 — Cor de borda (continuação 18.6 Extensões de Tabelas)

**Conteúdo:**
- Atributo `bordercolor` define cor da borda da tabela:

```html
<table border=5 cellspacing=5 cellpadding=10 bgcolor="#e1ffd9" bordercolor="#00ff00">
  ...
</table>
```

- Mesmo exemplo reescrito com `bgcolor` por célula individual + `bordercolor` geral.

**Para o projeto:** `bordercolor` → CSS `border-color`. Fecha o bloco de tabelas com nota geral: tudo de estilo visto nas págs. 27-30 (cor, borda, espaçamento) deve migrar para `style.css` no projeto final.

---

## Página 31 — 19. Formulários HTML + 19.1 Criando um Form + 19.2 Parâmetros do Form

**Conteúdo:**
- Formulários permitem que usuário submeta dados a uma página, tratados/armazenados conforme aplicação.
- Estrutura básica:

```html
<form action="pagina.php" method="post">
  <!-- conteúdo do form -->
</form>
```

- `ACTION`: script/página destino que trata os dados.
- `METHOD`: `GET` (valores visíveis na URL, menos seguro/não recomendado) ou `POST` (transparente ao usuário, mais recomendado).

**Para o projeto:** início do bloco de formulários — mais avançado, normalmente entra depois que o aluno já domina estrutura/estilo básico.

---

## Página 32 — 19.3 Elementos do Form: Campo Texto + Campo Senha

**Conteúdo:**
- Todo elemento de input tem parâmetro `name` (identifica variável) e deve estar entre `<form>` e `</form>`.
- **Campo texto:**

```html
<input type="text" size="" maxlength="" name="" value="">
```

- `size`: tamanho visível em caracteres. `maxlength`: tamanho máximo aceito. `value`: valor pré-definido.
- **Campo senha:** idêntico ao texto, mas mascara caracteres com `*`. Atenção: sem nenhuma criptografia real, só máscara visual.

```html
<input type="password" size="" maxlength="" name="" value="">
```

**Para o projeto:** primeiro contato com inputs reais — base para qualquer formulário de contato do projeto.

---

## Página 33 — Botão Rádio + Checkbox + Botão Submeter (continuação 19.3)

**Conteúdo:**
- **Botão rádio (radio):** múltipla escolha, só 1 selecionável — mesmo `name` em todo o grupo.

```html
<input type="radio" name="" value="" checked>
```

- **Checkbox:** múltipla escolha, várias opções possíveis — cada opção com `name` independente.

```html
<input type="checkbox" name="" value="" checked>
```

- `checked`: define estado inicial marcado/selecionado.
- **Botão submeter (submit):** envia formulário para o destino definido em `action`.

```html
<input type="submit" name="" value="">
```

**Para o projeto:** conjunto completo de inputs de escolha — necessário para formulários mais ricos (pesquisas, avaliações).

---

## Página 34 — Botão Reset + Select + Área de Texto (continuação 19.3)

**Conteúdo:**
- **Botão reset:** restaura todos campos do form aos valores iniciais (`value` de cada campo).

```html
<input type="reset" name="" value="">
```

- **Select:** seleciona uma ou mais opções de lista predefinida.

```html
<select name="" size="" multiple>
  <option value="">texto da opção</option>
</select>
```

- `multiple`: permite seleção múltipla (Ctrl/Shift). `size`: opções visíveis por vez (1 = combo box; >1 = select list).
- **Área de texto (textarea):** entrada multi-linha.

```html
<textarea cols="" rows="">texto</textarea>
```

- `cols`/`rows`: dimensões. Sem `value` — texto inicial vai direto entre as tags.

**Para o projeto:** fecha o conjunto de elementos de formulário — próximo passo é tratar os dados enviados (pág. 35).

---

## Página 35 — 19.4 Trabalhando com os dados enviados pelo Form

**Conteúdo:**
- Form submete dados a um script (definido em `action`), que pode ou não estar na mesma página do form.
- No script destino, são criadas automaticamente variáveis com os mesmos nomes dos elementos do form.

```html
<form action="teste.php" method="post">
  Digite seu nome <input type="text" name="nome"><br>
  <input type="submit" name="enviar" value="Enviar">
</form>
```

- Ao submeter, `teste.php` recebe variável `$nome` com o texto digitado (contexto PHP).

**Para o projeto:** aqui a apostila sai do HTML puro e entra em processamento server-side (PHP) — marcar como tópico avançado/opcional dependendo do escopo do projeto do aluno.

---

## Página 36 — 19.5 Colocando em Prática (tutorial.php)

**Conteúdo:**
- Criação de 2 arquivos no servidor de teste: `tutorial.php` (formulário com perguntas) e `resultado.php` (exibe respostas).
- Código completo de `tutorial.php`: campo texto (nome), checkbox (leu o tutorial), select (nota 0-3), submit.

```html
<html>
  <head>
    <meta charset="utf-8">
    <title>Meu Formulário</title>
  </head>
  <body>
    <h3 align=center>Meu Primeiro Formulário HTML</h3>
    <form action="resultado.php" method="post">
      Nome <input type="text" name="nome"><br>
      Eu li o tutorial todinho <input type="checkbox" name="leu"><br>
      Qual nota você dá para o tutorial?
      <select name="nota">
        <option value="0">Nota 0</option>
        <option value="1">Nota 1</option>
        <option value="2">Nota 2</option>
        <option value="3">Nota 3</option>
      </select>
      <input type="submit" value="Enviar">
    </form>
  </body>
</html>
```

- Código de `resultado.php`, recebendo dados via `$_POST['nome']`, `$_POST['leu']`, `$_POST['nota']`, com lógica `isset()` para checkbox.

**Para o projeto:** exemplo completo de ponta a ponta (form → processamento) — referência prática se o projeto avançar para PHP.

---

## Página 37 — Testando com Wamp + Conclusão + Fontes bibliográficas

**Conteúdo:**
- Para testar: instalar Wamp, salvar `tutorial.php` e `resultado.php` na pasta `www` do Wamp, verificar serviços online (ícone verde).
- Acessar via `localhost/tutorial.php` no navegador (necessário para PHP funcionar).
- Conclusão: tutorial mostrou uso de forms HTML, parâmetros, captura/uso de dados via PHP + Wamp.
- Fontes usadas na elaboração da apostila: `www.icmc.usp.br/ensino/material/html/intro.html` (autora Maria Alice Soares de Castro) e `www.juliobattisti.com.br` (tutorial de Julio Sabreu).

**Para o projeto:** última página — fecha o ciclo prático. Serve de checklist final: "se seu formulário funciona local com Wamp, o básico de HTML+PHP está dominado".

---

## Como usar este arquivo para o projeto

1. **Fase 1 (HTML puro, iniciante):** páginas 3, 6, 7, 8, 11-22, 27-28 — estrutura, texto, listas, links, imagens, tabelas simples. Sem CSS ainda, só tags e atributos nativos (mesmo os obsoletos, para entender a origem).
2. **Fase 2 (introduzir CSS):** ao encontrar atributo obsoleto (`bgcolor`, `align`, `font`, `border`, `bordercolor`, `vspace/hspace`), criar a regra equivalente em `style.css` no lugar do atributo inline. Cada bloco acima já indica o mapeamento (`align` → `text-align`, `font` → `font-family`/`color`/`font-size`, etc).
3. **Fase 3 (formulários):** páginas 31-34 — elementos de form em HTML puro, estilizados via CSS (não via atributo).
4. **Fase 4 (opcional/avançada):** páginas 35-37 — processamento server-side (PHP), fora do escopo de HTML/CSS caso o projeto seja só front-end estático.

Cada página deste `.md` deve virar futuramente 1 arquivo `pagina-NN.html` correspondente, com o CSS movido para `style.css` usando classes/IDs nomeados por página (ex: `.pagina-11 h1`).
