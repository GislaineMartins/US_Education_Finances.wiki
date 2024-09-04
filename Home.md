# Students Performance Dataset - Wiki

## Descrição do Projeto de Análise de Dados

## Título: Análise e Classificação de Dados Students Performance

### Introdução
Este projeto foi desenvolvido com o objetivo de responder à pergunta: Qual será a classificação de nota (GradeClass) de um aluno novo, dado seu perfil (por exemplo, idade, tempo de estudo semanal, faltas, etc.)? Utilizando um modelo de classificação. Os dados foram retirados da plataforma **Kaggle**, um repositório popular de datasets para análise de dados e aprendizado de máquina.

Variaveis presentes no dataset:  
- StudentID(EstudantesID): Indentificador exclusivo para cada aluno (1001 a 3392)
- Detalhes demograficos
  - Age/IDADE: A idade dos alunos variam de 15 a 18 anos
  - Gender/Genero: Masculino e Feminino
  - Ethnicity/Etinia: Tipos de etinia: Caucasian, African American, Asian, Other  
  - ParentalEducation/nivelEscolaridadePais: Nível de escolaridade dos pais, codificado da seguinte forma:
    - None/nao tem 
    - High School/Ensino medio 
    - Some College/Alguma faculdade 
    - Bachelor's/Bacharelado 
    - Higher/Mais alto  

- Habitos de estudo
  - StudyTimeWeekly: tempo de estudo semanal em horas
  - Absences: Número de faltas durante o ano letivo, variando de 0 a 30.
  - Tutoring: Status da tutoria, onde 0 indica Não e 1 indica Sim.    

- Envolvimento Parental
   - ParentalSupport: nivel de apoio da familia
     -  Nenhum
     -  Baixo
     -  Moderado
     -  Alto
     -  Muito Alto

- Atividades extrcurriculares
  - Extracurricular: Participação em atividades extracurriculares  
  - Sports: participação em esportes  
  - Music: participação em atividades musicais  
  - Volunteering: possui particiação voluntária

- Performance academica
  - GPA: media de pontuação em uma escala de 2,0 a 4,0, influenciada por hábitos de estudo, envolvimento dos pais e atividades extracurriculares.

- Variável alvo: classe de notas(GradeClass)
- GradeClass: Classificação das notas dos alunos com base no GPA:
  - 0: 'A' (GPA >= 3,5)
  - 1: 'B' (3,0 <= GPA <3,5)
  - 2: 'C' (2,5 <= GPA <3,0)
  - 3: 'D' (2,0 <= GPA <2,5)
  - 4: 'F' (GPA <2,0)

### Pergunta de Pesquisa
A pergunta que buscamos responder neste projeto é: Qual será a classificação de nota (GradeClass) de um aluno novo, dado seu perfil (por exemplo, idade, tempo de estudo semanal, faltas, etc.)?

### Instalação de bibliotecas

Para fazer a instalação das bibliotecas foi necessário utilizar os seguintes comandos:

```bash
install.packages("class")
install.packages("corrplot")
install.packages("caret")
install.packages("C50")
install.packages("e1071")
install.packages("kernlab")
install.packages("mlbench")