# Padrão de serviços da plataforma

Guia da **SETDIG — Secretaria-Executiva de Transformação Digital** (SGD) com o que todo serviço precisa ter para
entrar na Plataforma de Governo Digital de MS. É para quem desenvolve no **X-Forms** e no **Orquestrador**.

Publicado em <https://fabioramos-02.github.io/padrao-servicos-plataforma/>. A página visual da governança está em
`docs/apresentacao/index.html`.

## Como rodar

```bash
pip install -r requirements.txt
python -m mkdocs serve -a 127.0.0.1:8001
python -m mkdocs build --strict   # antes de publicar
```

O push no `master` publica pelo GitHub Actions (`.github/workflows/gh-pages.yml`).

## Apresentações

"Apresentação" aqui é sempre **reveal.js** (slides em HTML), nunca .pptx.

- Mora em `docs/apresentacao/<tema>/index.html`, ao lado do tema (ex.: `governanca/`, `liberacao/`).
- Copia o kit da `governanca/index.html`: reveal.js 5.1.0 do cdnjs, tokens do Design System MS (`--ds-*`), fonte
  Avenir de `docs/assets/fonts/`, faixa, cartões e slide final "O pedido". Tamanho 1280×760.
- Linka em dois lugares: no `nav` do `mkdocs.yml` ("<Tema> em slides", URL absoluta) e num `!!! tip "Quer ver em
  slides?"` no topo da página do tema.
- A página do guia é a fonte; os slides resumem. Mudou a regra na página, atualize os slides.

## O que não entra no guia

O guia é público e fala com o órgão. Situação interna dos módulos, lacunas com responsável e planos de automação ficam
no vault da SGD e nos repositórios internos, nunca aqui nem nos slides.

O padrão de formulário mora no [estudo-formularios](https://github.com/fabioramos-02/estudo-formularios). Aqui ele só é apontado.
