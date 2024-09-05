# US Education Finances - Wiki

## Descrição do Projeto de Análise de Dados

## Título: Análise e Regressão de Dados

### Introdução
Este projeto foi desenvolvido com o objetivo de responder à pergunta: Como posso estimar a TOTALREV (Receita total) de um distrito escolar com base nas receitas federais (TFEDREV), estaduais (TSTREV) e locais (TLOCREV)? Utilizando um modelo de regressão linear. Os dados foram retirados da plataforma **Kaggle**, um repositório popular de datasets para análise de dados e aprendizado de máquina.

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

### 1) Carregar e preparar os dados:

**1.1) Importar os Dados:**
Carregando os dados do arquivo do excel.

```bash
dados <- read.csv("districts.csv")
```

**1.2) Verificar e tratar dados faltantes:**<br>
Para verificar e tratar os dados será necessário fazer uma análise exploratória dos dados, para isso vamos usar as funções: **head** e **summary**. A função head permite visualizar as informações dos primeiros registros dos dados. A função summary tem por objetivo fazer um resumo estatísticos dos dados. Para verificar os dados faltantes será usado a função **sum(is.na)** que retorna a quantidade de dados faltantes na base de dados. 

```bash
head(dados)
```
![Informações registros](https://github.com/GislaineMartins/US_Education_Finances/blob/main/img/head.png)

```bash
summary(dados)
```
![Resumo estatistico](https://github.com/GislaineMartins/US_Education_Finances/blob/main/img/summary.png)

```bash
sum(is.na(dados))
```
![Estrutura dos dados](https://github.com/GislaineMartins/US_Education_Finances/blob/main/img/valores_ausentes.png)

Como só vamos criar o modelo em baseado nas variáveis  TOTALREV, TFEDREV, TSTREV, TLOCREV que são as variáveis dependente e independentes, foi feito a verificação dos valores faltantes somente nas colunas que contém essas variáveis.

**1.3) Tipos de Dados:**<br>
Com a função str é possível analisar a estrutura dos dados para saber quais variaveis são inteiras e quais são caracteres.

```bash
str(dados)
```
![Estrutura dos dados](https://github.com/GislaineMartins/US_Education_Finances/blob/main/img/str.png)


**1.4) Padronização das variáveis dependentes e independentes:**<br>
Como os dados possuem valores muito extremos, foi necessário transformar os dados para que tenham média 0 e desvio padrão 1. Para isso, utilizou-se a função scale, para padronizar nos dados.

```bash
dados$TOTALREV <- scale(dados$TOTALREV)
dados$TFEDREV <- scale(dados$TFEDREV)
dados$TSTREV <- scale(dados$TSTREV)
dados$TLOCREV <- scale(dados$TLOCREV)
```
**1.5) Visualização dos dados com gráfico de histograma:**<br>

```bash
# Histograma das variáveis independentes
# Aplicando a transformação logaritima
dados$TFEDREV_log <- log(dados$TFEDREV + 1)

# Criando o histograma com a transformação logaritima
ggplot(dados, aes(x = TFEDREV_log)) +
  geom_histogram(binwidth = 0.1, fill = "red", color = "black") +
  labs(title = "Histograma de TFEDREV", x = "TFEDREV", y = "Frequência")

# Verifique a presença de outliers no log-transformado
boxplot(dados$TFEDREV_log, main="Boxplot de TFEDREV")


# Adicionando uma pequena constante para evitar log(0)
dados$TSTREV_log <- log(dados$TSTREV + 1)

ggplot(dados, aes(x = TSTREV_log)) +
  geom_histogram(binwidth = 0.1, fill = "green", color = "black") +
  labs(title = "Histograma de TSTREV", x = "TSTREV", y = "Frequência")

# Verifique a presença de outliers no log-transformado
boxplot(dados$TSTREV_log, main="Boxplot de TSTREV")

# Adicionando uma pequena constante para evitar log(0)
dados$TLOCREV_log <- log(dados$TLOCREV + 1)

ggplot(dados, aes(x = TLOCREV_log)) +
  geom_histogram(binwidth = 0.1, fill = "purple", color = "black") +
  labs(title = "Histograma de TLOCREV", x = "TLOCREV", y = "Frequência")
```

![Histograma variaveis](https://github.com/GislaineMartins/US_Education_Finances/blob/main/img/histograma_todas_variaveis.png)

**1.6) Visualização dos dados com gráfico de boxplot:**<br>

```bash
boxplot(dados$TOTALREV_log, main="Boxplot de TOTALREV")

boxplot(dados$TFEDREV_log, main="Boxplot de TFEDREV")

boxplot(dados$TSTREV_log, main="Boxplot de TSTREV")

boxplot(dados$TLOCREV_log, main="Boxplot de TLOCREV")
```
![Histograma variaveis](https://github.com/GislaineMartins/US_Education_Finances/blob/main/img/grafico_boxplot_todas_variaveis.png)

**1.7) Visualização das matriz correlação das variáveis:**<br>

```bash
# Criar o gráfico da matriz de correlação
par(mar = c(3, 1, 1, 1))  # Ajusta as margens para evitar corte do título
corrplot(cor_matrix, method = "color", addCoef.col = "black",
         tl.col = "black", tl.srt = 45)
```

![Matriz correlacao](https://github.com/GislaineMartins/US_Education_Finances/blob/main/img/matriz_correlacao.png)

Como é possível perceber todas as variáveis independentes estão muito bem relacionadas com a variável dependente TOTALREV, pois todas possuem o valores acima de 0,9. 

**1.8) Visualização do gráfico de dispersão das variáveis correlacionadas:**<br>
Os gráficos de dispersão ajudam a visualizar a relação entre a variável dependente e as variáveis independentes.

```bash
# Gráfico de dispersão de TOTALREV versus TFEDREV
ggplot(dados, aes(x = TFEDREV, y = TOTALREV)) +
  geom_point(color = "blue") +
  geom_smooth(method = "lm", color = "red") +
  labs(title = "Dispersão entre TFEDREV e TOTALREV", x = "TFEDREV", y = "TOTALREV")

# Gráfico de dispersão de TOTALREV versus TSTREV
ggplot(dados, aes(x = TSTREV, y = TOTALREV)) +
  geom_point(color = "green") +
  geom_smooth(method = "lm", color = "red") +
  labs(title = "Dispersão entre TSTREV e TOTALREV", x = "TSTREV", y = "TOTALREV")

# Gráfico de dispersão de TOTALREV versus TLOCREV
ggplot(dados, aes(x = TLOCREV, y = TOTALREV)) +
  geom_point(color = "purple") +
  geom_smooth(method = "lm", color = "red") +
  labs(title = "Dispersão entre TLOCREV e TOTALREV", x = "TLOCREV", y = "TOTALREV")
```

![Dispersao correlacao](https://github.com/GislaineMartins/US_Education_Finances/blob/main/img/dispersao_todas_variaveis.png)

### 2) Divisão dos dados de treino e teste:

**2.1) Divisão em variáveis dependentes e independentes:**<br>

Formulação: TOTALREV como variável **dependente** e TFEDREV, TSTREV, TLOCREV como variáveis **independentes**.


**2.2) Divisão em treino e teste:**

