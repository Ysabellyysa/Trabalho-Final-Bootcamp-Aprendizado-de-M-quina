<div align="center">

<img src="imagens/cafe.gif" alt="Café sendo coado" width="500">

</div>

## Do Grão à Xícara com Inteligência Artificial para Prever Cafés Excelentes e Mostrar ao Produtor o que Mais Pesa na Qualidade da Bebida

Projeto final do Bootcamp de Aprendizado de Máquina do **Lamia**  
Autora: **Marya Ysabella Colatino de Souza**

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ysabellyysa/Trabalho-Final-Bootcamp-Aprendizado-de-M-quina/blob/main/notebook%20projeto/Projeto_cafe_final.ipynb)

> ⚠️ **Aviso:** este modelo é uma **triagem** para ajudar o produtor a decidir quais lotes mandar primeiro para a prova de xícara. A estimativa **não substitui a prova nem o provador certificado**.

---

## Sobre o projeto

Só se sabe se um lote de café é excelente (nota **84 ou mais** na prova de xícara) depois da prova, que é cara, demorada e exige um provador certificado. O produtor não sabe antes quais lotes têm mais chance nem o que mais pesa na nota.

Este projeto treina um modelo que usa **só o que se sabe antes da prova** (país, variedade, método de processamento, cor, altitude, umidade e defeitos do grão) e, para cada lote, mostra:

- a **chance de ser excelente**;
- a **sugestão**: provar primeiro ou deixar com prioridade menor;
- os **fatores que mais pesaram** na sugestão, explicados com **SHAP**;
- o **aviso** de que a estimativa não substitui a prova de xícara.

## Pitch, relatório e slides

-  **Vídeo do pitch (2:58):** [Docs/Pitch - Do Grao a Xicara com IA.mp4](Docs/Pitch%20-%20Do%20Grao%20a%20Xicara%20com%20IA.mp4)
- **Relatório:** [Docs/Relatório 29 - Trabalho Final do Bootcamp](Docs/Relat%C3%B3rio%2029%20-%20Trabalho%20Final%20do%20Bootcamp%3A%20monte%20voc%C3%AA%20mesmo%20%28III%29.pdf)
- **Slides:** [Docs/Slides café.pdf](Docs/Slides%20caf%C3%A9.pdf)
- **Notebook:** [notebook projeto/Projeto_cafe_final.ipynb](notebook%20projeto/Projeto_cafe_final.ipynb)

## Resultados

Resultados do melhor modelo (**Random Forest**) no conjunto de teste, que foi usado uma única vez:

| Métrica | Meta | Resultado | Intervalo de 95% (bootstrap) | Atingiu? |
|---|---|---|---|---|
| ROC-AUC | ≥ 0,75 | **0,777** | 0,68 a 0,86 | ✅ |
| F1-macro | ≥ 0,65 | **0,662** | 0,58 a 0,73 | ✅ |
| Recall (excelente) | ≥ 0,60 | **0,583** | 0,41 a 0,75 | ❌ (ficou a 1 café da meta) |
| SHAP: fatores de cultivo/grão no top 5 | ≥ 3 de 5 | **4 de 5** | – | ✅ |

**Na prática:** provando primeiro os lotes com maior chance, o produtor encontra **18 dos 36 excelentes com só 20% das provas**, 2,5 vezes mais do que provando ao acaso.

<div align="center">
<img src="imagens/09_ganho_triagem.png" alt="Ganho da triagem no teste" width="420">
<img src="imagens/07_matriz_confusao.png" alt="Matriz de confusão no teste" width="380">
</div>

Outros resultados:

- **Teste no Brasil:** os 132 cafés brasileiros ficaram fora do treino. Neles, a AUC foi de **0,744**.
- **Peso do país:** um modelo só com o país chega a AUC de 0,708. Sem o país, a AUC cai de 0,734 para 0,698.
- **Vazamento de dados:** com as notas sensoriais (aroma, sabor, acidez…), a AUC vai a 1,000, porque a nota total é a soma delas. Por isso essas notas ficaram de fora.

Comparação dos experimentos na validação (AUC média):

| Experimento | Melhor modelo | AUC |
|---|---|---|
| E1 – Modelos clássicos (Regressão Logística, KNN, Árvore, SVM) | Regressão Logística | 0,711 |
| E2 – Redes neurais (MLP e rede com Embedding, em Keras) | MLP simples | 0,695 |
| E3 – Árvores (Random Forest e XGBoost, com GridSearchCV) | **Random Forest** | **0,737** |

O que mais pesou nas previsões (SHAP na validação):

<div align="center">
<img src="imagens/06_shap_validacao.png" alt="Importância dos fatores pelo SHAP" width="480">
</div>

## Estrutura do repositório

```
├── notebook projeto/
│   └── Projeto_cafe_final.ipynb      
├── Docs/
│   ├── Pitch - Do Grao a Xicara com IA.mp4   
│   ├── Relatório
│   └── Slides café.pdf           
├── archive/
│   └── arabica_data_cleaned.csv      
├── imagens/                          
├── modelos/
│   ├── random_forest_cafe.joblib     
│   └── info_modelo.json             
├── requirements.txt                  
└── README.md
```

## Base de dados

**Coffee Quality Database**, com avaliações de cafés arábica feitas pelo Coffee Quality Institute (coletadas em janeiro de 2018).

