<div align="center">

<img src="imagens/cafe.gif" alt="Café sendo coado" width="500">

<br>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![SHAP](https://img.shields.io/badge/SHAP-7B5EA7?style=for-the-badge)

</div>

# Do Grão à Xícara com Inteligência Artificial para Prever Cafés Excelentes e Mostrar ao Produtor o que Mais Pesa na Qualidade da Bebida

Projeto final do Bootcamp de Aprendizado de Máquina da LAMIA. O objetivo é classificar cafés arábica como excelentes (84 pontos ou mais na prova de xícara) usando apenas o que se sabe antes da prova, e mostrar com SHAP o que pesou na decisão do modelo.

---

## 📑 Sumário

- [Sobre o projeto](#-sobre-o-projeto)
- [Artigo de referência](#-artigo-de-referência)
- [Base de dados utilizada](#-base-de-dados-utilizada)

---

## ☕ Sobre o projeto

O projeto treina modelos que classificam cafés arábica em **bebida excelente** (84 pontos ou mais na prova de xícara) ou **não excelente**, usando só o que se sabe **antes** da prova: país, região, variedade, altitude, método de processamento, umidade e defeitos do grão.

**Tese:** a IA pode funcionar como uma triagem para o produtor, apontando quais lotes têm mais chance de serem excelentes e quais fatores pesaram nessa sugestão. Quem dá a nota oficial continua sendo o provador (Q-grader).

**Centro da entrega:** o **SHAP**, que mostra quais fatores levaram o modelo a cada sugestão. A comparação entre os três experimentos (modelos clássicos com PCA, rede neural com *embeddings* e modelos de árvores) é o caminho até ele.

> ⚠️ **Aviso:** a estimativa do modelo **não substitui** a prova de xícara.

---

## 📚 Artigo de referência

Teran, E. (2024). *Enhancement of Coffee Quality Attributes by Combining Processing Methods and Varieties*. **Beverages**, 10(1), 10. [DOI: 10.3390/beverages10010010](https://doi.org/10.3390/beverages10010010)

O artigo estudou a mesma base, a do Coffee Quality Institute, com estatística clássica (modelos lineares mistos e correlação de Spearman). Ele mostrou, por exemplo, que a Etiópia tem as maiores notas e que variedade e processamento mudam o resultado, mas descreve os grupos e não prevê a nota de um café novo.

Este projeto faz a mesma pergunta com aprendizado de máquina e usa o SHAP para mostrar, em cada previsão, o que pesou. Depois, os fatores encontrados são comparados com o que o artigo concluiu.

---

## 🗂️ Base de dados utilizada

**Coffee Quality Database**, uma base pública com avaliações de cafés arábica feitas pelo Coffee Quality Institute (CQI). As páginas de avaliação foram copiadas em janeiro de 2018 e a base foi publicada no GitHub e no Kaggle. É a mesma base usada no artigo de referência, e foi utilizado o arquivo arábica já limpo.

| 1.311 | 44 | 36 | 132 | 258 |
|:--:|:--:|:--:|:--:|:--:|
| cafés arábica | colunas | países | cafés do Brasil | excelentes (≈ 20%) |

Cada linha é um lote de café avaliado e a resposta vem da nota total da prova de xícara (de 59,8 a 90,6). A nota é transformada em sim ou não: **84 ou mais vira "excelente"** e abaixo disso vira "não excelente". Como só cerca de 20% dos cafés são excelentes, a base é desbalanceada.

### Uso das colunas

| Uso | Colunas |
|---|---|
| ✅ Entram no modelo | `Country.of.Origin`, `Region`, `Variety`, `Processing.Method`, `altitude_mean_meters`, `Moisture`, `Category.One.Defects`, `Category.Two.Defects`, `Quakers`, `Color` |
| 🎯 Alvo | `Total.Cup.Points` → 1 se ≥ 84, 0 se < 84 |
| 🚫 Fora (vazamento) | `Aroma`, `Flavor`, `Aftertaste`, `Acidity`, `Body`, `Balance`, `Uniformity`, `Clean.Cup`, `Sweetness`, `Cupper.Points` (a nota total é a soma delas, então o modelo só copiaria a resposta) |
| 🗑️ Fora (sem uso) | `Owner`, `Farm.Name`, `Lot.Number`, `Mill`, `ICO.Number`, `Company`, `Producer`, certificação, datas e contatos |

### Como baixar os dados

Os dados **não** estão neste repositório. Para obtê-los:

```python
import pandas as pd

url = "https://raw.githubusercontent.com/jldbc/coffee-quality-database/master/data/arabica_data_cleaned.csv"
df = pd.read_csv(url)
```

Outras fontes:

- Descrição das colunas: [github.com/jldbc/coffee-quality-database](https://github.com/jldbc/coffee-quality-database)
- Mesma base no Kaggle: [Coffee Quality Database from CQI](https://www.kaggle.com/datasets/volpatto/coffee-quality-database-from-cqi)
