# CLAUDE.md — Normatização 360º (Landing Page · Liz Gomes)

## 1. O que é este projeto
Landing page de **vendas** do serviço **Normatização 360º**, da **Liz Gomes Sociedade de Advogados** — nicho de **direito legislativo municipal**. O serviço faz a revisão/modernização da **Lei Orgânica (LOM)**, do **Regimento Interno (RI)** e do **Código de Ética** de Câmaras Municipais, com cronograma de 8 meses.

O objetivo da página é converter vereadores/presidentes de Câmara para **agendar um diagnóstico pelo WhatsApp**.

> ⚠️ Este repositório (`Jef1N/Normatiza-o-360`) é **só a landing page**. Ele foi separado de um monorepo diferente (`Jef1N/Liz-gomes`, que é o projeto **VereadorIA**, um backend sem relação com esta página). Não misturar os dois.

## 2. Stack e estrutura
Site **estático**, **sem build e sem framework** — HTML + CSS + JS vanilla. Não adicionar bundler/dependências sem necessidade real.

```
index.html          # página principal (uma página só, várias seções)
styles.css          # todo o CSS (tokens em :root)
script.js           # interações (IIFE vanilla)
privacidade.html    # página de Política de Privacidade (LGPD)
assets/             # imagens, logos, mockups, favicon
README.md
```

### Rodar/prever localmente
É estático: `npx serve .` ou `python3 -m http.server`. 
Para **validar visualmente** nesta sandbox, use **Playwright** (já instalado) tirando screenshots em `file:///home/user/normatiza-o-360/index.html` e lendo o PNG. Dá pra ativar as animações de reveal no screenshot com:
`document.querySelectorAll('[data-reveal]').forEach(e=>e.classList.add('is-visible'))`.
Larguras de teste: **desktop 1440** e **mobile 390** (deviceScaleFactor 2).

## 3. Design system (tokens em `styles.css :root`)
- **Fundo padrão:** navy escuro (`--navy-900: #00011d`). A página é majoritariamente **dark**. Seções **claras** (paper): **Alternativas, Entregas, Instrumentos**.
- **Dourado (degradê oficial):** `--gold-grad: linear-gradient(90deg,#ce9e47 0%,#f6e4bc 100%)`, `--gold-1: #ce9e47`. **Não usar amarelo puro** (`#f6cb49` foi substituído — o cliente quer "dourado, não amarelo").
- **Fontes:** Inter (texto) + Cormorant Garamond (`--ff-serif`, usada em detalhes/aspas).
- Botão principal: `.btn-gold` (fundo degradê, texto escuro). Botão do fechamento: `.btn-blue`.

## 4. Regras de design que NÃO podem falhar
Estas vieram de orientação direta do cliente/designer. Respeitar sempre:

1. **Regra de diagramação (órfã):** nunca deixar **palavra sozinha na última linha**, manter linhas equilibradas e **nunca hifenizar**. Implementado com `text-wrap: balance` (títulos/leads/pills curtas), `text-wrap: pretty` (parágrafos) e `hyphens: none`. Ao criar texto novo, conferir no responsivo.
2. **Sem "cara de IA":** **não** usar `letter-spacing` em rótulos caps (foi removido — é "característica de design de IA"). Pode manter CAPS, mas sem tracking.
3. **Eyebrows (sobretítulos) em pill:** `.eyebrow` (pill com borda sutil + texto caps, sem tracking). Variante `.eyebrow--light` para seções claras. **Alinhamento acompanha a seção** (`display:inline-flex`, segue o `text-align` do container): centralizado nas seções centradas, à esquerda nas alinhadas à esquerda.
4. **Imagens:** cada seção com foto tem a imagem definida; preferir `object-fit: cover` com `object-position` pensado no assunto. As fotos de banco ficam **locais** em `assets/bank-*.jpg` (não referenciar URL externa — quebra).

