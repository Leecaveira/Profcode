# Profcode

Site de exemplo do **Prof Ajax**, feito em aula com HTML e CSS básico.

## Páginas

- `index.html` — home com as linguagens apresentadas no curso
- `aulas.html` — vídeos de introdução a Python, Java, C# e R
- `musicas.html` — seção de músicas (espaço reservado para áudios)
- `planos.html` — tabela de planos e preços
- `contato.html` — formulário de contato

## Como abrir

Não precisa instalar nada: abra `index.html` no navegador. (O site é estático; não há servidor nem build.)

## Estrutura

```
Profcode/
├── index.html
├── aulas.html
├── musicas.html
├── planos.html
├── contato.html
├── style.css
└── Img/
    └── topo.png
```

## Revisão de 20-12-2026

- CSS compartilhado (`style.css`) no lugar de páginas sem estilo.
- Título e descrição próprios em cada página (antes todas eram "Principal ajax").
- Navegação com `aria-current` e `aria-label` (acessível).
- Vídeos da página de aulas responsivos (16:9), com `title` descritivo.
- Corrigidos `src=""` vazios (imagens da home e áudios) e um `<P>` inválido.
- Texto revisado: "Limited funcionalidades" → "Funcionalidades limitadas", "Musica" → "Música".
- Tabela de planos estilizada por CSS em vez de `border="1"`.

## Autor

Prof Ajax.