- 1.311 cafés de 36 países, dos quais 258 (cerca de 20%) são excelentes.
- Arquivo usado: `arabica_data_cleaned.csv` (há uma cópia na pasta [`archive/`](archive/)).
- Repositório da base e descrição das colunas: https://github.com/jldbc/coffee-quality-database
- Base no Kaggle: https://www.kaggle.com/datasets/volpatto/coffee-quality-database-from-cqi

O notebook lê a base direto do GitHub, então não precisa baixar nada:

```python
url = "https://raw.githubusercontent.com/jldbc/coffee-quality-database/master/data/arabica_data_cleaned.csv"
```

## Como usar

### Opção 1: Google Colab (mais fácil)

1. Clique no botão **Abrir no Colab** no topo desta página.
2. Vá em **Ambiente de execução > Executar tudo**.

Não precisa de GPU. O notebook roda inteiro em poucos minutos.

### Opção 2: no seu computador

```bash
# 1. Clone o repositório
git clone https://github.com/Ysabellyysa/Trabalho-Final-Bootcamp-Aprendizado-de-M-quina.git
cd Trabalho-Final-Bootcamp-Aprendizado-de-M-quina

# 2. (Opcional) Crie um ambiente virtual
python -m venv venv
source venv/bin/activate        # no Windows: venv\Scripts\activate

# 3. Instale as bibliotecas
pip install -r requirements.txt

# 4. Abra o notebook
jupyter notebook "notebook projeto/Projeto_cafe_final.ipynb"
```

### Usar o modelo já treinado (sem treinar de novo)

Rode a partir da pasta principal do repositório:

```python
import json
import joblib
import pandas as pd

modelo = joblib.load("modelos/random_forest_cafe.joblib")
info = json.load(open("modelos/info_modelo.json", encoding="utf-8"))

cafe = pd.DataFrame([{
    "Country.of.Origin": "Ethiopia",
    "Variety": "Other",
    "Processing.Method": "Washed / Wet",
    "Color": "Green",
    "altitude_mean_meters": 1900,
    "Moisture": 0.10,
    "Category.One.Defects": 0,
    "Category.Two.Defects": 2,
    "Quakers": 0,
}])

chance = modelo.predict_proba(cafe)[0, 1]
print(f"Chance de ser excelente: {chance:.0%}")
print("Sugestão:", "provar primeiro" if chance >= info["corte"] else "prioridade menor na fila")
print("Aviso: esta estimativa não substitui a prova de xícara.")
```

No notebook, a função `avaliar_cafe()` faz o mesmo e ainda mostra os fatores do SHAP que mais pesaram para aquele lote:

<div align="center">
<img src="imagens/12_tela_resultado.png" alt="Tela de resultado de um lote" width="480">
</div>

## Como o projeto foi feito

1. **Montagem da base:** seleção só das colunas conhecidas antes da prova. A nota total vira a resposta: 1 se for 84 ou mais, 0 se não for.
2. **Tratamento:**
   - remoção do café com nota 0 e do café sem país;
   - nomes padronizados;
   - 24 altitudes impossíveis (acima de 4.000 m ou abaixo de 100 m) transformadas em faltantes;
   - faltantes preenchidos dentro do pipeline: mediana nos números e "Desconhecido" no texto;
   - categorias com menos de 20 cafés agrupadas num grupo "raro";
   - one-hot nas categorias e StandardScaler nos números.
3. **Divisão:** os 132 cafés do Brasil foram separados como teste extra. Os outros 1.177 foram divididos em 70% treino, 15% validação e 15% teste, mantendo a proporção de excelentes, com validação cruzada de 5 partes no treino.
4. **Treino:** três grupos de modelos (E1, E2, E3), com `class_weight` para o desbalanceamento.
5. **Escolha:** o modelo foi escolhido pela ROC-AUC na validação. O corte de decisão (0,45) foi o de maior F1-macro entre os que mantinham recall ≥ 0,60.
6. **Teste final:** o Random Forest foi treinado de novo com treino e validação juntos e avaliado no teste uma única vez.
7. **Análise:** SHAP, bootstrap, teste no Brasil, versões com e sem país, demonstração do vazamento, árvore rasa com regras simples e comparação com o artigo de referência.

## ⚠️ Limitações

- **Base pequena e antiga:** são só 1.311 cafés, de 2018, e o teste tem só 36 excelentes. Por isso os intervalos de confiança são largos.
- **O país ainda pesa muito:** um modelo só com o país já chega a AUC de 0,708.
- **Valores faltantes:** de 11% a 20% em cor, altitude, variedade e processamento, tratados como "Desconhecido".
- **Países novos:** no Brasil a ordenação funcionou (AUC 0,744), mas o corte de 0,45 gerou muitos alarmes falsos. Para um país novo, o corte precisaria ser ajustado.
- O modelo é uma **triagem** e **não substitui a prova de xícara**.

## Tecnologias

Python · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · Keras · XGBoost · SHAP · joblib

## 📚 Referências

- Teran, E. (2024). *Enhancement of Coffee Quality Attributes by Combining Processing Methods and Varieties.* Beverages, 10(1), 10. https://doi.org/10.3390/beverages10010010
- Coffee Quality Database (Coffee Quality Institute, 2018): https://github.com/jldbc/coffee-quality-database
