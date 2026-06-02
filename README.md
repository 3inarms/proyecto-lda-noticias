# 📰 Análisis de Tópicos en Noticias con LDA

**Proyecto de Big Data — Modelado de Tópicos No Supervisado**

## 📌 Descripción

Este proyecto aplica **Latent Dirichlet Allocation (LDA)** sobre un corpus de 5,000+ artículos de noticias para descubrir temas latentes que agrupan las noticias automáticamente, sin necesidad de etiquetas previas.

### Objetivo
Identificar y visualizar grupos temáticos subyacentes en un corpus periodístico utilizando técnicas de Procesamiento de Lenguaje Natural (NLP) y modelado de tópicos no supervisado.

## 🗂️ Estructura del Repositorio

```
proyecto-lda-noticias/
│
├── data/
│   ├── raw/                  # Datos originales sin procesar
│   └── processed/            # Datos limpios y preprocesados
│
├── notebooks/
│   ├── 01_EDA.ipynb          # Análisis Exploratorio de Datos
│   ├── 02_preprocessing.ipynb # Limpieza y preprocesamiento de texto
│   ├── 03_lda_model.ipynb    # Entrenamiento del modelo LDA
│   └── 04_visualization.ipynb # Gráficas y visualizaciones
│
├── models/
│   └── lda_model/            # Modelo LDA entrenado (gensim)
│
├── results/
│   ├── topics_words.csv      # Palabras por tópico
│   ├── coherence_scores.csv  # Puntuaciones de coherencia
│   └── wordclouds/           # Nubes de palabras por tópico
│
├── requirements.txt
└── README.md
```

## ⚙️ Instrucciones de Uso

### 1. Clonar el repositorio
```bash
git clone https://github.com/3inarms/proyecto-lda-noticias.git
cd proyecto-lda-noticias
```

### 2. Instalar dependencias
```bash
pip install -r requirements.txt
python -m spacy download es_core_news_sm
```

### 3. Ejecutar notebooks en orden
```bash
jupyter notebook
```
Ejecuta los notebooks numerados del 01 al 04 en secuencia.

## 📊 Resultados Principales

| Métrica | Valor |
|---------|-------|
| Número óptimo de tópicos | 8 |
| Coherencia (c_v) | ~0.55 |
| Corpus total de artículos | 5,000+ |

## 🛠️ Tecnologías Utilizadas

- **Python 3.10+**
- **Gensim 4.3.2** — Modelado LDA
- **NLTK / spaCy** — Preprocesamiento NLP
- **pyLDAvis** — Visualización intertópico
- **WordCloud** — Nubes de palabras
- **Matplotlib / Seaborn** — Gráficas
- **MongoDB** — Base de datos documental (NoSQL)

## 🔬 Algoritmo Principal

**LDA (Latent Dirichlet Allocation):**  
Modelo probabilístico generativo que asume que cada documento es una mezcla de tópicos, y cada tópico es una distribución de palabras. Se utiliza para descubrir la estructura temática latente del corpus.

## 📝 Conclusiones

Los resultados del modelo LDA permiten identificar grupos temáticos coherentes dentro del corpus periodístico. Los tópicos descubiertos reflejan las principales áreas de cobertura noticiosa: política, economía, deportes, tecnología, cultura, entre otros. La métrica de coherencia valida la calidad de los tópicos generados.

## ⚠️ Limitaciones

- La calidad del modelo depende fuertemente del preprocesamiento
- LDA asume una distribución de Dirichlet que puede no capturar todos los matices semánticos
- El número óptimo de tópicos requiere validación tanto cuantitativa como cualitativa

## 👤 Autor

**Einar Moreno** — einarmoreno832@gmail.com
