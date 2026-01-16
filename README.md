# 📊 Churn Analytics Prediction

Este projeto consiste em uma análise de dados completa para identificar os principais motivos de cancelamento (churn) em uma base de 50 mil clientes e propor soluções estratégicas para reduzir as perdas da empresa.

## 🚀 Tecnologias Utilizadas
* **Python 3.13**
* **Pandas**: Para manipulação e tratamento de dados
* **Plotly Express**: Para criação de gráficos interativos e análise visual

## 🛠️ Etapas do Projeto
1. **Limpeza de Dados**: Remoção de colunas irrelevantes (como `CustomerID`) e tratamento de valores nulos com `dropna()`.
2. **Análise Exploratória**: Uso de histogramas para identificar padrões de comportamento entre clientes ativos e cancelados.
3. **Identificação de Insights**: Descoberta de que contratos mensais, atrasos superiores a 20 dias e excesso de ligações ao call center são indicadores críticos de churn.

## 📈 Resultados da Análise (Business Impact)

Antes da análise e aplicação das regras de negócio, a base apresentava uma **taxa de cancelamento crítica de 56,8%**.

### Insights Chave Identificados:
* **Faixa Etária**: Clientes acima de 50 anos possuem uma tendência de cancelamento de 100% nesta base.
  <img width="906" height="424" alt="image" src="https://github.com/user-attachments/assets/d1239cda-ebf2-4a82-ae98-c8907203e1fb" />

* **Call Center**: Clientes que realizam mais de 4 ligações para o suporte têm churn garantido.
  <img width="904" height="369" alt="image" src="https://github.com/user-attachments/assets/89d7236b-364d-4e85-aa67-afdeb3bc6aef" />

* **Tipo de Contrato**: O modelo de contrato "Monthly" (Mensal) é o principal vilão da retenção.
  <img width="903" height="383" alt="image" src="https://github.com/user-attachments/assets/14b98dc3-cbe0-465c-81f3-e704f46d3f9b" />

* **Atraso no Pagamento**: Clientes com mais de 20 dias de atraso não retornam.
  <img width="903" height="385" alt="image" src="https://github.com/user-attachments/assets/c60e0e0f-3fbd-4987-b890-9fe4c837d98a" />


### Cenário Otimizado:
Ao implementar políticas estratégicas para mitigar os 4 gargalos críticos identificados — eliminando contratos mensais, otimizando o atendimento do call center, reduzindo atrasos de pagamento e adaptando a retenção por faixa etária — a taxa de cancelamento projetada cai de 56,8% para 12,2%. Esta intervenção representa uma recuperação de 44,6 pontos percentuais na base de clientes.
