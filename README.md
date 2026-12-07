# Landing page — Daniel Cruz

Site de página única, sem framework e sem build. É HTML, CSS e JavaScript em
um arquivo só (`index.html`) mais a pasta `assets/`. Abre no navegador com
duplo clique e publica em qualquer hospedagem estática.

---

## Rodar na sua máquina

Duplo clique em `index.html` já funciona. Se quiser servir localmente
(recomendado, porque alguns navegadores bloqueiam arquivos locais):

```bash
# Python (já vem instalado no Mac e no Linux)
python3 -m http.server 8000
# depois abra http://localhost:8000

# ou com Node
npx serve
```

---

## Estrutura

```
.
├── index.html                    ← a página inteira: HTML + CSS + JS
├── robots.txt                    ← trocar SEU-DOMINIO
├── sitemap.xml                   ← trocar SEU-DOMINIO e a data
└── assets/
    ├── img/
    │   ├── daniel-cruz.jpg           foto do Sobre (em uso)
    │   ├── daniel-cruz-fechado.jpg   corte alternativo, mais aproximado
    │   ├── daniel-cruz.webp          mesma foto, formato leve
    │   ├── projeto-luis-desktop.webp print do projeto do Dr. Luis Eduardo no card
    │   ├── projeto-campus-copy-desktop.png print do projeto da Campus Copy no card
    │   ├── projeto-allyson-desktop.png print do projeto do Benício Advogados no card
    │   └── projeto-allysson-mobile2.png print do escritório Benício no celular do hero
    ├── logo/
    │   ├── dc-simbolo.svg            símbolo (em uso no cabeçalho)
    │   ├── dc-simbolo-branco.svg     fundo escuro
    │   ├── dc-simbolo-preto.svg      uma cor: carimbo, gravação
    │   ├── dc-favicon.svg            aba do navegador (em uso)
    │   ├── dc-logo-horizontal.svg    assinatura de e-mail, cabeçalhos
    │   ├── dc-logo-empilhado.svg     redes sociais, cartão
    │   └── png/                      as mesmas em PNG transparente
    └── docs/
        └── dc-especificacao.md       manual da marca: cores, medidas, regras
```

---

## O que trocar antes de publicar

### 1. WhatsApp
Está em **uma linha só**, no início do `<script>`, no fim do `index.html`:

```js
const WHATSAPP_NUMERO = '5574981301345';
```

Os 14 botões da página puxam desse único lugar, cada um com uma mensagem
pré-preenchida diferente (definida no atributo `data-msg` de cada botão).

### 2. Domínio
Procure por `SEU-DOMINIO` em `robots.txt` e `sitemap.xml` e substitua.

### 3. Domínios dos projetos
Os três cards de projeto da seção **Projetos** apontam para:

- `https://www.luiseduardoadv.com.br/` (Dr. Luis Eduardo, 1º card)
- `https://campus-copy-landing-page.vercel.app/` (Campus Copy, 2º card)
- `https://drallyssonbenicio.vercel.app/` (Benício Advogados, 3º card)

Confirme que os três estão no ar antes de publicar, porque a página anuncia
todos como "No ar" e o visitante vai clicar.

### 4. Depoimentos reais
A seção de depoimentos está **guardada comentada** no HTML (procure por
`DEPOIMENTOS — GUARDADO PARA QUANDO VOCÊ TIVER OS REAIS`), já pronta para
ativar: o grid se adapta sozinho a 1, 2 ou 3 depoimentos. Quando tiver as
frases verdadeiras, siga as instruções no próprio comentário — isso inclui
remover a tira "E estou começando agora" da seção "Sobre" (`.about__soon`)
e reconferir a alternância de fundos branco/cinza das seções abaixo.

### 5. Garantia
A seção "Como eu tiro o risco da sua mão" promete 50/50, aprovação antes
de publicar e uma refação inclusa. **Confirme que você consegue cumprir os
três** antes de deixar no ar. Garantia não honrada é pior que garantia
nenhuma.

---

## Como adicionar um projeto novo

Na seção `PROJETOS`, copie um bloco inteiro `<article class="case"> ... </article>`
e cole no fim da lista `.cases`. Troque número, textos, link e a imagem: um print
da parte que só aquele site tem (1280 px de largura, em `.webp`, com o nome
`case-NOME.webp`), mais uma cópia com 640 px de largura, `case-NOME-640.webp`,
que é a que o celular baixa (ajuste o `srcset` do bloco). Os cartões ficam dois
por linha no computador e lado a lado, para deslizar, no celular. Mantenha os
textos curtos: uma frase na descrição e uma na "Solução sob medida".

O projeto novo também entra na vitrine do topo: uma aba em `.tabs` e uma linha
na lista `PROJ` do script (prints `NOME-computador.webp` e `NOME-celular.webp`),
e um item na faixa de prévias do celular (`.hstrip__list`), que usa uma cópia
leve do print do celular com 400 px de largura: `NOME-celular-mini.webp`.

Não esqueça de atualizar "Quatro sites no ar" (título da seção e indicador do
topo) e a frase do bloco "Seu segmento não está aqui?", que cita os segmentos
já atendidos por nome.

---

## Publicar

Qualquer uma serve, todas com plano gratuito:

**GitHub Pages** — Settings → Pages → Branch `main` → `/root`.
Sai em `https://usuario.github.io/repositorio`.

**Vercel** ou **Netlify** — conecte o repositório e faça deploy. Sem
configuração, porque não há build. Domínio próprio nas configurações.

Depois de apontar o domínio, atualize `robots.txt` e `sitemap.xml`.

---

## Decisões que valem manter

**Verde é ação.** `#25D366` só em botão que leva ao WhatsApp. Nunca na
logo, nunca em decoração. É o que faz o verde significar algo.

**Tema escuro nos tokens.** Todas as cores ficam no `:root`. Os nomes antigos
dos tokens foram mantidos para nada quebrar, e cada um tem um comentário com o
papel que cumpre agora (por exemplo, `--navy-deep` é o fundo da página).

**Azul é a marca.** `#2E6BFF` e `#78A2FF` em destaques, ícones e detalhes.

**Âmbar é o detalhe.** `#F2B65A` com moderação: números, selos e o rótulo
de cada seção. Nunca em botão e nunca em texto longo.

**Sem localStorage.** Se você for editar com IA, saiba que a página não
usa nem precisa de armazenamento no navegador.

**Funciona sem JavaScript.** Os links de WhatsApp já vêm completos no HTML, e o que
fica escondido até aparecer (animação ao rolar, respostas do FAQ) só se esconde
depois que o script termina sem erro e marca a página com a classe `js-on`.
Se o script falhar, tudo continua visível.

**Movimento reduzido respeitado.** Há um bloco
`@media (prefers-reduced-motion: reduce)` que desliga as animações para
quem configurou isso no sistema. Não remova.

**Acessibilidade.** Foco visível no teclado, `aria-expanded` no menu e no
FAQ, `aria-pressed` nas abas da vitrine do topo, `alt` em todas as imagens.
Ao adicionar seção, mantenha o padrão.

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
| Texto secundário | `--ink-soft` | `#8E9AB0` |
| Ação, WhatsApp | `--wa` | `#25D366` |

Tipografia: **Sora** nos títulos, **Manrope** no texto.
