# 🏥 Modelo-preditivo-SRAG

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
1. **Coleta e Unificação:** Integração de 6 bases anuais (2013-2018) do INFLUD, tratando de codificação `latin1` e separadores específicos do DataSUS.
2. **Seleção de Variáveis:** Filtro de variáveis relevantes em 4 grupos: Demográficas, Sintomas respiratórios, Comorbidades e Desfecho (cura ou óbito).
3. **Limpeza de Dados:** Remoção de colunas nulas, conversão de formato de idade e criação da variável alvo binária `OBITO`.
4. **Pré-processamento:** Padronização de variáveis, codificação *one-hot* para sexo, imputação de mediana e escalonamento com `StandardScaler`.
5. **Modelagem:** Algoritmo Regressão Logística com `class_weight='balanced'`. Divisão 70% treino / 30% teste.

---

## 📈 Resultados Comparativos

| Métrica | Modelo V1 (Limiar 0.50) | Modelo V2 (Limiar 0.60) |
| :--- | :---: | :---: |
| **AUC-ROC** | 0,79 | - |
| **Acurácia** | 73% | 78% (+5%) |
| **Recordação (Óbito)** | 72% | 61% (-11%) |
| **Precisão (Óbito)** | 31% | 35% (+4%) |
| **Falsos Positivos** | - | Redução de 583 casos |

**Conclusão:** O modelo V2 demonstrou melhor equilíbrio entre sensibilidade e especificidade, sendo mais adequado para aplicação clínica ao reduzir alarmes falsos sem comprometer significativamente a detecção de casos graves.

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
pip install -r requirements.txt
