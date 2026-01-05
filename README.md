# 🏥 modelo-preditivo-SRAG

**Projeto Final - Predição de Óbito em Pacientes com SRAG**

## 👥 Integrantes do Grupo
* Pedro Medeiros
* Virginia Prettz
* Vinicius Henrique

---

## 🎯 Objetivo
Desenvolver um modelo preditivo capaz de identificar o risco de óbito em pacientes com Síndrome Respiratória Aguda Grave (SRAG), utilizando dados de sintomas e comorbidades.

### 🔍 Subproblema Escolhido
Predição de Óbito e Fatores de Risco em Pacientes com SRAG.

---

## 📊 Base de Dados
* **Fonte:** OpenDataSUS
* **Período:** 2013 a 2018
* **Total de Registros:** 185.313 casos (após limpeza)

---

## ⚙️ Metodologia
1. **Coleta e Unificação:** Integração de 6 bases anuais (2013-2018) do INFLUD, tratando codificação `latin1` e separadores específicos do DataSUS.
2. **Seleção de Variáveis:** Filtro de variáveis em 4 grupos: Demográficas, Sintomas, Comorbidades e Desfecho.
3. **Limpeza de Dados:** Remoção de nulos, conversão de formato de idade e criação da variável alvo binária `OBITO`.
4. **Pré-processamento:** Padronização de variáveis, One-Hot Encoding para sexo, imputação de mediana e escalonamento com `StandardScaler`.
5. **Modelagem:** Algoritmo Regressão Logística com `class_weight='balanced'`. Divisão 70% treino / 30% teste.

---

## 📈 Resultados
* **Modelo V1 (Limiar 0.50):** AUC-ROC: 0,79 | Acurácia: 73% | Recall (Óbito): 72%.
* **Modelo V2 (Limiar 0.60):** Acurácia: 78% | Redução de 583 Falsos Positivos, demonstrando melhor equilíbrio para aplicação clínica.

---

## 🛠️ Stack Tecnológica
* Python 3.x
* Pandas
* Scikit-learn
* Matplotlib / Seaborn

---

## 🚀 Configuração do Ambiente Virtual

### 1. Criar o ambiente virtual
No terminal, navegue até a pasta do projeto e execute:

**Windows:**
```bash
python -m venv venv