Definir uma semente para reprodutibilidade
```bash
set.seed(42)
```

Dividir os dados em treino (70%) e teste (30%)

```bash
split <- sample.split(dados$TOTALREV, SplitRatio = 0.7)
train <- subset(dados, split == TRUE)
test <- subset(dados, split == FALSE)
```

### 3) Treinamento do Modelo:

**3.1) Treinar o Modelo de Regressão Linear:**<br>
Criando um modelos de regressão linear considerando as variáveis dependentes e independentes.

```bash
modelo <- lm(TOTALREV ~ TFEDREV + TSTREV + TLOCREV, data = train)
```

**3.2) Resumo do modelo para visualizar os coeficientes e a significância**

```bash
summary(modelo)
```
![Estrutura dos dados](https://github.com/GislaineMartins/US_Education_Finances/blob/main/img/resumo_modelo.png)

**OBSERVAÇÃO: EXPLICAR QUAIS AS AARIAVEIS IMPORTANTES PARA AVALIAÇÃO NO RESUMO ACIMA**

### 4) Avaliação do Modelo:
**4.1) Predições no conjunto de teste** <br>
Para realizar predições no conjunto de teste e avalie o modelo foram utilizadas as seguintes métricas de desempenho: R², RMSE e MAE.

```bash
# Calcular RMSE
rmse_val <- rmse(test$TOTALREV, predicoes)

# Calcular MAE
mae_val <- mae(test$TOTALREV, predicoes)

# Calcular R²
r2_val <- summary(modelo)$r.squared

# Exibir os resultados
cat("R²: ", r2_val, "\n")
cat("RMSE: ", rmse_val, "\n")
cat("MAE: ", mae_val, "\n")
```
Resultado dos valores das métricas<br>

