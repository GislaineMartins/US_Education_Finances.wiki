# US Education Finances - Wiki

## Descrição do Projeto de Análise de Dados

## Título: Análise e Regressão de Dados

### Introdução
Este projeto foi desenvolvido com o objetivo de responder à pergunta: Como posso estimar a TOTALREV (Receita total) de um distrito escolar com base nas receitas federais (TFEDREV), estaduais (TSTREV) e locais (TLOCREV)? Utilizando um modelo de regressão. Os dados foram retirados da plataforma **Kaggle**, um repositório popular de datasets para análise de dados e aprendizado de máquina.

Variaveis presentes no dataset:  

- STATE = estado
- ENROLL = Associação de Outono
- NAME = nome da escola
- YRDATA = data por ano 
- TOTALREV = Receita total do ensino fundamental secundario
- TFEDREV = Receita total de fontes federais
- TSTREV = Receita total de fontes estaduais
- TLOCREV = Receita total de fontes locais
- TOTALEXP = DESPESAS TOTAIS DO ENSINO FUNDAMENTAL E SECUNDÁRIO
- TCURINST = Despesas totais atuais com instrução
- TCURSSVC = Despesas correntes totais para serviços de suporte
- TCURONON = Outras despesas correntes
- TCAPOUT = Despesa total de desembolso de capital

### Pergunta de Pesquisa
A pergunta que buscamos responder neste projeto é: Como posso estimar a TOTALREV (Receita total) de um distrito escolar com base nas receitas federais (TFEDREV), estaduais (TSTREV) e locais (TLOCREV)?

### Instalação de bibliotecas

Para fazer a instalação das bibliotecas foi necessário utilizar os seguintes comandos:

```bash
install.packages("ggplot2")
install.packages("dplyr")
install.packages("caTools")
install.packages("Metrics")
install.packages("caret")
install.packages('GGally')
install.packages("corrplot")
```

### Utilização das bibliotecas
```bash
library(ggplot2)
library(scales)
library(dplyr)
library(caTools) # biblioteca usada para dividir o conjunto de dados
library(Metrics) # biblioteca para calcular as metricas
library(caret) # biblioteca para calcular as predições
library(corrplot) # Para calcular matriz correlação
```

### Metodologia
**1) Coleta de Dados:**
Carregando os dados do arquivo do excel.

```bash
tabela = read.table("Student_performance_data.csv", sep = ";", dec = ",", header = TRUE)
```

**2) Análise Exploratória dos Dados (EDA):**
* Resumo estatisticos dos dados

```bash
summary(tabela)
```
![Resumo dos dados](https://github.com/GislaineMartins/Students-Performance/blob/master/img/img01.png)

* Visualização dos dados
![Visualização dados](https://github.com/GislaineMartins/Students-Performance/blob/master/img/histograma_variaveis.png)

Através do resumo estatístico é possível perceber que:
