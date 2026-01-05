# 🏥 modelo-preditivo-SRAG

**Projeto - Predição de Óbito em Pacientes com SRAG**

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
2. **Seleção de Variáveis:** Filtro de variáveis relevantes em 4 grupos: Demográficas (idade, sexo, UF), Sintomas respiratórios (febre, vômito, dispneia), Comorbidades (cardiopatia, pneumopatia, obesidade) e Desfecho (cura ou óbito).
3. **Limpeza de Dados:** Remoção de colunas com 100% de valores nulos, conversão do formato codificado de idade, filtro de casos com desfecho definido e criação da variável alvo binária `OBITO`.
4. **Pré-processamento:** Padronização de variáveis dicotômicas, codificação *one-hot* para sexo, imputação de valores ausentes na idade com mediana e escalonamento de features com `StandardScaler`.
5. **Modelagem:** Algoritmo Regressão Logística com `class_weight='balanced'`. Divisão dos Dados: 70% treino / 30% teste (estratificada).

---

## 📈 Resultados
* **Modelo V1 (Limiar padrão 0.50):** AUC-ROC: 0,79 | Acurácia: 73% | Recordação (Óbito): 72% | Precisão (Óbito): 31%.
* **Modelo V2 (Limiar ajustado 0.60):** Acurácia: 78% (+5%) | Recordação (Óbito): 61% (-11%) | Precisão (Óbito): 35% (+4%) | Redução de Falsos Positivos: 583 casos.

**Conclusão:** O modelo V2 demonstrou melhor equilíbrio entre sensibilidade e especificidade, sendo mais adequado para aplicação clínica ao reduzir alarmes falsos sem comprometer significativamente a detecção de casos graves.

---

## 🛠️ Stack Tecnológica (Ferramentas)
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