![Valores metrica](https://github.com/GislaineMartins/US_Education_Finances/blob/main/img/valores_metricas.png)

### 5) Interpretação dos resultados

R2 = 1: Isso geralmente é um sinal de que o modelo se ajustou muito bem aos dados. No entanto, também pode indicar um possível **overfitting**, especialmente se o modelo foi treinado e avaliado no mesmo conjunto de dados ou se há alta colinearidade entre as variáveis independentes. <br>
RMSE: Apresenta um valor extrematente baixo. Sugere que o modelo tem erros de predição quase insignificantes. Isso, junto com o R² igual a 1, reforça a possibilidade de overfitting<br>
MAE: é a média das diferenças absolutas entre os valores previstos e os valores reais. Assim como o RMSE, um valor de MAE extremamente baixo indica que as predições do modelo são quase idênticas aos valores reais

### 6) Ajustes e melhorias no modelo:

Considerando que pode ter acontecido um Overfitting no modelo de dados. Ou seja, o modelo pode ter capturado ruído nos dados, e isso é comum se o modelo foi treinado e testado nos mesmos dados ou se há muitas variáveis independentes. Sendo assim, para tentar adquirir melhor resultado será feito uma validação cruzada. 

**6.1) Transformação dos dados** <br>
**OBSERVAÇÃO: COLOCAR AQUI AS TRANSFORMAÇÕES QUE FORAM FEITAS NOS DADOS E O MOTIVO**

**6.2) Cross_Validation(Validação cruzada)** <br>
A validação cruzada é uma técnica que avalia o modelo em diferentes subconjuntos dos dados, ajudando a verificar se o desempenho do modelo é consistente
- **K-Fold Cross-Validation**: Divide os dados em K subconjuntos, treine o modelo em K-1 subconjuntos, e teste-o no subconjunto restante. Isso é feito de forma repetida para todos os K subconjuntos. Como é possível perceber, o valor escolhido para k é 10, pois temos um agrande variedade de dados o que torna possível separar em muito subconjunto de teste.

```bash

# Definir a semente para reprodutibilidade
set.seed(42)

# Realizar K-fold cross-validation com K=10
train_control <- trainControl(method = "cv", k = 10)
modelo_cv <- train(TOTALREV ~ TFEDREV + TSTREV + TLOCREV, data = dados, method = "lm", trControl = train_control)

# Resultados da validação cruzada
print(modelo_cv)
```
![Valores metrica](https://github.com/GislaineMartins/US_Education_Finances/blob/main/img/modelo_cv.png)

Observando os resultados acima é podemos perceber que o valor de 9.100569e-08 indica o erro quadrático médio das previsões. Esse valor muito baixo sugere que o modelo teve uma performance quase perfeita, já que o erro é próximo de zero. O valor de 1 indica que o modelo explica 100% da variância dos dados. Um valor de R² igual a 1 significa que as previsões do modelo são exatamente perfeitas para os dados de teste, o que é bastante incomum, especialmente em cenários reais. Assim como o RMSE, um MAE próximo de zero sugere que o modelo está prevendo os valores quase com perfeição.

**6.3) Gráfico de Resíduos** <br>
Depois de ajustar o modelo de regressão, é útil plotar os resíduos para verificar a adequação do modelo.

```bash

# Gráfico dos resíduos
residuos <- residuals(modelo_cv)
fitted <- fitted(modelo_cv)

ggplot(data = NULL, aes(x = fitted, y = residuos)) +
  geom_point() +
  geom_hline(yintercept = 0, linetype = "dashed") +
  labs(title = "Gráfico de Resíduos", x = "Valores Ajustados", y = "Resíduos")
```

![Valores metrica](https://github.com/GislaineMartins/US_Education_Finances/blob/main/img/grafico_residuos.png)


**6.4) Gráfico de Predição vs Realidade** <br>

```bash
# Previsões do modelo
previsoes <- predict(modelo_cv, newdata = dados)

# Gráfico de Predição vs Realidade
ggplot(dados, aes(x = TOTALREV, y = previsoes)) +
  geom_point() +
  geom_abline(intercept = 0, slope = 1, color = "red") +
  labs(title = "Predição vs Realidade", x = "TOTALREV Real", y = "TOTALREV Previsto")
```
![previsao modelo](https://github.com/GislaineMartins/US_Education_Finances/blob/main/img/Predi%C3%A7%C3%A3o_e_realidade.png)

Como é possível analisar no gráfico acima temos um gráfico linear. Sendo assim, podemos dizer que o modelo segui bem ajustado, pois o valor da predição é bem ajustado com a realidade.

### 7) Conclusão:
Este projeto demonstrou a importância da análise financeira nos distritos escolares e como técnicas de aprendizado de máquina podem auxiliar na previsão de tendências de receitas. No entanto, o estudo também destaca a necessidade de cautela ao interpretar os resultados de modelos muito bem ajustados, uma vez que podem indicar um superajuste aos dados de treinamento. Futuras investigações poderiam explorar outras variáveis não incluídas neste estudo ou aplicar métodos mais robustos para evitar overfitting.

O trabalho realizado fornece uma base sólida para análises mais aprofundadas no campo de finanças públicas e demonstra o potencial de uso de modelos preditivos para auxiliar na tomada de decisão em políticas educacionais.










