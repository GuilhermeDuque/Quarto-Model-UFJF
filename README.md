# Quarto Model UFJF

Modelo Quarto para monografias, dissertações e teses da **Universidade
Federal de Juiz de Fora (UFJF)**, formatado de acordo com o **Manual de
normalização para apresentação de trabalhos acadêmicos** do Centro de
Difusão do Conhecimento (CDC/UFJF), edição de 22/11/2023, amparado pela
Resolução 16/2016 do Conselho Setorial de Pós-Graduação e Pesquisa (CSPP).

Este projeto é uma adaptação da extensão
[`iesp-uerj`](https://github.com/felipelmc/Quarto-Model-IESP) de Felipe
Lamarca, que por sua vez porta para Quarto a classe LaTeX `repUERJ` de
[Mateus Pestana](https://github.com/mateuspestana/modelo_latex_iespuerj)
(originalmente do Prof. Luís Fernando de Oliveira, IF/UERJ). A engrenagem
de baixo nível (classe `.cls`, macros de elementos pré-textuais, patches de
compatibilidade com o Pandoc) foi reaproveitada; a capa, a folha de rosto,
a folha de aprovação, margens, espaçamento, fontes, legendas e citações
foram reescritas para seguir as regras específicas da UFJF.

> **Aviso:** este não é um material oficial da UFJF/Biblioteca/CDC. Confira
> sempre a versão vigente do manual e, principalmente, gere a **ficha
> catalográfica oficial** em <http://www.ufjf.br/biblioteca> antes da
> entrega final — este modelo apenas reserva a página.


## Como citar

Caso venha a utilizar, favor citar  (DOI: [10.5281/zenodo.21282511](https://zenodo.org/records/21282511)):

```bibtex
@software{duque2026quarto,
  author    = {Duque, Guilherme de Abreu},
  title     = {Quarto Template for {UFJF} Dissertations and Theses},
  year      = {2026},
  publisher = {Zenodo},
  version   = {v1.0.0},
  doi       = {10.5281/zenodo.21282511},
  url       = {https://doi.org/10.5281/zenodo.21282511}
}
```

## Requisitos

- [Quarto](https://quarto.org/) ≥ 1.4
- Distribuição LaTeX com `pdflatex` (TeX Live ou MiKTeX) e os pacotes
  padrão de um `texlive-full`/`scheme-full` (a classe usa `mathptmx`,
  `geometry`, `caption`, `enumitem`, `hyperref`, `pdfpages`, entre outros)

## Uso

1. Copie a pasta `_extensions/ufjf` para dentro do seu projeto Quarto (ou
   instale via `quarto add`, se você publicar este repositório no GitHub:
   `quarto add <usuario>/<repositorio>`).
2. Edite o YAML no topo de `main.qmd` com os dados do seu trabalho.
3. Escreva o texto em Markdown normalmente — títulos `#`/`##`/`###`/`####`/
   `#####` mapeiam para seção primária → quinária (ver seção 2.5 do
   manual).
4. Renderize:

   ```bash
   quarto render main.qmd
   ```

## Estrutura do repositório

```
.
├── _extensions/ufjf/
│   ├── _extension.yml     # registra o formato ufjf-pdf no Quarto
│   ├── template.tex       # template Pandoc: monta capa, pré-textuais, corpo, pós-textuais
│   ├── ufjf.cls            # classe LaTeX: margens, espaçamento, fontes, numeração, legendas
│   ├── ufjfformat.sty       # comandos de dados (autor, orientador, banca...) e elementos pré-textuais
│   └── abnt.csl            # estilo de citação ABNT NBR 6023:2018 / 10520:2023 (citeproc)
├── _quarto.yml
├── main.qmd                # exemplo de trabalho, com todos os campos do YAML comentados
└── bibliography.bib
```

## Campos do YAML (`main.qmd`)

| Campo | Obrigatório | Descrição |
|---|---|---|
| `university` | sim | Nome da instituição (capa, item a) |
| `faculty` | sim | Faculdade/unidade acadêmica (capa, item b) |
| `program` | sim | Curso ou programa (capa, item c; também usado na natureza do trabalho) |
| `author-first`, `author-last`, `author-abbrev` | sim | Nome do autor e abreviação (usada em metadados do PDF) |
| `title`, `title-en` | sim | Título em português e em inglês |
| `subtitle` | não | Subtítulo, precedido de `:` na capa/folha de rosto |
| `degree` | sim | `Mestre`, `Doutor`, `Bacharel`, `Licenciado` (qualquer outro valor gera "Graduado em `program`") |
| `concentration-area` | não | Área de concentração, se o programa exigir |
| `natureza` | não | Sobrescreve o texto padrão da natureza do trabalho (útil para faculdades com fraseado próprio — ver seção 3.2 do manual) |
| `city`, `day`, `month`, `year` | sim | Local e data de entrega |
| `advisor` (`title`, `first`, `last`, `institution`) | sim | Orientador(a) |
| `co-advisor` | não | Coorientador(a), mesma estrutura de `advisor` |
| `banca` (lista de `name`, `institution`) | não | Demais membros da banca (o(a) orientador(a) é impresso automaticamente com o sufixo "– Orientador") |
| `kw-pt-1..4`, `kw-en-1..4` | sim | Palavras-chave (até 4 por idioma; minúsculas, sem ponto — pontuação final é automática) |
| `hide-ficha`, `hide-banca`, `hide-dedicatoria`, `hide-agradecimentos` | não | Oculta elementos pré-textuais sem dados reais ainda |
| `ficha-pdf` | não | Caminho para o PDF da ficha catalográfica oficial (gerada pela Biblioteca) |
| `dedicatoria`, `agradecimentos`, `epigrafe` | não (mas ver manual) | Texto livre desses elementos opcionais |
| `abstract`, `resumo` | sim | Ambos são obrigatórios pelo manual (seções 3.8 e 3.9), independentemente do idioma do corpo do texto |
| `bibliography` | sim | Arquivo `.bib` |
| `lang-en: true` | não | Corpo do texto em inglês. Capa, folha de rosto, folha de aprovação e ficha catalográfica continuam em português |

## O que foi implementado conforme o manual

- **Margens:** esquerda/superior 3 cm, direita/inferior 2 cm (seção 2.3), documento `oneside` (entrega apenas em arquivo digital, seção 2.3).
- **Fonte:** Times New Roman (`font=times`, padrão) ou Arial (`font=arial`), tamanho 12 no corpo; citações >3 linhas, notas de rodapé, paginação, fontes e legendas de ilustrações/tabelas em um ponto menor (seção 2.1).
- **Espaçamento:** 1,5 no corpo do texto; espaço simples em citações longas, notas de rodapé, natureza do trabalho, referências e legendas (seção 2.2).
- **Paginação:** numeração no canto superior direito, contada a partir da folha de rosto mas só exibida a partir da Introdução; capa e ficha catalográfica não contam (seção 2.4).
- **Numeração progressiva:** até a seção quinária (`#####` no Markdown), sem pontuação entre indicativo e título, seções primárias sempre em folha nova (seção 2.5).
- **Estrutura pré-textual completa, na ordem do manual** (seção 1.1): capa (sem imagens, seção 3.1) → folha de rosto (seção 3.2) → ficha catalográfica (seção 3.3, placeholder) → folha de aprovação sem linha de assinatura (seção 3.4) → dedicatória/agradecimentos/epígrafe (seções 3.5–3.7) → resumo e abstract, ambos obrigatórios (seções 3.8–3.9) → listas (seções 3.10–3.13) → sumário (seção 3.14).
- **Citações e referências:** CSL ABNT (NBR 6023:2018 + NBR 10520:2023) via citeproc do Quarto — não usa `abntex2cite`/BibTeX. Blocos de citação Markdown (`>`) já saem formatados com recuo de 4 cm, espaço simples e fonte um ponto menor (seção 4.2.1).

## Limitações conhecidas / a revisar

- A ficha catalográfica **precisa** ser gerada oficialmente pela Biblioteca (`ficha-pdf`); o modelo só reserva a página.
- O manual também aceita referências em formato APA e Vancouver (seção 5.1) — apenas o estilo ABNT (padrão da instituição) está implementado no `abnt.csl`.
- "Tabelas não apresentam margens laterais" (seção 3.11, item c) não é imposto automaticamente; ajuste a largura das tabelas manualmente se necessário.
- Lombada (opcional, NBR 12225) não foi implementada.
- Teste sempre a compilação completa antes da entrega — regras de diagramação fina (quebras de página, órfãs/viúvas) podem exigir ajustes manuais como em qualquer documento LaTeX longo.

## Créditos e licença

- Modelo LaTeX original `repUERJ`: Prof. Luís Fernando de Oliveira (IF/UERJ) e [Mateus Pestana](https://github.com/mateuspestana/modelo_latex_iespuerj).
- Port para Quarto (`iesp-uerj`): [Felipe Lamarca](https://github.com/felipelmc/Quarto-Model-IESP).
- Adaptação para as regras da UFJF (`ufjf`): Guilherme de Abreu Duque, com apoio do [Claude Code](https://claude.com/claude-code) (Anthropic) na engenharia da classe LaTeX e do template Quarto.


Co-Authored-By: Claude <noreply@anthropic.com>
