#  MLOps Industrial: Avaliação de Métricas e Otimização Financeira de Threshold

![Python Version](https://img.shields.io/badge/Python-3.10%2B-blue)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.0%2B-orange)
![MLOps](https://img.shields.io/badge/MLOps-Pipeline-green)

Este repositório contém a implementação do **Trabalho Prático 4** da disciplina de **Engenharia de Dados e MLOps** (UniSENAI), ministrada pelo **Prof. MSc. Hugo Menezes Barra**[cite: 2]. 

O projeto simula um ambiente de Indústria 4.0 para detecção de falhas em braços robóticos e esteiras rolantes a partir de sensores de vibração, abordando o forte desbalanceamento de dados e focando no impacto financeiro das decisões do modelo[cite: 2].

---

##  Contexto do Problema

Em plantas fabris, falhas operacionais críticas representam cerca de **0,5% do total de eventos** registrados por sensores[cite: 2]. Nesses cenários, métricas genéricas como a **Acurácia** atuam como armadilhas[cite: 2]: um modelo ingênuo que prever "Operacional" para 100% dos dados terá 99,5% de acurácia, mas falhará em prevenir paradas não planejadas e acidentes com custos milionários[cite: 2].

---

##  Arquitetura do Pipeline & Prevenção de Data Leakage

Para garantir a reprodutibilidade e prevenir a contaminação de dados (*Data Leakage*)[cite: 2]:

1. **Separação Rígida:** A divisão entre conjuntos de Treino (70%) e Teste (30%) com estratificação de classe é feita antes de qualquer pré-processamento[cite: 2].
2. **Isolamento do Scaler:** O `StandardScaler` é ajustado (*fit*) exclusivamente nos dados de treino e apenas aplicado (*transform*) ao conjunto de teste.
3. **Modelagem Balanceada:** Treinamento de um classificador `RandomForestClassifier` utilizando a técnica de pesagem de classes para compensar o desbalanceamento extremo de 99,5% vs. 0,5%.

---

##  Resultados e Comparativo de Métricas

Abaixo estão os resultados obtidos no conjunto de teste isolado utilizando o **Threshold Padrão (0,50)**[cite: 3]:

| Métrica | Valor | Elemento da Matriz | Valor (Amostras) |
| :--- | :--- | :--- | :--- |
| **Acurácia** | **99.33%** | Verdadeiro Positivo (TP) | 28 |
| **Precisão** | 75.68% | Falso Positivo (FP) | 9 |
| **Recall** | **47.46%** | Verdadeiro Negativo (TN) | 5932 |
| **F1-Score** | 0.5833 | Falso Negativo (FN) | **31** |
| **F2-Score** | 0.5128 | **AUC-ROC** | **0.7787** |
| **F0.5-Score**| 0.6763 | — | — |

* **Diagnóstico:** Apesar da acurácia de **99,33%**, o modelo com limiar padrão deixou passar **31 falhas não detectadas (FN)**, gerando um risco operacional crítico[cite: 3].

---

##  Análise Financeira e Ajuste Dinâmico de Threshold

Para alinhar o modelo às metas de negócio da planta fabril, foi implementada uma função de custo baseada nos impactos reais:
* **Custo do Falso Negativo ($C_{FN}$):** R$ 50.000,00 (Quebra de equipamento / Parada de linha)[cite: 3]
* **Custo do Falso Positivo ($C_{FP}$):** R$ 1.500,00 (Inspeção técnica preventiva desnecessária)[cite: 3]

$$\text{Custo Total} = (FN \times C_{FN}) + (FP \times C_{FP})$$

### Impacto da Otimização:
* **Threshold Padrão ($0,50$):** Custo de **R$ 1.563.500,00**[cite: 3]
* **Threshold Otimizado ($0,17$):** Custo de **R$ 1.446.000,00**[cite: 3]
* **Economia Gerada:** **R$ 117.500,00** (Redução substancial de Falsos Negativos)[cite: 3]

---

##  Estrutura do Repositório

```bash
.
├── Trabalho4_MLOps.ipynb                # Notebook Jupyter contendo a execução e os gráficos
├── Relatorio_Tecnico_MLOps_Trabalho4.pdf # Relatório técnico gerado automaticamente[cite: 2]
├── grafico_custo_threshold.png          # Visualização da curva de custos por threshold[cite: 3]
├── requirements.txt                     # Dependências do projeto
└── README.md                            # Documentação do projeto