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
1. **Coleta e Unificação:** Integração de 6 bases anuais (2013-2018) do INFLUD, tratando codificação `latin1` e separadores específicos.
2. **Seleção de Variáveis:** Grupos demográficos, sintomas, comorbidades e desfecho.
3. **Limpeza de Dados:** Remoção de nulos, conversão de idade e criação da variável alvo binária `OBITO`.
4. **Pré-processamento:** Padronização, One-Hot Encoding, imputação de mediana e escalonamento com `StandardScaler`.
5. **Modelagem:** Regressão Logística com `class_weight='balanced'`.

---

## 📈 Resultados
* **Modelo V1 (Limiar 0.50):** AUC-ROC 0,79 | Precisão 73% | Recall (Óbito) 72%.
* **Modelo V2 (Limiar 0.60):** Melhor equilíbrio clínico com redução de 583 falsos positivos.

---

## 🛠️ Stack Tecnológica
* **Linguagem:** Python 3.x
* **Bibliotecas:** Pandas, Scikit-learn, Matplotlib, Seaborn

---

## 🚀 Configuração do Ambiente Virtual

### 1. Criar o ambiente virtual
No terminal, navegue até a pasta do projeto e execute:
* **Windows:** `python -m venv venv`
* **Linux/Mac:** `python3 -m venv venv`

### 2. Ativar o ambiente virtual
* **Windows (CMD):** `venv\Scripts\activate`
* **Windows (PowerShell):** `.\venv\Scripts\Activate.ps1`
* **Linux/Mac:** `source venv/bin/activate`

> **Nota:** Quando o ambiente estiver ativado, você verá `(venv)` no início da linha do terminal.

### 3. Instalar Dependências
Com o ambiente virtual ativado, execute:
```bash
pip install -r requisitos.txt
