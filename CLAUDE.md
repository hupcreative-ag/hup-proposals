# HUP Proposals — Guia para o Claude

Este arquivo descreve tudo que o Claude precisa saber para trabalhar neste projeto de forma autônoma: criar novas propostas, ajustar conteúdo, fazer deploy e criar novos tipos de página.

---

## Visão geral do projeto

Sistema de propostas comerciais da HUP Creative. Cada cliente recebe uma URL única com token para acessar a proposta.

- **URL de produção:** `https://proposta.hup.com.br/:slug?token=<token>`
- **Deploy:** EasyPanel via webhook (`cat .deploy-webhook`) — sempre requer `git push` antes
- **Stack:** Node.js + Express + EJS
- **WhatsApp do Jose:** +5571993386304

---

## Estrutura de arquivos

```
proposals/          → um .json por cliente (dados da proposta)
views/
  proposal.ejs          → template: Gestão de Redes Sociais
  proposal-branding.ejs → template: Branding e Criação
assets/             → imagens do portfólio (sincronizadas separadamente via deploy-assets.sh)
server.js           → rotas; seleciona a view baseado em proposal.type
CLAUDE.md           → este arquivo
hup-base.md         → identidade e conteúdo base da HUP
```

---

## Como criar uma nova proposta

### 1. Copiar o template correto

```bash
# Branding / identidade visual
cp proposals/_template-branding.json proposals/<slug>.json

# Gestão de redes sociais
cp proposals/_template-redes.json proposals/<slug>.json
```

Depois editar o arquivo com os dados do cliente.

### 2. Criar o arquivo JSON em `proposals/<slug>.json`

O `slug` vira a URL: `/neurobiota` → `proposals/neurobiota.json`

**Escolha o tipo:**

| `type`      | View usada              | Quando usar                          |
|-------------|-------------------------|--------------------------------------|
| `branding`  | `proposal-branding.ejs` | Identidade visual, criação de marca  |
| *(ausente)* | `proposal.ejs`          | Gestão de redes sociais, pacotes mensais |

---

### Esquema JSON — tipo `branding`

```json
{
  "slug": "nome-cliente",
  "token": "token-unico-aqui",
  "type": "branding",
  "serviceType": "Branding e Criação",
  "client": {
    "contacts": ["Nome1", "Nome2"],
    "company": "Nome da Empresa"
  },
  "expiresAt": "AAAA-MM-DD",
  "proposalTitle": "Branding NomeEmpresa",
  "proposalIntro": "Texto introdutório da proposta...",
  "items": [
    {
      "id": "01",
      "name": "Nome do Entregável",
      "subtitle": "Descrição curta · contexto",
      "price": "R$ X.XXX",
      "gift": false,
      "note": "Inclui: ...",
      "obs": "Não inclui...",
      "deliverables": [
        "Item 1",
        "Item 2"
      ]
    }
  ],
  "investment": {
    "total": "R$ XX.XXX",
    "cashDiscount": "R$ XX.XXX",
    "installments": {
      "count": 6,
      "value": "R$ X.XXX",
      "method": "Pix ou boleto"
    }
  },
  "cta": {
    "meetingLink": "https://wa.me/5571993386304",
    "whatsapp": "71 9 9338-6304",
    "email": "jose@hup.com.br"
  }
}
```

**Campos opcionais nos items:**
- `"gift": true` → preço aparece riscado + badge "BRINDE" piscando
- `"note"` → texto em cyan itálico abaixo dos entregáveis (`*`)
- `"obs"` → texto em cinza itálico abaixo do note (`*`)

---

### Esquema JSON — tipo gestão de redes (sem `type`)

```json
{
  "slug": "nome-cliente",
  "token": "token-unico-aqui",
  "serviceType": "Gestão de Redes Sociais",
  "client": {
    "contact": "Nome do Contato",
    "company": "Nome da Empresa"
  },
  "issuedAt": "AAAA-MM-DD",
  "expiresAt": "AAAA-MM-DD",
  "packages": [
    {
      "id": "A",
      "name": "Pacote A",
      "price": "R$ X.XXX/mês",
      "minMonths": 3,
      "recommended": false,
      "groups": [
        {
          "title": "Publicações mensais",
          "items": ["4 vídeos roteirizados + legendas", "8 publicações estáticas + legendas"]
        }
      ]
    }
  ],
  "cta": {
    "meetingLink": "https://wa.me/5571993386304",
    "whatsapp": "71 9 9338-6304",
    "email": "jose@hup.com.br"
  }
}
```

