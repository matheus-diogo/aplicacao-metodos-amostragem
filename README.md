# Aplicação de métodos de amostragem

Projeto prático da disciplina de **Amostragem 1**, do Bacharelado em Estatística da Universidade Federal da Paraíba (UFPB).

**Autores:** Matheus Diogo Rocha da Silva e Matheus Pereira Costa  
**Docente:** Hemílio Fernandes Campos Coêlho

## Sobre o projeto

O objetivo é aplicar e comparar diferentes planos amostrais e estimadores para estimar a **despesa mensal com alimentação** de uma população de 3000 domicílios. O tamanho amostral planejado é de 300 domicílios.

**Planos amostrais**

- Amostragem aleatória simples (AAS)
- Amostragem sistemática (AS)
- Amostragem de Bernoulli (BE)
- Amostragem com probabilidade proporcional ao tamanho (PPT)
- Amostragem estratificada (AE), com alocação proporcional e de Neyman
- Amostragem por conglomerados (AC) em um estágio

**Estimadores**

- Expansão / Horvitz–Thompson (HT)
- Hansen–Hurwitz (HH)
- Razão
- Regressão

O projeto inclui ainda uma simulação de Monte Carlo com 1000 repetições para cada combinação de plano (AAS, AS, BE e PPT) e estimador.

## Estrutura do repositório

| Arquivo | Conteúdo |
|---|---|
| `ImplementaçãoComputacional.ipynb` | Código em R com todas as análises |
| `PopulaçãoProjeto.csv` | Base de dados da população |
| `Relatório.pdf` | Relatório completo do projeto |

## Base de dados

| Variável | Descrição |
|---|---|
| `id` | Identificador do domicílio |
| `y` | Despesa mensal com alimentação (R$) no levantamento atual |
| `x` | Despesa mensal com alimentação (R$) no ano anterior |
| `tam` | Número de moradores |
| `estrato` | Faixa de renda domiciliar per capita |
| `congl` | Quadra do domicílio |

## Como reproduzir

### Requisitos

- [R](https://www.r-project.org/)
- Jupyter com o kernel [IRkernel](https://irkernel.github.io/)
- Pacotes `TeachingSampling` e `dplyr`

```r
install.packages(c("TeachingSampling", "dplyr", "IRkernel"))
IRkernel::installspec()
```

### Execução

1. Clone o repositório:

   ```bash
   git clone https://github.com/matheus-diogo/aplicacao-metodos-amostragem.git
   cd aplicacao-metodos-amostragem
   ```

2. Abra o arquivo `ImplementaçãoComputacional.ipynb` no Jupyter.
3. Mantenha o arquivo `PopulaçãoProjeto.csv` na mesma pasta do notebook.
4. Reinicie o kernel e execute todas as células em ordem (**Restart & Run All**).

A semente utilizada é `202553574`. Executar as células fora de ordem altera a sequência aleatória e, portanto, os resultados.

## Principais resultados

A média populacional verdadeira de `y` é **R$ 1.262,59**.

| Plano | Estimador | Estimativa (R$) | EP (R$) | CV (%) | EPA |
|---|---|---:|---:|---:|---:|
| AAS | Expansão | 1.338,57 | 31,77 | 2,37 | 1,0000 |
| AAS | Razão | 1.215,34 | 19,53 | 1,61 | — |
| AAS | Regressão | 1.251,18 | 15,95 | 1,27 | — |
| AS (ordem original) | Expansão | 1.209,92 | 29,48 | 2,44 | 0,8611 |
| AS (ordenada por x) | Expansão | 1.253,79 | 15,93 | 1,27 | 0,2513 |
| BE | HT | 1.255,05 | 75,07 | 5,98 | 5,5837 |
| PPT com reposição | HH | 1.224,18 | 24,92 | 2,04 | 0,6152 |
| AE (proporcional) | HT | 1.238,23 | 26,80 | 2,16 | 0,7116 |
| AE (Neyman) | HT | 1.317,28 | 26,76 | 2,03 | 0,7097 |
| AC (um estágio) | Razão | 1.266,69 | 55,37 | 4,37 | 3,0378 |

Os valores de EP, CV e EPA são estimados a partir de uma única amostra por plano. O EPA usa como referência a AAS com estimador de expansão.

## Conclusão

Para um próximo levantamento, a recomendação é a **AAS sem reposição com estimador de regressão**, usando a despesa do ano anterior como variável auxiliar. Essa combinação teve alta precisão (CV estimado de 1,27%) e um procedimento convencional de estimação da variância.
