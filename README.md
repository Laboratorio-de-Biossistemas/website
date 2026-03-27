# Laboratório de Biossistemas — IF-USP

Site de divulgação científica do Laboratório de Biossistemas do Instituto de Física da Universidade de São Paulo.

## Sobre

Site estático hospedado no GitHub Pages. Desenvolvido em HTML/CSS/JS puro (sem frameworks).

## Estrutura

```
SiteBiossistemas/
├── index.html          # Página principal (single-page)
├── css/
│   └── style.css       # Estilos completos
├── js/
│   └── main.js         # Interações (navbar, scroll, animações)
├── banner1.png         # Banner alternativo
├── banner2.png         # Banner principal (hero)
└── README.md
```

## Seções do site

- **Sobre** — Apresentação do laboratório e linhas de atuação
- **Pesquisa** — Linhas de pesquisa ativas
- **Publicações** — Artigos recentes com links DOI
- **Artigos em Destaque** — Journal Club / divulgação científica
- **Notícias** — Eventos, publicações e novidades do lab
- **Oportunidades** — IC, mestrado, doutorado e pós-doc
- **Equipe** — Membros do laboratório
- **Contato** — Formulário (mailto) e informações de contato

## Hospedagem no GitHub Pages

1. Crie um repositório no GitHub (ex: `lab-biossistemas` ou `username.github.io`)
2. Faça upload de todos os arquivos desta pasta
3. Em **Settings → Pages**, selecione o branch `main` e pasta `/root`
4. O site estará disponível em `https://username.github.io/repositorio`

## Personalização

Antes de publicar, edite em `index.html`:

- `[Nome do pesquisador]` — nome do pós-doutorando
- Links do Lattes, Google Scholar e ORCID da equipe
- E-mail de contato (`biossistemas@if.usp.br`)
- Número da sala no endereço
- Links das redes sociais do laboratório
- URL do Google Scholar do grupo

## Dependências externas (CDN)

- **Google Fonts** — Inter (sans-serif)
- **Font Awesome 6.5** — ícones

Ambas carregadas via CDN; funcionam offline se os arquivos forem baixados localmente.

---

*Laboratório de Biossistemas — Instituto de Física — USP*
