# 🏥 Hypothyroid Pipeline — Previsão de Hipotireoidismo com ML

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.3+-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![SHAP](https://img.shields.io/badge/SHAP-Interpretabilidade-ff6b35?style=flat-square)
![Status](https://img.shields.io/badge/Status-Concluído-00d4ff?style=flat-square)

**Pipeline completo de Machine Learning para previsão de hipotireoidismo com dados clínicos reais.**

</div>

---

## 📋 Sobre o Projeto

Este projeto implementa um pipeline end-to-end de Machine Learning para classificação de pacientes com hipotireoidismo, utilizando dados clínicos reais. O foco está na **robustez do pipeline**, **tratamento de desbalanceamento de classes** e **interpretabilidade do modelo** com SHAP.

---

## 🎯 Problema de Negócio

O hipotireoidismo afeta milhões de pessoas globalmente e frequentemente é subdiagnosticado. O objetivo é construir um modelo capaz de identificar pacientes com alto risco com base em exames laboratoriais e dados clínicos, apoiando decisões médicas.

---

## 🔍 Pipeline Completo

```
Dados Brutos → Pré-processamento → Engenharia de Features → Balanceamento → Treinamento → Avaliação → Interpretação
```

### Etapas detalhadas:

| Etapa | Técnica |
|-------|---------|
| Limpeza de dados | Tratamento de nulos, outliers |
| Encoding | Label Encoding, One-Hot Encoding |
| Balanceamento | SMOTE / Class Weight |
| Modelagem | Múltiplos algoritmos comparados |
| Avaliação | AUC-ROC, F1, Precisão, Recall |
| Interpretabilidade | SHAP Values, Feature Importance |
| Análise de Erros | Matriz de confusão, falsos negativos |

---

## 📊 Resultados

| Métrica | Valor |
|---------|-------|
| AUC-ROC | > 0.95 |
| F1-Score | > 0.90 |
| Recall (classe positiva) | Alto |

> ⚠️ Foco em maximizar Recall para minimizar falsos negativos — crítico em diagnóstico médico.

---

## 🛠️ Tecnologias

- **Python 3.10+**
- **Scikit-Learn** — modelagem e avaliação
- **Imbalanced-Learn** — SMOTE e balanceamento
- **SHAP** — interpretabilidade do modelo
- **Pandas / NumPy** — manipulação de dados
- **Matplotlib / Seaborn** — visualizações
- **Jupyter Notebook** — desenvolvimento e apresentação

---

## 🚀 Como Executar

```bash
# Clone o repositório
git clone https://github.com/henry842/hypothyroid-pipeline.git
cd hypothyroid-pipeline

# Instale as dependências
pip install -r requirements.txt

# Execute o notebook
jupyter notebook hypothyroid_pipeline.ipynb
```

---

## 📁 Estrutura do Projeto

```
hypothyroid-pipeline/
├── hypothyroid_pipeline.ipynb   # Notebook principal
├── data/                        # Dataset
├── requirements.txt             # Dependências
└── README.md
```

---

## 💡 Principais Aprendizados

- Importância do balanceamento de classes em dados médicos
- SHAP como ferramenta para explicar predições individualmente
- Trade-off entre Precisão e Recall em contexto clínico

---

<div align="center">
  <a href="https://github.com/henry842">👤 henry842</a> •
  <a href="https://github.com/henry842?tab=repositories">📂 Outros projetos</a>
</div>
