# Site — Daniel Cruz

Site de página única, sem framework e sem build: HTML, CSS e JavaScript em um
arquivo só (`index.html`), mais a pasta `assets/`. Está no ar em
**https://danielcruzsites.com.br**, publicado pela Vercel a partir do GitHub.

Revisão final fechada em 08/12/2026. A ideia é não mexer mais na página, só
nos poucos pontos listados em "Trocas previstas".

---

## Ver no seu computador

Duplo clique em `index.html` já abre. Para ver igual ao que vai ao ar
(recomendado), rode na pasta do projeto e abra o endereço que aparecer:

```bash
npx serve
```

---

## Estrutura

```
.
├── index.html      ← a página inteira: HTML + CSS + JS
├── vercel.json     ← endereços curtos (redirecionamentos), ver abaixo
├── robots.txt
├── sitemap.xml     ← atualize a data (lastmod) quando publicar mudança grande
└── assets/
    ├── img/        ← fotos, prints dos projetos e og-capa.jpg (imagem de compartilhamento)
    ├── logo/       ← símbolo, ícone da aba (dc-favicon.svg, dc-icone-192.png, dc-icone-180.png)
    └── docs/       ← manual antigo da marca (era do tema claro)
```

As pastas `redesign/` e `instagram/` são material de apoio (cartões do
Instagram, modelos, prints) e **não vão para o ar**.

Ordem das seções: topo → projetos → diferenciais e "onde o site entra" →
pacotes → como funciona e garantias → sobre → dúvidas → chamada final →
rodapé.

A calculadora de investimento, que ficava logo depois dos pacotes, saiu da
página em 8/12/2026. Se um dia voltar, a versão com ela está no histórico do
projeto.

---

## Trocas previstas (o que ainda pode mudar)

Cada ponto tem uma palavra-chave para achar no `index.html` com Ctrl+F.

### 1. Depoimentos — procure `DEPOIMENTO (guardado)`
Cada cartão de projeto tem um espaço guardado para a frase do dono do
projeto. Para ativar um: apague a linha que começa com
`<!-- DEPOIMENTO (guardado)` e a linha `fim do DEPOIMENTO -->`, e troque a
frase e a assinatura pelas reais. **Só entra frase verdadeira e autorizada.**

### 2. Domínio da Campus Copy — procure `CAMPUS-DOMINIO`
Enquanto ela usa endereço provisório, a barra do navegador mostra só o nome.
Quando tiver domínio próprio, troque em três lugares: o nome na barra e o
link do cartão, e a linha `campus` da lista `PROJ` (campos `url` e `href`),
no script do fim da página.

### 3. Volta do Benício Advogados — procure `BENICIO (guardado`
O projeto está guardado em quatro pontos, numerados de 1 a 4 (faixa do
celular, aba do topo, cartão e lista `PROJ`). Em cada um, siga a instrução
escrita ali. Os textos da página não dizem quantos projetos existem, então
não há mais nada para reescrever. Com quatro cartões a grade passa sozinha
para dois por linha.

### 4. Projeto novo
Copie um bloco `<article class="case"> ... </article>` e cole no fim da lista
`.cases`. Troque número, textos, link e a imagem: um print da parte que só
aquele site tem (`case-NOME.webp`, 1280 px de largura, e `case-NOME-640.webp`).
Na etiqueta ao lado do número vão o segmento e o tipo de página (One page,
Landing page ou Site institucional): use o tipo que o projeto realmente é.
Na vitrine do topo, acrescente uma aba em `.tabs`, uma linha na lista `PROJ`
(prints `NOME-computador.webp` e `NOME-celular.webp`) e um item em
`.hstrip__list` (`NOME-celular-mini.webp`, 400 px de largura).

### 5. Preços e condições
Os valores aparecem em: topo (a partir de R$ 497), os três pacotes, as
dúvidas ("Quanto custa?" e "O site e o domínio serão meus?", que cita a
renovação anual de R$ 197) e o plano de cuidado (R$ 49,90 por mês). Mudou um,
confira os outros.

Os pacotes, desde 8/12/2026, levam o nome que o mercado usa:

| Pacote | O que é | A partir de |
|---|---|---|
| One page | site de página única, com os textos do cliente | R$ 497 |
| Landing page | página única feita para levar ao WhatsApp, com textos revisados | R$ 997 |
| Landing page, versão completa | textos escritos por mim, medição e cadastro no mapa do Google | R$ 1.497 |
| Site institucional | várias páginas, com textos escritos por mim | sob medida, sem valor na página |

Esses nomes aparecem nos três cartões de pacote e em quatro dúvidas
("Quanto custa?", "Qual é o prazo?", "Preciso fornecer os textos?" e
"E se eu quiser mudar ou adicionar algo depois?").

Cada projeto da vitrine leva na etiqueta o **tipo de página** (hoje os três
são Landing page), e não mais o nome de um pacote. Ainda não existe Site
institucional publicado, e nenhum texto da página diz que existe.

### 6. WhatsApp
Uma linha só, no início do `<script>`: `const WHATSAPP_NUMERO = '5574981301345';`
Os botões puxam desse lugar, cada um com uma mensagem diferente (`data-msg`).

---

## De onde veio cada contato (origem na mensagem)

A página não usa cookies nem guarda nada no navegador. Para saber de onde a
pessoa veio, o endereço divulgado leva um código, e a página escreve a origem
dentro da mensagem do WhatsApp ("Olá, Daniel! Cheguei pelo anúncio. Quero…").

