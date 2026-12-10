# CLAUDE.md — D2 Meta Semanal

Site de Dota 2 em um único arquivo (`index.html`), publicado no GitHub Pages:
https://fullzera123456789-byte.github.io/index.html/

## Regras fixas do dono do site

- **Sempre colocar foto.** Toda atualização que adicionar herói ou item novo tem que incluir a imagem dele. Nunca deixar só as iniciais.
  - Heróis: `https://cdn.cloudflare.steamstatic.com/apps/dota2/images/dota_react/heroes/<slug>.png`
  - Itens: `https://cdn.cloudflare.steamstatic.com/apps/dota2/images/dota_react/items/<slug>.png`
  - Converter para WebP (heróis 192x108) e embutir em base64 no objeto `IMGS` (`IMGS.h[slug]` para heróis, `IMGS.i[slug]` para itens).
- **Não mudar as chaves do localStorage** (prefixo `d2m_`).
- **Itens situacionais de suporte (pos 4/5):** nada de item caro de core (BKB, Manta, Skadi etc., ver `SUP_BAN`). Usar escapes e utilidade baratos e as respostas por herói em `SUP_VS`.
- Depois de mudar: testar a página sem erros no console, fazer commit e `git push` direto na `main`.

## Onde fica cada coisa no index.html

- `IMGS`: imagens embutidas (`h` = heróis, `i` = itens).
- `DATA_INLINE`: meta do D2PT (`positions`) e builds por herói (`heroItems`).
- Lista `H`: `Nome|slug|Função` (HC, Mid, Off, Suporte).
- `IT`: nomes dos itens. `BASE`: builds padrão por função.
- `EP`, `CR`, `SUP_BAN`, `SUP_VS` e `counterFor()`: itens situacionais contra os inimigos marcados.

## Rotina: "atualiza as builds"

1. `curl https://api.opendota.com/api/heroes` (lista de heróis com id) e `.../api/constants/items` (nomes, fotos e componentes dos itens).
2. Para cada herói: `.../api/heroes/<id>/itemPopularity`, com pelo menos 1 s entre as requisições.
3. Montar `heroItems[slug]`: Inicial = top 6 de `start_game_items`; Início/Core/Final = top 3/4/4 itens prontos de `early/mid/late_game_items`, sem consumíveis, receitas e componentes de outro item da mesma build.
4. Item novo: colocar o nome em `IT` e a foto em `IMGS.i` (regra de sempre colocar foto).
5. O Dota2ProTracker bloqueia acesso automático (Cloudflare e robots.txt). Não tentar contornar; usar só o que aparece em buscas na web.
