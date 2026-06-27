# PBL - E-commerce Analytics & KDD (Melhores Compras) 🛒📊

Este repositório contém a resolução do Project Based Learning (PBL) focado em **Business Intelligence, Analytics e Data-Driven Decision Making** para o e-commerce fictício "Melhores Compras". O projeto explora a Visualização de Dados e a Descoberta de Conhecimento em Bases de Dados (KDD) para gerar insights estratégicos e orientar campanhas comerciais.

**Autor:** Vitor Fernandes Antunes (FIAP)

**Disciplina/Fase:** Fase 4 - 2º Ano (Data Science)

## 🎯 Objetivos do Projeto

O projeto é dividido em grandes entregas que simulam a rotina de um Estrategista de Dados / Cientista de Dados:

1. **Desafio 1 - Visualização de Dados:** Análise de performance de categorias de produtos frente ao cenário macroeconômico brasileiro (inflação e juros em 2026), identificando oportunidades de expansão de catálogo e adequação de precificação.
    
2. **Desafio 2 - Construção de Persona e Storytelling:** Criação de uma persona orientada por dados reais de consumo e desenvolvimento de uma jornada de compra no e-commerce.
    
3. **Desafio 3 - KDD (Knowledge Discovery in Databases):** Utilização de linguagem Python para pré-processamento, higienização, análise exploratória (EDA) e geração de insights acionáveis com base na demografia e comportamento financeiro dos clientes.
    

## 🛠️ Tecnologias e Ferramentas Utilizadas

O ambiente de desenvolvimento foi configurado utilizando **Python 3.13** e gerenciamento de dependências locais. As principais bibliotecas utilizadas (conforme `requirements.txt`) incluem:

- **Manipulação e Análise de Dados:** `pandas`, `numpy`, `scipy`
    
- **Visualização de Dados:** `matplotlib`, `seaborn`
    
- **Ambiente de Desenvolvimento:** `jupyter` (Jupyter Notebook / IPython)
    

## 📂 Estrutura do Repositório

- `Asset Cap 01 Asset_PBL_Perfil_Clientes_Top_ECommerce.xlsx`: Base de dados bruta fornecida para o desafio.
    
- `Amostra_Clientes_Top_Ecommerce.csv`: Base de dados tratada para leitura via script.
    
- `reflexao.ipynb`: Notebook Jupyter contendo todo o código Python, higienização de dados (limpeza de idades inconsistentes), cruzamento de variáveis (Faixa Etária x Ticket Médio x Forma de Pagamento) e plotagem dos gráficos.
    
- `requirements.txt`: Lista de todas as dependências e bibliotecas Python necessárias para rodar o projeto.
    
- `.python-version`: Especificação da versão exata do Python utilizada no ambiente local.
    
- _Documentos de Texto (.docx)_: Respostas analíticas e teóricas exigidas pelos Desafios 1 e 2.
    

## 📈 Principais Insights Extraídos (Resumo)

Através do processo de KDD executado no notebook `reflexao.ipynb`, concluiu-se que:

- **Público de Ouro:** A faixa etária de **36 a 50 anos** representa quase metade (45,4%) do faturamento total do e-commerce, possuindo o maior ticket médio (R$ 400,84).
    
- **Maior Volume, Menor Ticket:** O público jovem (18-25 anos) compõe cerca de 20% da base, mas possui o menor ticket médio (R$ 76,71), exigindo estratégias específicas de _cross-sell_ e gatilhos de frete grátis.
    
- **Forma de Pagamento:** Os dados revelaram uma distribuição uniforme (~20% para cada método de pagamento) em todas as faixas etárias, descartando a idade como fator preditivo para o método de pagamento nesta amostra específica.
    

## 🚀 Como Executar o Projeto Localmente

**1. Clone o repositório:**

Bash

```
git clone <URL_DO_SEU_REPOSITORIO>
cd ANTUNES_VFA_EDA_PBL42026
```

**2. Crie e ative um ambiente virtual (Recomendado):**

Bash

```
# Windows
python -m venv .venv
.venv\Scripts\activate

# Linux/Mac
python3 -m venv .venv
source .venv/bin/activate
```

**3. Instale as dependências:**

Bash

```
pip install -r requirements.txt
```

**4. Execute o Jupyter Notebook:**

Bash

```
jupyter notebook EDA.ipynb
```