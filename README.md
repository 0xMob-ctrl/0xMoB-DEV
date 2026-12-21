# 0xMob DEV — Website oficial

Website pessoal de serviços: criação de sites, landing pages, catálogos e cardápios digitais para negócios em Moçambique.

## Estrutura

- `index.html` — página única (Hero, Sobre, Planos, Serviços, Projetos, Contacto)
- `styles.css` — estilos (variáveis em `:root`)
- `img/` — imagens, ícones SVG e `favicon.png`
- `robots.txt`, `sitemap.xml` — indexação no Google

## Publicado em

https://0xmob-ctrl.github.io/0xMoB-DEV/

## Alterar os preços

No `index.html`, procurar por `<section id="plano">`. Cada pacote tem o preço num `<h4>`:

| Pacote | Preço actual |
|---|---|
| Cardápio digital | 4.500 MT |
| Website Empresarial | 9.500 MT |
| Landing page | 7.500 MT |
| Catálogo digital | 6.000 MT |

Manutenção mensal: 1.500 MT/mês (em `.plano-nota`).

## Alterar o WhatsApp

Substituir `258861632777` em todos os links `wa.me` (buscar por `wa.me`).

## Antes de publicar alterações

1. Verificar que todos os links `href` abrem a algum lado
2. Verificar que o texto não tem erros (efeito imediato na credibilidade)
3. Actualizar `lastmod` no `sitemap.xml`
