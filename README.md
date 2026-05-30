# Prod Teezy on the Track - Blog

Blog sobre produção de música e beats, construído com Jekyll e hospedado no GitHub Pages.

## Como usar

### Adicionar um novo post

Crie um arquivo em `_posts/` com o formato:
```
YYYY-MM-DD-titulo-do-post.md
```

Exemplo:
```markdown
---
layout: post
title: "Título do Post"
date: 2026-05-30
categories: [categoria]
---

Conteúdo do seu post aqui...
```

### Visualizar localmente

```bash
bundle install
bundle exec jekyll serve
```

Depois acesse: `http://localhost:4000`

## Ativar GitHub Pages

1. Vá para **Settings** do repositório
2. Desça até **Pages**
3. Em "Source", selecione **main** branch
4. Salve

Seu blog estará em: `https://albertosaute70-star.github.io/prod-teezy-beat`

## Tema

Estou usando o tema **minima** (padrão do Jekyll). Você pode customizar em `_config.yml`.