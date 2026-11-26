# 💳 Simulador de Aprovação de Crédito com Random Forest

Projeto Final de **Mineração de Dados** (UNEX). Site em Streamlit que simula a análise de crédito bancário usando **Random Forest**.

🔗 **Site:** https://blank-app-8v9vm72liol.streamlit.app/#tecnica-random-forest

> ⚠️ Resultado meramente simulado, não representa uma decisão bancária real. Todos os dados são fictícios.

## Como funciona
O usuário informa idade, renda mensal, crédito solicitado, score de crédito, tempo de emprego e dívidas mensais. O site retorna:
- a decisão (**aprovado** ou **reprovado**);
- a **probabilidade estimada** de aprovação (corte em 50%);
- os **3 fatores mais importantes**, comparando o valor informado com a mediana dos aprovados.

As entradas são validadas: renda e crédito devem ser maiores que zero, as dívidas não podem superar a renda e o tempo de emprego deve ser compatível com a idade.

## Dados (simulados)
Base de **500 registros** gerada por `gerar_dados.py` (semente fixa, reprodutível), salva em `data/credito.csv`.

| Variável | Como é gerada |
|---|---|
| `idade` | inteiro uniforme entre 18 e 70 |
| `renda_mensal` | distribuição log-normal, limitada entre R$ 1.500 e R$ 30.000 |
| `score_credito` | normal (média 600, desvio 130), limitado entre 0 e 1000 |
| `tempo_emprego` | cresce com a idade (≈ 0,45 ano por ano adulto) com variação, entre 0 e 40 anos e sempre menor que a idade − 16 |
| `dividas_mensais` | de 0% a 70% da renda |
| `valor_credito` | de 1 a 15 vezes a renda mensal |

**Rótulo `aprovado`:** uma pontuação soma pontos por score alto, renda alta e tempo de emprego (até 10 anos), e perde pontos por dívidas altas em relação à renda e por crédito alto em relação à renda anual. Soma-se **ruído aleatório** (normal, desvio 0,6) e aprova-se quem passa de um limite. O ruído impede que a regra seja perfeita e deixa o problema mais realista. Cerca de 35% dos registros são aprovados.

**Valores ausentes:** ~3% de `renda_mensal`, `tempo_emprego` e `dividas_mensais` são removidos de propósito, para exercitar o tratamento de dados.

## Modelo
- **Tratamento:** ausentes preenchidos com a mediana de cada coluna.
- **Divisão:** 80% treino e 20% teste, estratificada, `random_state=42`.
- **Algoritmo:** `RandomForestClassifier` com 200 árvores, profundidade máxima 8 e classes balanceadas.
- **Resultados no teste:** acurácia 82%, precisão 74%, recall 74%, F1-score 74%.
- **Importância das variáveis:** score (38%), renda (23%), crédito solicitado (12%), dívidas (11%), tempo de emprego (9%), idade (7%).

## Estrutura do repositório
| Arquivo | Função |
|---|---|
| `gerar_dados.py` | Script de simulação da base |
| `data/credito.csv` | Base de dados utilizada |
| `treino_modelo.ipynb` | Notebook de treino, com tratamento, avaliação e importâncias |
| `treinar_modelo.py` | Mesmo pipeline do notebook, em script |
| `modelo_credito.joblib` | Modelo treinado, carregado pelo site |
| `metricas.json` | Métricas e importâncias |
| `app.py` | Site Streamlit |
| `.streamlit/config.toml` | Tema do site |
| `requirements.txt` | Dependências |

## Como executar
```bash
pip install -r requirements.txt
python gerar_dados.py
python treinar_modelo.py
python -m streamlit run app.py
```
O site abre em `http://localhost:8501`. Opcional: criar um ambiente virtual antes com `python -m venv venv`.

## Limitações
- Os dados são simulados e o rótulo vem de uma regra criada por nós, então o modelo reaprende essa regra. Em um caso real seriam necessários dados históricos reais.
- Um sistema real de crédito exigiria análise de viés e justiça, transparência e conformidade com a LGPD.
- A importância das variáveis é global do modelo, não individual de cada pessoa.
- Os 3 fatores exibidos são sempre os mesmos; o que muda por pessoa é a comparação com a mediana dos aprovados.

## Declaração de uso de IA
Usamos a ferramenta de IA generativa **Claude (Anthropic)** para: estruturar o projeto, escrever o script de simulação e de treino, criar a interface do site, ajudar a resolver erros de ambiente e redigir a documentação. O código foi executado, testado e revisado pela dupla, e os dois integrantes sabem explicar as escolhas feitas.

## Autores
- Eduardo Valentin Lorenzo Oliveira
- Jamile Martins Coutrim

Sistemas de Informação, UNEX.
