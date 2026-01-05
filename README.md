# 🏥 modelo-preditivo-SRAG

**Projeto Final - Predição de Óbito em Pacientes com SRAG**

## 👥 Integrantes do Grupo
* Vinicius Henrique
* Pedro Medeiros
* Virginia Prettz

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

1.  **Coleta e Unificação:** Integração de 6 bases anuais (2013-2018) do INFLUD, tratando codificação `latin1` e separadores específicos.
2.  **Seleção de Variáveis:** Filtro de variáveis em 4 grupos:
    * **Demográficas:** idade, sexo, UF.
    * **Sintomas:** febre, vômito, dispneia.
    * **Comorbidades:** cardiopatia, pneumopatia, obesidade.
    * **Desfecho:** cura ou óbito.
3.  **Limpeza de Dados:** Remoção de nulos, conversão de formatos de idade e criação da variável alvo binária `OBITO`.
4.  **Pré-processamento:** Padronização dicotômica, *One-Hot Encoding* para sexo, imputação de mediana na idade e escalonamento com `StandardScaler`.
5.  **Modelagem:** Regressão Logística com `class_weight='balanced'`. Divisão 70/30 (treino/teste) estratificada.

---

## 📈 Resultados

| Métrica | Modelo V1 (Limiar 0.50) | Modelo V2 (Limiar 0.60) |
| :--- | :---: | :---: |
| **AUC-ROC** | 0,79 | - |
| **Acurácia** | 73% | 78% |
| **Recall (Óbito)** | 72% | 61% |
| **Precisão (Óbito)** | 31% | 35% |

> **Conclusão:** O modelo V2 demonstrou melhor equilíbrio entre sensibilidade e especificidade