`"issuedAt"` é opcional: quando presente, mostra "Emitida em DD/MM/AAAA" no topo do hero.

---

### 2. Gerar token

Use qualquer string única. Sugestão de padrão: `<slug>-<ano>` ou UUID curto.
Exemplo: `"nb-brand-2026"`, `"tratdent-2026"`, `"abc123-xyz"`

---

### 3. Fazer deploy

**Sempre nesta ordem:**

```bash
# 1. Commit os arquivos novos/alterados
git add proposals/<slug>.json views/<arquivo-se-alterado>.ejs server.js
git commit -m "feat: proposta <NomeCliente>"

# 2. Push para o repositório (EasyPanel faz pull do git)
git push

# 3. Disparar o rebuild via webhook
curl -s -X POST "$(cat .deploy-webhook)"
```

> ⚠️ O deploy SEM git push não tem efeito — o Docker rebuilda a partir do repositório git, não dos arquivos locais.

**Aguardar ~60s** para o build terminar antes de testar a URL.

---

### 4. Entregar o link ao cliente

```
https://proposta.hup.com.br/<slug>?token=<token>
```

---

## Como criar um novo tipo de proposta

1. Criar `views/proposal-<tipo>.ejs` baseado em `proposal-branding.ejs` ou `proposal.ejs`
2. Adicionar `"type": "<tipo>"` no JSON do cliente
3. Adicionar a lógica no `server.js`:

```js
const VIEWS = {
  branding: 'proposal-branding',
  // novo tipo aqui:
  ecommerce: 'proposal-ecommerce',
};
const view = VIEWS[proposal.type] || 'proposal';
res.render(view, { proposal, assets });
```

---

## Vídeos do portfólio (YouTube)

A lista fica em `videos.json` (raiz) e é usada pelas propostas `serie` e pela página pública `/videos` (portfólio institucional de vídeo, sem token).

- Cada item: `url`, `formato` (`vertical` ou `horizontal`), `legenda`, `categoria` (vira filtro em `/videos`), `preview` (MP4 opcional).
- A ordem do arquivo é a ordem padrão da fila.
- Numa proposta, `"videosFirst": ["<id do YouTube>", ...]` puxa esses vídeos para o início, nessa ordem.
- `"videosLast": [...]` manda vídeos para o fim da fila; `"videosHide": [...]` esconde vídeos naquela proposta. `"capa": "maxres1"` (ou `maxres2`/`maxres3`) escolhe outro frame do YouTube como capa.
- `"videosOnly": [...]` mostra só esses vídeos, nessa ordem (seleção curta para o cliente).
- Na proposta, os horizontais mostram 5 e o resto fica no "Ver mais".
- `"portfolio": { "afterBudget": true, "title", "desc", "verticalTitle", "horizontalTitle", "link": { "url", "label", "title", "text" } }` sobe os vídeos para logo depois do orçamento e mostra um banner com botão para o portfólio completo (`/videos`). `"hidePhotos": true` tira a fotografia. Os números das seções se ajustam sozinhos.
- `"portfolio": { "layout": "palco" }` troca o carrossel e a grade pelos blocos da página `/videos`: verticais num palco 3D (setas, swipe, contador) e horizontais num player grande com a lista ao lado. Usado na `formatura-abc`.
- O bloco de vídeos fica em `views/partials/serie-videos.ejs` (layout palco em `views/partials/serie-videos-palco.ejs`; o JS fica no bloco "PALCO" de `proposal-serie.ejs`).
- O `Dockerfile` copia `videos.json`; sem ele a lista não vai para produção.

---

## Destaques no orçamento (serie)

- `"budget": { "highlight": { "big": "2", "tag", "title", "text", "points": [...] } }` mostra um card de destaque acima da tabela do orçamento (ex.: "2 câmeras no padrão").
- Num item do orçamento, `"badge": "2 câmeras inclusas"` mostra um selo azul abaixo do nome.

