# Estruturas de Dados: uma abordagem prática em C

Livro didático da disciplina de Estruturas de Dados, escrito em Markdown e publicado como site com [MkDocs](https://www.mkdocs.org/) e o tema Material. Faz parte da coleção de livros do LambdaGeo (UFMA).

**Leia online:** https://lambdageo-edu.github.io/book-estrutura-de-dados/

## O que cobre

- **Parte I — Fundamentos e estruturas lineares:** pilhas (vetores, structs e ponteiros, alocação dinâmica), listas estáticas e encadeadas como TAD, filas.
- **Parte II — Estruturas hierárquicas e buscas:** recursão e busca, árvores binárias, árvores binárias de busca e árvores AVL.
- **Parte III — Desempenho e ordenação:** algoritmos de ordenação básicos e avançados (incluindo Heap Sort) e análise experimental de complexidade.
- **Apêndices:** listas de exercícios, um laboratório de REPL baseado em pilha e um trabalho prático de ordenação. Os slides em PDF estão em `docs/slides/`.

Pré-requisito sugerido no próprio livro: o material [C para Programadores Python e VisuAlg](https://lambdageo.github.io/introducao-c/).

## Como gerar o site localmente

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve      # abre em http://127.0.0.1:8000
mkdocs build      # gera o site estático em site/
```

## Publicação

O workflow `.github/workflows/deploy.yml` roda `mkdocs gh-deploy` a cada push na `main` e publica na branch `gh-pages`. Em pull requests ele só valida o build.

## Estrutura

```
docs/
├── index.md         # prefácio e sumário
├── aulas/           # capítulos
├── exercicios/      # apêndice A
├── laboratorios/    # apêndice B
└── slides/          # PDFs das aulas
mkdocs.yml           # navegação e tema
```

## Autor

Sérgio Souza Costa — LambdaGeo / UFMA.

## Licença

O texto segue a [CC BY-NC-SA 4.0](LICENSE). O código dos exemplos segue a licença MIT ([LICENSE-CODIGO](LICENSE-CODIGO)).
