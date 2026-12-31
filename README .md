# Detecção de fraude em cartão de crédito

Neste projeto treinei modelos para identificar transações fraudulentas em cartão de crédito,
do tratamento dos dados até a explicação das decisões com SHAP.

## O problema
A base tem 284.807 transações e apenas 0,17% são fraude. Se eu respondesse "não é fraude"
para tudo, acertaria quase sempre e não pegaria nenhuma. Por isso deixei a acurácia de lado e avaliei
recall, precisão e F1 da classe de fraude.

## Preparação dos dados
- Criei o log do valor da transação com np.log1p.
- Separei treino e teste (80/20) com stratify, para manter a proporção de fraudes.
- Coloquei o StandardScaler dentro do Pipeline, para o teste não influenciar o treino.

## Comparação dos modelos (teste, limiar 0,5)
| Modelo | Recall | Precisão | F1 | PR AUC |
|---|---|---|---|---|
| Regressão logística | 0.918 | 0.060 | 0.113 | 0.711 |
| Logística + SMOTE | 0.918 | 0.058 | 0.109 | 0.722 |
| Logística + undersampling | 0.918 | 0.037 | 0.072 | 0.607 |
| XGBoost | 0.827 | 0.871 | 0.848 | 0.879 |
| Random Forest | 0.796 | 0.897 | 0.843 | 0.863 |

As regressões logísticas acharam mais fraudes, mas geraram muitos alarmes falsos.
XGBoost e Random Forest ficaram muito mais equilibrados.

## Modelo final e limiar
Usei o XGBoost ajustado com GridSearchCV: learning_rate=0.1, max_depth=5, n_estimators=300, scale_pos_weight=10.

Com limiar 0.3: recall 0.837, precisão 0.872 e F1 0.854.
No teste, o modelo encontrou 82 das 98 fraudes, com 12 alarmes falsos.
Baixei o limiar de 0,5 para 0,3 porque deixar passar uma fraude tende a custar mais que conferir um alarme.

## O que o SHAP mostrou
As variáveis que mais pesaram foram V14, V4, V12, V10, Time. Como V1 a V28 vieram de PCA,
sei que elas influenciam a decisão, mas não o que representam na prática.

## O que mudei em relação à Expert
- Comparei undersampling e SMOTE.
- Testei mais hiperparâmetros no GridSearchCV.
- Comecei escolhendo pelo recall, mas a precisão caiu para cerca de 4%. Passei a escolher pela PR AUC
  e a controlar o recall pelo limiar.

## Como rodar
Abra o deteccao_fraude.ipynb no Google Colab e execute todas as células. A base é lida pelo link.