## 5. Seções (ordem no `index.html`)
1. **Hero** — foto dos sócios (desktop: `assets/hero-socios.webp` center 35%; mobile: `assets/hero-socios-mobile.webp` vertical, top center). Eyebrow = slogan "A Câmara organizada por dentro". No mobile o CTA aparece acima da dobra (selos ocultos).
2. **Problema** — "Normas de 30 anos atrás…"
3. **Alternativas** (claro) — headline sticky + cards com recorte de círculo (mask) + **marca d'água de fundo** (`assets/alt-bg.webp`, cover/bottom center).
4. **Método** (escuro) — 3 cards com imagem de fundo (`bank-*`). Eyebrow = "Uma metodologia única no país…". ⚠️ card 01 ainda usa a foto de **tribunal** (a trocar por plenário/comissão).
5. **Como funciona** — timeline das 6 fases com **cronograma `.prog` no topo** (sticky, segmentado Lei Orgânica/Regimento/Código de Ética/Consolidação, barra que mede meses vencidos, marcador "Fase · mês"). Lógica em `script.js` seção 8 (usa `data-mes` dos `.cf-item`).
6. **A Reunião** — mockup **MacBook (desktop) / iPad (mobile)** com zoom "entrar na tela" no scroll (seção 9 do JS). Texto dentro da tela + foto de videoconferência (`bank-teleconference.jpg`, object-position center 76% / mobile center bottom).
7. **Entregas** (claro) — cards com imagem dentro, ícones de check.
8. **Prazo e mandato** — bloco com texto à esquerda + mockup "Mês 4" à direita + CTA. Fundo = `assets/mandato-bg.webp` (colunas).
9. **Quem faz** (escuro) — sócios (Adailton, Lívia) com fotos + card "Rede de parceiros" com **rede animada** (SVG/CSS).
10. **Prova social — depoimentos de Câmaras** (`#prova`) — 3 cards reais (Quatá, Minduri, Vereador), autoria no rodapé. Tem brilho dourado de fundo + sombra nos cards.
11. **Prova social — avaliações do Google** (`#depoimentos-google`) — nota 5,0 + carrossel de 6 reviews (com "G" e estrelas). *(O carrossel do `script.js` é genérico: roda em qualquer `.carousel` com `.car-prev/.car-next/.carousel-dots`.)*
12. **Instrumentos** (claro) — contratação avulsa, cards com ícones.
13. **Dúvidas** — FAQ acordeão.
14. **Fechamento** — CTA final em fundo dourado, botão azul.
15. **Rodapé** — logo oficial (`assets/liz-gomes-logo.png`), contato, ícones Instagram/WhatsApp, link Política de Privacidade.

Botão flutuante de WhatsApp fixo. WhatsApp: **(35) 3341-4878** (número `553533414878` no `script.js`; links montados via `data-wa`).

## 6. Deploy e Git
- **Branch de trabalho: `main`.** Commitar e dar push normalmente.
- **Deploy: Vercel**, puxando do GitHub. A conexão da Vercel **nesta sessão é só leitura** (não dá pra criar deploy por aqui) — o import/deploy é feito pelo usuário no painel da Vercel (Root Directory `.`, Framework "Other", sem build). A cada push na `main` ela reconstrói.
- **Preview (artifact):** há um artifact no claude.ai espelhando a página (atualizado via ferramenta Artifact). O CSP do artifact bloqueia imagens/scripts externos, então o preview fiel é o **deploy**.
- **Rede da sandbox:** `img.magnific.com` está liberado no ambiente (pra baixar/prever fotos do banco). Pixel da Meta e Google carregam só no deploy.
- Atribuição de commits: terminar a mensagem com as linhas `Co-Authored-By`/`Claude-Session` conforme o system-reminder da sessão.

## 7. Estado atual / pendências
**Feito:** página completa, degradê dourado novo, eyebrows, cronograma, depoimentos (prints + Google), OG image, Pixel da Meta (id `1498749987380007`), Política de Privacidade, fotos do banco locais, logo oficial, mobile ajustado.

**Pendente (depende de material/decisão do cliente):**
- **Fotos "seção 6" (Entregas)** e **foto do tribunal** (Método card 01 → plenário/comissão) — aguardando imagens.
- **Fotos do método "360º"** — aguardando direção.
- **Google Analytics (GA4)** — falta o ID (só o Pixel da Meta foi instalado).
- **OG image com URL absoluta** — falta o **domínio final** (hoje `og:image` é caminho relativo).
- **Licença das fotos do banco** (Freepik/Magnific) — confirmar se exige crédito.
- **3º depoimento** (hoje "Vereador · Câmara Municipal") — falta nome/cidade real.
- **Cronograma substituir o "Mês 4"** no bloco de mandato — decisão do cliente (o cronograma já existe em "Como funciona").
- **Portfólio** — seção cogitada; aguardando definição de conteúdo.

## 8. Processo de trabalho
- Trabalhar em passos pequenos e **validar visualmente** (screenshot) antes de concluir.
- Copys são sensíveis: só alterar texto a pedido, e manter a regra da palavra órfã.
- Ao mexer em imagem de fundo/enquadramento, conferir desktop **e** mobile.
- Após cada ajuste: commit + push na `main` e, quando fizer sentido, atualizar o artifact de preview.
