# leonardodebs.github.io

Site de usuario do GitHub Pages, servido na **raiz** do endereco `https://leonardodebs.github.io/`.

## Por que este repositorio existe

O nome do repositorio define o endereco. Um repositorio chamado exatamente
`<usuario>.github.io` e servido na raiz; qualquer outro nome vira uma subpasta.

Antes dele, a raiz devolvia a pagina de erro "There isn't a GitHub Pages site here",
o que acontecia sempre que um link salvo perdia o caminho do projeto.

## O que ele resolve

1. **`robots.txt` da origem.** Rastreadores so leem `https://leonardodebs.github.io/robots.txt`.
   Um `robots.txt` dentro de uma subpasta e ignorado. Este repositorio e o unico lugar
   onde esse arquivo tem efeito.
2. **Pagina de entrada.** A raiz deixa de ser um 404 e passa a listar os projetos publicados.

## Atencao ao editar o robots.txt

O arquivo vale para **todos** os sites publicados neste endereco:

- `/tech-insights-blog/`
- `/homelab-infrastructure-server/`
- `/gcp-vertex-ai/`

Um `Disallow` escrito aqui atinge os tres de uma vez. Nunca adicione um sem ter certeza disso.

## Estrutura

```
index.html    pagina de entrada
styles.css    estilos (sem dependencia externa)
robots.txt    regras de rastreamento da origem inteira
```

Sem build e sem dependencias. O GitHub Pages serve os arquivos como estao.
