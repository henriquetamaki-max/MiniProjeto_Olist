# Mini-Projeto Avaliativo — Módulo 1

**Turma T3 — Machine Learning e Visão Computacional** · SCTEC/FIESC

**Aluno: Henrique Tamaki**

**Data: 11/08/2026**


## 1. CONTEXTO
No cenário atual do mercado de tecnologia, os dados são o combustível para qualquer sistema inteligente. Empresas líderes em e-commerce, como a Olist, lidam diariamente com milhões de transações que alimentam painéis de Business Intelligence e modelos preditivos de Machine Learning. Contudo, dados do mundo real são notoriamente conhecidos por serem "sujos", incompletos ou mal formatados. 
Para um profissional de Inteligência Artificial e Visão Computacional, dominar a manipulação de dados em sua forma bruta é uma competência fundamental. Antes que um modelo de aprendizado supervisionado possa classificar um padrão ou segmentar uma imagem, os metadados precisam passar por um rigoroso processo de ETL (Extract, Transform, Load). Se injetarmos dados corrompidos ou maltratados em uma IA, enfrentaremos o clássico problema do Garbage In, Garbage Out (Lixo Entra, Lixo Sai), gerando modelos afetados por Overfitting ou Underfitting. 
A proximidade de grandes eventos de varejo, como a Black Friday, exige que a infraestrutura lógica de tratamento de dados seja robusta, automatizada e orientada às regras de negócio da empresa, garantindo que as tomadas de decisão automatizadas sejam precisas e seguras


## 2. OBJETIVO
A equipe de Engenharia de Dados da Olist extraiu lotes de dados do banco oficial em arquivos estruturados (olist_products_dataset.csv e olist_orders_dataset.csv), mas identificou inconsistências que estão travando os relatórios automatizados. 
Sua missão como Analista de Dados Júnior é desenvolver um script em Python (utilizando apenas bibliotecas nativas como csv, re, datetime e operadores padrões do python) para construir um pipeline de sanitização. 


## 3. GUIA DE EXECUCAO

Só biblioteca nativa do Python — sem ambiente virtual, kernel Python 3 genérico.

1. **Instale**
```powershell
python -m pip install ipykernel nbformat
```

2. **Salvar arquivos**
- Baixe os dois arquivos principais do repositorio do projeto: https://github.com/henriquetamaki-max/MiniProjeto_Olist.git
- Salve os arquivos `main.ipynb` e `funcoes.ipynb` na mesma pasta.
- Certifique-se que os dois arquivos estão no mesmo kernel Python 3.
- O script irá baixar os arquivos `olist_products_dataset.csv` e `olist_orders_dataset.csv` direto do repositorio do projeto - "https://raw.githubusercontent.com/fiesc-junior-prado/mine_projeto_bloco_1/main/"


3. **Execute**
Abra `main.ipynb` e rode todas as células (*Restart Kernel and Run All Cells*). **Precisa de
internet** — os CSVs são baixados direto do GitHub pelo próprio notebook, não precisa baixar nada
manualmente. O relatório final aparece na saída da última célula.

---



---

## 3. Reflexão Teórica sobre Machine Learning

O saneamento dos dados é uma etapa muito importante de qualquer projeto com ou sem Machine Learning. Com todo o saneamento dos dados, eliminação de dados duplicados, valores nulos, formatação incorreta entre outros problemas é possivel fazer as análises de forma estruturada e correta dos dados. 

Com o uso da inteligencia artificial e machine learning, o ser humano deixa de participar ativamente em várias decisões de um negócio ou projeto e com os dados estruturados e os modelos aprovados pelos desenvolvedores chegamos a modelos treinados de forma correta sem overfitting ou underfitting pois a validação dos modelos é feita de forma com dados corretos e precisos.

A equipe humana precisa avaliar se os dados não estão enviesados, se estão corretos e se estão completos. Com isso temos amostras de dados correspondetes a realidade que o modelo irá tomar as decisões automaticas conforme aprendizado realizado. Desta forma garantimos a tomada de decisão pelos modelos de forma justa e clara.