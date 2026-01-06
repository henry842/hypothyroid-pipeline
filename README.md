# Hypothyroid Pipeline

![Python](https://img.shields.io/badge/python-3.10-blue)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-1.3-green)
![SHAP](https://img.shields.io/badge/SHAP-0.42-orange)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## 🔹 Projeto
**Pipeline completo de Machine Learning para previsão de hipotireoidismo** a partir de dados clínicos.  
O projeto inclui **pré-processamento, balanceamento, modelagem, análise de erros e interpretabilidade de modelos** via SHAP.  

**Autor:** Henry  
**Data de Criação:** 05/01/2026  

---

## 🎯 Objetivo
Fornecer uma ferramenta reproducível para **predição de hipotireoidismo** utilizando técnicas modernas de ML, com foco em:

- Limpeza e tratamento de dados clínicos  
- Identificação e correção de valores ausentes e outliers  
- Balanceamento da classe minoritária (oversampling)  
- Treinamento e comparação de modelos de classificação:
  - Gradient Boosting
  - Random Forest
  - Logistic Regression
- Interpretação de modelos com **Feature Importance** e **SHAP values**  
- Análise de erros e ajuste de thresholds de classificação  

---

## 🧰 Estrutura do Pipeline

O notebook principal organiza o pipeline em etapas sequenciais:

1. **Remoção de colunas constantes ou redundantes**  
2. **Tratamento de outliers** (Winsorize)  
3. **Imputação de valores faltantes**  
4. **One-hot encoding para variáveis categóricas**  
5. **Separação de features e target**  
6. **Conversão de colunas booleanas para int**  
7. **Divisão treino/teste estratificada**  
8. **Oversampling da classe minoritária**  
9. **Padronização de variáveis numéricas**  
10. **Treinamento de múltiplos modelos e comparação de desempenho**  
11. **Interpretação de modelos via feature importance e SHAP**  
12. **Análise de erros e falsos negativos**  
13. **Avaliação de diferentes thresholds de classificação**

> Cada etapa é **documentada em Markdown**, com explicações detalhadas e gráficos automáticos.

---

## 📦 Requisitos

- Python ≥ 3.10  
- Bibliotecas principais:
  ```text
  pandas
  numpy
  scikit-learn
  matplotlib
  seaborn
  shap
