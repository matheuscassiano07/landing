<p align="center">
  <img src=".github/capa.svg" width="100%" alt="ZIRA AI: landing page para escritórios de arquitetura e engenharia" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-000000?style=for-the-badge&logo=html5&logoColor=white&labelColor=000000" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-000000?style=for-the-badge&logo=css3&logoColor=white&labelColor=000000" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-000000?style=for-the-badge&logo=javascript&logoColor=white&labelColor=000000" alt="JavaScript" />
</p>

## Sobre
Landing page estática para a ZIRA AI, proposta de plataforma para escritórios de arquitetura e engenharia organizarem atendimento, equipe, obras e prazos. A página é bilíngue (português e inglês), com visual escuro baseado no design system da Linear. É a primeira versão do projeto, que depois evoluiu no repositório `m2-scale-landing-page`.

## O que ele faz
- Página única com seções de problema, fluxo de trabalho, equipe e chamada para agendamento
- Alternância de idioma PT/EN (`assets/i18n.js`)
- Mockups de dispositivos com telas do produto
- Fundo animado em estilo chrome líquido e animações de texto e imagens
- Formulário de agendamento que guarda os leads no `localStorage` do navegador, com envio opcional para um webhook HTTPS
- Painel `admin.html` para ver os leads, protegido por um código no lado do cliente
- Página de blog (`blog.html`), `robots.txt` e `sitemap.xml`
- Cabeçalhos de segurança em `_headers` (CSP, X-Frame-Options, Permissions-Policy)

## Tecnologias
| Camada | Ferramentas |
|---|---|
| Front-end | HTML5, CSS puro, JavaScript sem framework |
| Tipografia | Inter Variable e JetBrains Mono (Google Fonts) |
| Verificação | `scripts/security-check.cjs` |

## Como rodar
Não há build. Sirva a pasta como site estático:

```bash
npx serve .
```

Para verificar a configuração de segurança: `node scripts/security-check.cjs`.

## Estrutura
```
index.html        página principal
admin.html        painel de leads
blog.html         blog
assets/           imagens, i18n, leads, animações, painel
design-system/    referência do design system usada no visual
DESIGN.md         tokens de design aplicados
SECURITY.md       decisões e limites de segurança
```

O painel `admin.html` usa um código que fica no JavaScript do cliente, então é só uma barreira de conveniência. O `SECURITY.md` do projeto explica esse limite.

## Decisões de design

As escolhas de layout, cores e textos da página estão registradas em [docs/decisoes-de-design.md](docs/decisoes-de-design.md).

---
<sub>Feito por <a href="https://github.com/matheuscassiano07">Matheus Cassiano</a> · <a href="https://linkedin.com/in/matheus-cassiano-">LinkedIn</a></sub>