| Onde divulgar | Endereço para usar | O que chega na mensagem |
|---|---|---|
| Link da bio do Instagram | `danielcruzsites.com.br/bio` | Cheguei pelo link da bio do Instagram. |
| Mensagem de prospecção (direct ou WhatsApp) | `danielcruzsites.com.br/oi` | Cheguei pelo link que você me enviou. |
| Stories | `danielcruzsites.com.br/stories` | Cheguei pelos stories. |
| Anúncio | `danielcruzsites.com.br/anuncio` | Cheguei pelo anúncio. |
| Perfil da Empresa no Google | `danielcruzsites.com.br/google` | Cheguei pelo Google. |
| Parceiro que indica | `danielcruzsites.com.br/indica` | Cheguei por indicação. |
| Cartão ou material impresso (QR code) | `danielcruzsites.com.br/qr` | Cheguei pelo QR code. |
| Endereços dos cartões fixados (`/quem-sou`, `/como-funciona`, `/projetos`) | já prontos | Cheguei pelo Instagram. |

Sem código, a página ainda reconhece sozinha quem chegou clicando no
Instagram ou em uma busca do Google. Quem digita o endereço puro chega sem
frase de origem.

Os endereços curtos são redirecionamentos do arquivo `vercel.json` e só
funcionam na Vercel. **Se o site mudar de hospedagem, recrie esses
redirecionamentos lá**; a forma longa (`danielcruzsites.com.br/?o=bio`,
`?o=dm`, `?o=stories`, `?o=anuncio`, `?o=google`, `?o=indica`, `?o=qr`)
funciona em qualquer hospedagem.

Cada botão também tem a sua mensagem, o que mostra em que parte da página a
pessoa clicou:

| Mensagem começa com | Botão |
|---|---|
| Vi seu site e quero um orçamento. | Cabeçalho ("Pedir orçamento") e menu do celular |
| Quero meu site profissional… | Topo ("Quero meu site") |
| Vi os seus projetos e quero o meu… | Projetos ("Quero o meu") |
| Quero um site One page. / Quero uma Landing page. / Quero um orçamento de Site institucional. | Botão de cada pacote |
| Vi seu site e queria conversar sobre o meu projeto. | Sobre ("Falar com o Daniel") |
| Tenho uma dúvida que não encontrei no site: | Dúvidas ("Mandar minha dúvida") |
| Quero saber o valor para o meu caso… | Dúvidas, dentro de "Quanto custa?" |
| Quero meu orçamento. Trabalho com: | Chamada final |
| Tenho uma dúvida antes de decidir: | Chamada final ("Me manda a sua pergunta") |
| Vim pelo seu site e quero um orçamento. | Botão flutuante |

---

## Publicar

A Vercel publica sozinha o que entra no ramo principal do GitHub. O
`vercel.json` vai junto e cria os endereços curtos. Depois de publicar,
confira: a página inicial, um endereço curto (por exemplo `/bio`) e um botão
de WhatsApp.

A imagem de compartilhamento (`assets/img/og-capa.jpg`, 1200 × 630) é gerada
a partir de `redesign/og.html`. O WhatsApp guarda a imagem antiga por um
tempo; isso se resolve sozinho.

---

## Decisões que valem manter

**Tema escuro definitivo.** Todas as cores ficam no `:root`. Não criar cor
nova nem redesenhar.

**Verde é ação.** `#25D366` só em botão ou link que leva ao WhatsApp.

**Azul é a marca.** `#2E6BFF` em bordas e preenchimentos, `#78A2FF` em texto
de destaque e foco.

**Âmbar é o detalhe.** `#F2B65A` com moderação: números, rótulo de seção e
fita. Nunca em botão.

**Nada inventado.** Sem cliente, número ou depoimento que não seja real.

**Texto sem contagem de projetos.** Para a página não envelhecer quando um
projeto entra ou sai.

**Celular.** Só projetos e diferenciais deslizam para o lado. Preço, prazo e
condições ficam empilhados e à vista.

**Sem armazenamento no navegador.** A página não usa localStorage,
sessionStorage nem cookies.

**Funciona sem JavaScript.** Os links de WhatsApp já vêm completos no HTML, e
o que fica escondido (animação ao rolar, respostas das dúvidas, listas dos
pacotes no celular) só se esconde depois que o script roda sem erro e marca a
página com a classe `js-on`.

**Movimento reduzido respeitado.** Não altere o bloco
`@media (prefers-reduced-motion: reduce)`.

**Acessibilidade.** Foco visível no teclado, `aria-expanded` no menu, nas
dúvidas e nos pacotes, `aria-pressed` nas abas do topo, `alt` nas imagens.

---

## Paleta

| Uso | Token | Hex |
|---|---|---|
| Fundo principal | `--navy-deep` | `#05070D` |
| Superfícies e cards | `--gray-bg` | `#0B101B` |
| Bordas e divisores | `--line` | `#1A2334` |
| Azul da marca | `--navy` | `#2E6BFF` |
| Azul claro (destaques) | `--navy-tint` | `#78A2FF` |
| Âmbar (detalhes) | `--accent` | `#F2B65A` |
| Âmbar escuro | `--accent-deep` | `#C99239` |
| Texto | `--ink` | `#EEF2FA` |
| Texto secundário | `--ink-soft` | `#9DA9BE` |
| Ação, WhatsApp | `--wa` | `#25D366` |

Tipografia: **Sora** nos títulos e botões, **Manrope** no texto.
