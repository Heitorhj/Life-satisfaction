<div align="center">

# 🌍 Life Satisfaction

### Dinheiro traz felicidade? Um modelo de Machine Learning tenta responder.

Mini-projeto de Machine Learning: regressão linear para prever satisfação de vida a partir do PIB per capita.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow?style=for-the-badge)

</div>

---

## 📌 Sobre o projeto

Países mais ricos são, em média, países mais satisfeitos com a vida? Este projeto usa **regressão linear** — um dos algoritmos mais clássicos do Machine Learning — para investigar essa relação e, a partir dela, **estimar o nível de satisfação de vida de um país conhecendo apenas o seu PIB per capita**.

A ideia é simples de propósito: um único dado de entrada, uma única previsão de saída, e um modelo que qualquer pessoa consegue visualizar e entender. É o ponto de partida perfeito para enxergar, sem distrações, como um modelo aprende a partir de exemplos.

## 🎯 A pergunta

> Dado o PIB per capita de um país que o modelo nunca viu, qual é o nível de satisfação de vida esperado para ele?

## 🧠 Como o modelo funciona

Cada país dos dados de treino é um exemplo com resposta conhecida:

| Papel | O que é | Neste projeto |
|---|---|---|
| **Feature (`X`)** | A informação de entrada | PIB per capita do país |
| **Rótulo (`y`)** | A resposta que queremos prever | Nível de satisfação de vida |
| **Instância** | Um exemplo de treino | Um país |

O modelo aposta que a relação entre PIB e satisfação pode ser resumida por uma reta:

```
satisfação prevista = θ₀ + θ₁ × PIB per capita
```

- **θ₀** é o ponto onde a reta começa;
- **θ₁** é a inclinação da reta — quanto a satisfação tende a subir quando o PIB sobe.

Durante o **treino**, o algoritmo testa retas e fica com aquela que deixa os erros de previsão, no conjunto dos países, os menores possíveis. Depois de treinado, **prever** é só aplicar a fórmula a um país novo.

## 🛠️ Tecnologias

- **Python** — linguagem do projeto
- **pandas** — leitura e manipulação dos dados em tabela
- **scikit-learn** — o modelo de regressão linear
- **Matplotlib** — visualização dos países e da reta aprendida

## ▶️ Como executar

> 🚧 O código está a caminho. Assim que ele for publicado neste repositório, os comandos abaixo rodam o projeto completo.

```bash
# 1. Clone o repositório
git clone https://github.com/Heitorhj/Life-satisfaction.git
cd Life-satisfaction

# 2. Instale as dependências
pip install pandas scikit-learn matplotlib

# 3. Rode o projeto
python main.py
```

## 📚 Conceitos praticados

- Aprendizado supervisionado
- Regressão linear simples
- Features, rótulos e instâncias de treino
- Ajuste de parâmetros (*fitting*)
- Previsão em dados novos (*predict*)
- Visualização de dados e do modelo

## ⚠️ Limitações

Este é um modelo simplificado, e entender onde ele erra faz parte do aprendizado:

- **Uma única feature.** Satisfação de vida depende de saúde, segurança, liberdade, relacionamentos e muito mais — nada disso entra no modelo.
- **Correlação não é causa.** A reta mostra uma associação entre PIB e satisfação; ela não prova que enriquecer um país deixa as pessoas mais felizes.
- **Extrapolação é perigosa.** Para um país muito mais rico ou muito mais pobre do que todos os países do treino, a reta é esticada para uma região sem dados — e a previsão pode sair até da escala de satisfação.

## 🚀 Próximos passos

- [ ] Publicar o código do modelo
- [ ] Adicionar o gráfico de dispersão com a reta aprendida
- [ ] Medir o erro do modelo em países de teste
- [ ] Experimentar novas features além do PIB
- [ ] Comparar com outros algoritmos de regressão

---

<div align="center">

Feito com ☕ e curiosidade por **[Heitor](https://github.com/Heitorhj)**

*Aprendendo Machine Learning um modelo de cada vez.*

</div>
