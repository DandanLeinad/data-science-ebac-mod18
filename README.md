# Módulo 18 - Regressão Linear

Atividade prática do Módulo 18 do curso de Ciência de Dados da EBAC. O objetivo é desenvolver modelos de regressão linear simples e múltipla para prever o valor de aluguel de imóveis a partir de variáveis independentes.

## Dataset

Base de imóveis para alugar (`ALUGUEL_MOD12.csv`) com as seguintes variáveis:

| Variável | Descrição |
|---|---|
| `Valor_Aluguel` | Valor total pago no aluguel (variável-alvo) |
| `Valor_Condominio` | Valor do condomínio |
| `Metragem` | Metragem do apartamento (m²) |
| `N_Quartos` | Número de quartos |
| `N_banheiros` | Número de banheiros |
| `N_Suites` | Número de suítes |
| `N_Vagas` | Número de vagas |

## Estrutura da Atividade

- **Passo 1** — Primeira etapa de pré-processamento: tipos de dados e valores faltantes
- **Passo 2** — Segunda etapa de pré-processamento: análise univariada, bivariada e remoção de outliers
- **Passo 3** — Terceira etapa de pré-processamento: matriz de correlação e separação treino/teste
- **Passo 4** — Regressão linear simples com a variável Metragem
- **Passo 5** — Regressão linear múltipla com todas as variáveis

## Resultados

| Modelo | R² Treino | R² Teste |
|---|---|---|
| Regressão Linear Simples (Metragem) | 0.31 | 0.31 |
| Regressão Linear Múltipla (todas variáveis) | 0.43 | 0.38 |

## Tecnologias

- Python 3
- Pandas, NumPy
- Scikit-learn
- Seaborn, Matplotlib
