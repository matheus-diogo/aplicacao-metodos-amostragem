# Aplicação de métodos de amostragem

Projeto prático da disciplina **Amostragem 1** do curso de Bacharelado em Estatística da Universidade Federal da Paraíba (UFPB), sob a docência de Hemílio Fernandes Campos Coêlho.

**Autores:** Matheus Diogo Rocha da Silva e Matheus Pereira Costa.

## Sobre o projeto

O projeto aplica diferentes planos amostrais e tipos de estimadores a uma população de 3 000 domicílios de uma área urbana, com o objetivo de estimar a **despesa mensal com alimentação** (`y`) e comparar o desempenho de cada metodologia. A população é totalmente conhecida, o que permite avaliar as estimativas contra os valores verdadeiros.

O trabalho segue duas etapas, seguidas de uma síntese:

1. **Amostragem por seleção direta de elementos**, com uma amostra única e com simulação de Monte Carlo.
2. **Amostragem por agrupamentos** (estratos e conglomerados), comparada com a AAS de mesmo tamanho.
3. **Síntese e recomendação técnica** sobre a escolha do levantamento amostral.

### Planos amostrais

| Sigla | Plano |
|---|---|
| AAS | Amostragem aleatória simples |
| AS | Amostragem sistemática (ordem original e ordenada por `x`) |
| BE | Amostragem de Bernoulli |
| PPT | Amostragem com probabilidade proporcional ao tamanho (com reposição) |
| AE | Amostragem estratificada (alocações proporcional e de Neyman) |
| AC | Amostragem por conglomerados (um estágio simples, com discussão de dois estágios) |

### Estimadores

Expansão/Horvitz--Thompson (HT), Hansen--Hurwitz (HH), razão e regressão.

## Base de dados

A população-alvo tem 3 000 domicílios. As variáveis são:

| Variável | Descrição |
|---|---|
| `id` | Identificador único do domicílio no cadastro |
| `y` | Despesa mensal com alimentação do ano atual (R$), variável de interesse |
| `x` | Despesa mensal com alimentação do ano anterior (R$), variável auxiliar |
| `tam` | Número de moradores do domicílio, usado como medida de tamanho na PPT |
| `estrato` | Faixa de renda domiciliar mensal per capita (R$) |
| `congl` | Quadra em que o domicílio se localiza (180 conglomerados) |

## Principais resultados

O tamanho amostral planejado é de 300 domicílios em todos os planos. A simulação usa 10 000 repetições por combinação de plano e estimador.

- Sob AAS, o estimador de regressão teve o menor erro quadrático médio (287), seguido por razão (398) e expansão (936).
- A AS com cadastro ordenado por `x` teve EQM ainda menor (103), mas depende de um único início aleatório entre apenas 10 possíveis.
- A BE com estimador HT foi a menos eficiente (EPA empírico de cerca de 6,04).
- A AC em um estágio foi menos eficiente que a AAS, como esperado, mas tem vantagem operacional de campo.
- **Recomendação:** AAS com estimador de regressão, usando a despesa do ano anterior como variável auxiliar.

Os detalhes, tabelas e figuras estão no relatório.

## Reprodutibilidade

Os resultados são reproduzíveis com a semente aleatória:

```r
set.seed(202553574)
```

### Requisitos

- [R](https://www.R-project.org/)
- Pacotes R:
  - [`dplyr`](https://dplyr.tidyverse.org)
  - [`TeachingSampling`](https://CRAN.R-project.org/package=TeachingSampling)

```r
install.packages(c("dplyr", "TeachingSampling"))
```

## Compilação do relatório

O relatório é escrito em LaTeX (`.tex`) e usa os seguintes pacotes, entre outros: `babel` (brazilian), `abntex2cite`, `tikz`, `booktabs`, `titlesec` e `titletoc`. É necessária uma distribuição LaTeX completa (TeX Live ou MiKTeX).

Arquivos de imagem esperados na mesma pasta do `.tex`:

- `disp-y-x.png`
- `box-y-tam.png`
- `hist-razao-y-tam.png`
- `box-p-t.png`
- `box-as.png`
- `hist-Ni.png`
- `grafico-ic.png`
- `logo-ufpb.png` (opcional; se ausente, a capa é gerada sem o logo)

Para compilar:

```bash
pdflatex relatorio_corrigido.tex
pdflatex relatorio_corrigido.tex
```

A compilação deve ser feita duas vezes para que o sumário, a lista de tabelas, a lista de figuras e as referências cruzadas sejam resolvidos.

## Referências principais

- SILVA, P. L. N.; BIANCHINI, Z. M.; DIAS, A. J. **Amostragem: teoria e prática usando R**. Rio de Janeiro, 2021. Disponível em: <https://amostragemcomr.github.io/livro/>.
- IBGE. **Guia para divulgação de erros amostrais nas pesquisas por amostragem probabilística realizadas pelo IBGE**. Rio de Janeiro: IBGE, 2021.
- R CORE TEAM. **R: a language and environment for statistical computing**. Vienna: R Foundation for Statistical Computing, 2025.

A lista completa está na seção de referências do relatório.

## Repositório

<https://github.com/matheus-diogo/aplicacao-metodos-amostragem>