## Sincronizar assets (imagens do portfólio)

As imagens ficam num volume persistente no VPS — **não são** rebuiltadas no deploy.
Para atualizar fotos novas:

```bash
./deploy-assets.sh
```

---

## Propostas existentes

| Slug         | Tipo       | Cliente          | Token              |
|--------------|------------|------------------|--------------------|
| `tratdent`   | redes      | Equipe Tratdent  | `d12da616-41c6-...` |
| `neurobiota` | branding   | Natalia, Aiêsca, Rodrigo | `nb-brand-2026` |
| `natalia-carvalho` | site | Dra. Natália Carvalho | `natalia-site-2026` |
| `stelina-schettini` | redes | Stelina Schettini | `stelina-redes-2026` |
| `crema-signature` | serie (audiovisual + foto, orçamento interativo) | Crema Signature | `crema-signature-2026` |
| `davi-castillo` | serie (vídeo único, sem `budget.episodes`, captação à escolha) | Davi Castillo | `davi-castillo-2026` |
| `matheus-cohim` | serie (pacotes 4/6/8 vídeos com teleprompter; edição opcional com `valueBy` por pacote) | Matheus Cohim | `matheus-cohim-2026` |
| `formatura-abc` | serie (cobertura de evento, câmera extra opcional, portfólio logo após o orçamento) | Formatura do ABC | `formatura-abc-2026` |
| `formatura-abc-cerimonia` | serie (opção só da cerimônia, 8h30–12h, 2 câmeras no padrão com destaque, R$ 2.300) | Formatura do ABC | `formatura-abc-cerimonia-2026` |
| `bahia-noticias` | serie (meia diária 03/12/2026 + edição + brutas; drone opcional) | Bahia Notícias | `bahia-noticias-dez-2026` |
| `delmar` | serie (institucional de fim de ano: 2 visitas sáb 1h30 R$ 250 + dom 3h R$ 400, edição de reel 4K R$ 200; total R$ 850) | Del Mar (Tita) | `delmar-2026` |

---

## Estado atual do proposal-branding.ejs (último sync: 2026-04-22)

| Recurso | Estado |
|---|---|
| Hero | Logo HUP + badge tipo + título rotativo + subtítulo com múltiplos contatos |
| Hero fundo | Grade hexagonal com luz orbital azul nas bordas (sem quadrado girando) |
| Seção 03 serviços | Grid 4 colunas, setas SVG inline cyan (não emoji) |
| Seção 04 portfólio | Redes / E-commerce / Off-line / Audiovisual / Fotografia / Packaging |
| Fotografia | 3 linhas de ticker, `splitRows()` garante cada imagem em 1 linha só |
| Fotografia mobile | Filtros mostram 3 linhas; velocidades ~100–200s |
| Packaging desktop | Bento horizontal com scroll drag + tall cards |
| Packaging mobile | Grid 2 colunas, colapsável com "Ver mais" |
| Masonry mobile | 2 colunas em qualquer tamanho |
| Seção 06 proposta | Cards de itens com stagger + bloco investimento com animação de entrada |
| Gift item | Preço riscado + badge "BRINDE" piscando em cyan |
| Botão "Quero avançar" | Pulsa com glow azul |
| Múltiplos contatos | `client.contacts` array → "A, B e C" no hero |

## Padrões visuais (não alterar sem necessidade)

- **Cores:** `--blue: #1400FF` · `--cyan: #00CFFF` · `--bg: #0a0a0a`
- **Fontes:** Space Grotesk (corpo) + Poppins (títulos hero)
- **Seções numeradas:** 01 Hero · 02 Quem somos · 03 Serviços · 04 Portfólio · 05 Clientes · 06 Proposta · 07 CTA
- **Animações:** `.reveal` para entrada por scroll · `.hero-item` para entrada do hero · `.branding-card` para cards com stagger

---

## Contexto da agência (para textos e copy)

Ver `hup-base.md` para textos institucionais, lista de clientes, descrição dos serviços e pacotes de referência.
