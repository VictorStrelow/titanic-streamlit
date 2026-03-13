# Titanic Survival Predictor

Aplicação de Machine Learning desenvolvida com **Streamlit** que prevê a probabilidade de sobrevivência de um passageiro do Titanic com base em seus dados pessoais e de viagem.

---

## Sobre o Projeto

Este projeto foi desenvolvido como atividade prática da disciplina de **Data Science**, com o objetivo de aplicar conceitos de Machine Learning utilizando o dataset clássico do Titanic (Kaggle).

A aplicação permite que o usuário insira dados de um passageiro e receba em tempo real a previsão de sobrevivência, utilizando um modelo de **Random Forest** previamente treinado e salvo em formato `.pkl`.

---

## Preview da Aplicação

> Preencha os campos de idade, sexo, classe, acompanhantes e tarifa — e clique em **"Prever Sobrevivência"** para obter o resultado.

---

## Como Funciona

```
train.py  →  modelo_titanic.pkl  →  app.py  →  Previsão no Browser
```

1. **`train.py`** — lê o dataset, faz o pré-processamento e treina o modelo Random Forest
2. **`modelo_titanic.pkl`** — modelo salvo com `joblib`, pronto para uso sem novo treinamento
3. **`app.py`** — interface Streamlit que carrega o modelo e exibe as previsões em tempo real

---

## Estrutura do Projeto

```
titanic-streamlit/
├── app.py                  # Aplicação Streamlit (frontend + previsão)
├── train.py                # Script de treinamento do modelo
├── requirements.txt        # Dependências do projeto
├── models/
│   └── modelo_titanic.pkl  # Modelo treinado salvo
└── data/
    ├── train.csv           # Dataset de treino (Kaggle Titanic)
    ├── test.csv            # Dataset de teste
    └── gender_submission.csv
```

---

## Tecnologias Utilizadas

| Tecnologia | Função |
|---|---|
| Python 3.9+ | Linguagem base |
| Streamlit | Interface web interativa |
| Scikit-Learn | Treinamento do modelo (Random Forest) |
| Joblib | Salvamento e carregamento do `.pkl` |
| Pandas | Manipulação de dados |

---

## Como Executar Localmente

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/titanic-streamlit.git
cd titanic-streamlit
```

### 2. Instale as dependências

```bash
pip install -r requirements.txt
```

### 3. (Opcional) Retreine o modelo

> O modelo já está salvo em `models/modelo_titanic.pkl`. Pule esta etapa se não quiser retreinar.

```bash
python train.py
```

### 4. Execute a aplicação

```bash
streamlit run app.py
```

Acesse em: [http://localhost:8501](http://localhost:8501)

---

## Campos do Formulário

| Campo | Descrição |
|---|---|
| **Idade** | Idade do passageiro (0–100) |
| **Sexo** | Masculino ou Feminino |
| **Classe** | 1ª, 2ª ou 3ª classe do navio |
| **Irmãos/Cônjuges** | Número de irmãos ou cônjuges a bordo |
| **Pais/Filhos** | Número de pais ou filhos a bordo |
| **Preço da Passagem** | Valor pago pela passagem (em libras) |

---

## Modelo de Machine Learning

- **Algoritmo:** Random Forest Classifier
- **Biblioteca:** `scikit-learn`
- **Features utilizadas:** `Pclass`, `Sex`, `Age`, `SibSp`, `Parch`, `Fare`
- **Pré-processamento:**
  - Valores nulos de `Age` e `Fare` preenchidos com a mediana
  - Coluna `Sex` convertida para binário (`male` → 0, `female` → 1)
- **Hiperparâmetros:** `n_estimators=100`, `random_state=42`

---

## requirements.txt

```
pandas
scikit-learn
streamlit
joblib
```

---

## Dataset

Dataset utilizado: [Titanic - Machine Learning from Disaster (Kaggle)](https://www.kaggle.com/competitions/titanic)

---