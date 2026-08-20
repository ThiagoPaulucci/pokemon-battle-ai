# Pokémon Battle AI — Machine Learning & Reinforcement Learning

Projeto de estudo em Inteligência Artificial aplicado ao universo Pokémon. O notebook reúne três experimentos diferentes sobre atributos, classificação e batalhas: classificação de tipo com Random Forest, previsão sintética de vencedor e um ambiente simples de batalha treinado com Q-Learning.

> O objetivo do projeto é explorar técnicas de Machine Learning e Reinforcement Learning em um problema lúdico, deixando claras as limitações metodológicas de cada experimento.

## Experimentos

### 1. Classificação de tipo com Random Forest

O primeiro experimento tenta prever o `Type 1` de um Pokémon a partir de seus atributos numéricos:

- HP
- Attack
- Defense
- Sp. Atk
- Sp. Def
- Speed
- Total

O modelo utiliza `RandomForestClassifier`, divisão treino/teste estratificada e validação cruzada.

**Resultado registrado no notebook:**

- acurácia no conjunto de teste: **22,5%**
- média de cross-validation: **21,75%**

A baixa acurácia é um resultado importante do experimento: os atributos numéricos, isoladamente, não são suficientes para separar bem as 18 classes de tipo Pokémon.

### 2. Previsão sintética de batalhas

O segundo experimento gera milhares de confrontos aleatórios entre Pokémon e utiliza diferenças de atributos como features:

- HP
- Attack
- Defense
- Sp. Atk
- Sp. Def
- Speed
- Total

O vencedor sintético é definido pelo maior valor de `Total`. Um Random Forest é então treinado para reproduzir essa regra.

O notebook registra **100% de acurácia** nesse experimento. Esse valor não deve ser interpretado como desempenho real em batalhas Pokémon: como o próprio rótulo de vencedor é calculado a partir do `Total` e `Total_diff` também é fornecido ao modelo, o problema possui forte relação determinística entre feature e target.

Este bloco funciona principalmente como demonstração de criação de dataset sintético, feature engineering e pipeline supervisionado.

### 3. Q-Learning em ambiente de batalha

O terceiro experimento implementa aprendizado por reforço sem redes neurais.

O agente possui três ações:

- ataque físico
- ataque especial
- ataque baseado em velocidade

O estado é uma discretização do HP dos dois Pokémon. A política utiliza exploração `epsilon-greedy`, e a Q-table é atualizada pela equação clássica do Q-Learning com taxa de aprendizado e fator de desconto.

O treinamento atual utiliza **5.000 episódios**. Depois do treinamento, o notebook executa uma batalha com exploração desativada (`epsilon = 0`) para demonstrar a política aprendida.

O notebook atual **não calcula uma taxa agregada de vitória para o Q-Learning**. Por isso, este README não apresenta uma porcentagem de acurácia para esse experimento.

## Tecnologias

- Python
- Pandas
- NumPy
- scikit-learn
- Random Forest
- Q-Learning
- Reinforcement Learning
- Google Colab / Jupyter Notebook

## Dataset

O arquivo `Pokemon.csv` contém atributos como:

- nome
- tipo primário e secundário
- HP
- Attack / Defense
- Sp. Atk / Sp. Def
- Speed
- Generation
- Legendary

O notebook também gera um relatório exploratório ordenando Pokémon por HP.

## Estrutura

```text
pokemon-battle-ai/
├── Pokemon.csv
├── Projeto_Pokemon_ML.ipynb
└── README.md
```

## Como executar

1. Clone o repositório ou abra o notebook no Google Colab.
2. Garanta que `Pokemon.csv` esteja no mesmo diretório do notebook.
3. Execute os experimentos individualmente.

> A primeira célula do notebook contém um comando antigo para descompactar `archive.zip`. Como o CSV já está versionado no repositório, essa etapa pode ser ignorada ao executar a versão disponível aqui.

## O que este projeto demonstra

- preparação e análise de dados com Pandas
- feature engineering
- classificação multiclasse
- avaliação com train/test split e cross-validation
- interpretação de feature importance
- geração de dados sintéticos para experimentação
- construção de um ambiente simples de Reinforcement Learning
- implementação manual de Q-table e política epsilon-greedy
- análise crítica de métricas e risco de data leakage

## Próximos passos

- criar um conjunto de batalhas baseado em regras independentes das features usadas no treinamento
- adicionar vantagem e resistência por tipo
- separar treinamento e avaliação do agente de Q-Learning
- medir taxa de vitória em milhares de episódios de teste
- adicionar curvas de recompensa por episódio
- comparar Q-Learning com políticas aleatória e heurística
- evoluir o ambiente para Deep Reinforcement Learning

## Autor

**Thiago Paulucci**  
Software & AI Engineering

---

Projeto desenvolvido para estudo e portfólio em Machine Learning e Inteligência Artificial.
