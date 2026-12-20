# Aplicação de Métodos de Amostragem

Projeto prático da disciplina **Amostragem 1** do curso de Bacharelado em Estatística da **Universidade Federal da Paraíba (UFPB)**, desenvolvido em R.

O projeto aplica diferentes planos amostrais e tipos de estimadores a uma população de 3 000 domicílios, compara os resultados em uma única amostra e por simulação de Monte Carlo, e encerra com uma recomendação técnica para a escolha do levantamento amostral.

- **Autores:** Matheus Diogo Rocha da Silva e Matheus Pereira Costa
- **Docente:** Hemílio Fernandes Campos Coêlho

## Objetivo

Estimar a despesa mensal com alimentação dos domicílios de uma área urbana, comparando a precisão de cada combinação de plano amostral e estimador em relação à amostragem aleatória simples (AAS) de mesmo tamanho. O tamanho amostral planejado é de 300 domicílios.

## Base de dados

A população é conhecida (fins didáticos) e está no arquivo `PopulaçãoProjeto.csv`, com 3 000 linhas e as variáveis:

| Variável  | Tipo      | Descrição                                                        |
|-----------|-----------|------------------------------------------------------------------|
| `id`      | Texto     | Identificador único do domicílio no cadastro                     |
| `y`       | Numérico  | Despesa mensal com alimentação do ano atual (R$), variável de interesse |
| `x`       | Numérico  | Despesa mensal com alimentação do ano anterior (R$), variável auxiliar |
| `tam`     | Inteiro   | Número de moradores, medida de tamanho para a PPT                |
| `estrato` | Texto     | Faixa de renda domiciliar mensal per capita (R$)                 |
| `congl`   | Texto     | Quadra em que o domicílio se localiza                            |

## Planos amostrais e estimadores

| Plano amostral                              | Estimador                    |
|---------------------------------------------|------------------------------|
| Amostragem aleatória simples (AAS)          | Expansão (HT), razão, regressão |
| Amostragem sistemática (AS), com e sem ordenação por `x` | HT, variância por diferenças sucessivas |
| Amostragem de Bernoulli (BE)                | Horvitz--Thompson (HT)       |
| Amostragem com probabilidade proporcional ao tamanho (PPT) com reposição | Hansen--Hurwitz (HH) |
| Amostragem estratificada (AE), alocações igual, proporcional e de Neyman | HT |
| Amostragem por conglomerados em um estágio  | Razão baseado no tamanho dos conglomerados |

## Conteúdo do notebook

O arquivo `ImplementaçãoComputacional.ipynb` reúne todo o código, na seguinte ordem:

1. Importação das bibliotecas e da base de dados, fixação da semente e dos tamanhos populacional e amostral.
2. Caracterização da população: parâmetros de referência e relações entre `y`, `x` e `tam`.
3. AAS e AS (ordem original e ordenada por `x`).
4. Amostragem de Bernoulli e PPT com reposição, incluindo o efeito do plano amostral (EPA) estimado.
5. Estimadores de razão e de regressão sob AAS, comparação com o estimador de expansão e verificação da condição populacional para o estimador de razão.
6. Estudo de simulação de Monte Carlo (10 000 repetições por combinação de plano e estimador), com viés, variância, EQM, erro de Monte Carlo e cobertura dos ICs de 95%, além da distribuição exata da AS.
7. Planejamento da amostra estratificada: medidas por estrato, decomposição da variância e alocações igual, proporcional e de Neyman.
8. Seleção e análise das amostras estratificadas.
9. Amostragem por conglomerados em um estágio.
10. Síntese dos resultados e gráfico comparativo das estimativas e intervalos de confiança.

## Como reproduzir

### Requisitos

- [R](https://www.r-project.org/)
- Pacotes `TeachingSampling` e `dplyr`
- Para executar o notebook: [Jupyter](https://jupyter.org/) com o kernel R ([IRkernel](https://irkernel.github.io/)), ou outro ambiente que execute notebooks com R

### Instalação dos pacotes

```r
install.packages(c("TeachingSampling", "dplyr"))
```

### Execução

1. Clone o repositório:

   ```bash
   git clone https://github.com/matheus-diogo/aplicacao-metodos-amostragem.git
   cd aplicacao-metodos-amostragem
   ```

2. Mantenha o arquivo `PopulaçãoProjeto.csv` na mesma pasta do notebook, pois ele é lido com caminho relativo.
3. Abra `ImplementaçãoComputacional.ipynb` e execute as células em ordem, de cima para baixo.

### Reprodutibilidade

A semente aleatória é fixada no início do notebook:

```r
set.seed(202553574)
```

Como as seleções e a simulação consomem números aleatórios em sequência, os resultados só são idênticos aos do relatório se as células forem executadas na ordem original e sem reexecuções parciais.

## Principais resultados

- Sob AAS, os estimadores de **razão** e de **regressão** superaram o estimador de expansão, com ganhos teóricos de eficiência de cerca de 133% e 226%, respectivamente.
- A **regressão** apresentou o menor EQM entre os estimadores sob AAS na simulação.
- A **BE** teve EPA muito superior a 1 (cerca de 6), ou seja, foi bem menos eficiente que a AAS.
- A **AE** com alocação de Neyman tende a ser um pouco mais precisa que a proporcional, e ambas melhoram a AAS.
- A **AC** em um estágio foi menos eficiente que a AAS de mesmo tamanho, mas tem a vantagem do menor custo de campo.
- **Recomendação técnica:** AAS associada ao estimador de regressão, usando a despesa do ano anterior como variável auxiliar.

Os resultados completos, com tabelas e discussão, estão no relatório do projeto.

## Estrutura do repositório

```
.
├── ImplementaçãoComputacional.ipynb   # código em R
├── PopulaçãoProjeto.csv               # base de dados da população
├── relatorio_amostragem.tex           # relatório em LaTeX
└── README.md
```

## Referências

- SILVA, P. L. N.; BIANCHINI, Z. M.; DIAS, A. J. *Amostragem: teoria e prática usando R*. Rio de Janeiro, 2021. Disponível em: <https://amostragemcomr.github.io/livro/>.
- GUTIÉRREZ, H. A. *TeachingSampling: selection of samples and parameter estimation in finite population*. R package, versão 4.1.1, 2020.
- WICKHAM, H. et al. *dplyr: a grammar of data manipulation*. R package, 2023.
- R CORE TEAM. *R: a language and environment for statistical computing*. Vienna: R Foundation for Statistical Computing, 2025.
