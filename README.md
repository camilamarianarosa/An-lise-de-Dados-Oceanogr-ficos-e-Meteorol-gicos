# 📊 Plotes Básicos e Estatísticas com Matplotlib

Projeto desenvolvido durante o curso de Python para Oceanografia.  
O objetivo é explorar as principais ferramentas de visualização de dados do **matplotlib**,
aplicadas a dados numéricos simples e a dados oceanográficos reais da **Boia de Santos (PNBOIA)**.

Os tipos de gráficos abordados incluem:

- Gráficos de linha e dispersão
- Gráficos de barras (verticais e horizontais)
- Gráficos de pizza (Pie chart) e rosca (Donut chart)
- Histogramas
- Subplots
- Funções trigonométricas (seno e cosseno)

---

## 🎯 Objetivo

- Compreender os fundamentos da biblioteca **matplotlib**
- Customizar gráficos com cores, estilos, títulos, legendas e anotações
- Aplicar visualizações a dados oceanográficos reais (Altura Significativa de Ondas - Hs)
- Identificar padrões temporais e dados faltantes (NaN) por meio de gráficos
- Salvar figuras em formato `.png`

---

## 🗂️ Estrutura do Notebook

### 1. Plotes Básicos
Introdução ao `plt.plot()` com listas ordenadas e desordenadas.

### 2. Cores e Estilo dos Plotes
Customização de marcadores, cores, espessura de linha, títulos, rótulos de eixos,
limites, grade, legenda e anotações com `plt.text()` e `bbox`.

### 3. Gráfico de Barras
Criação de gráficos de barras verticais e horizontais com dados de preferência de cores,
incluindo customização de cores por barra e sobreposição de grade com `zorder`.

### 4. Gráfico de Pizza (Pie Chart)
Geração de gráficos de pizza com destaque de fatias (`explode`), sombra,
porcentagem automática e legenda externa.  
Inclui também um **gráfico de rosca (Donut)** anotado com ingredientes de receita.

### 5. Histograma
Representação de distribuição de frequências com controle de número de bins
e intervalo de classes definido manualmente com `np.arange`.

### 6. Subplots
Uso de `plt.subplots()` para exibir múltiplos gráficos em uma mesma figura,
exemplificado com as funções trigonométricas **seno** e **cosseno**.

### 7. Gráfico dos Dados da Boia
Aplicação prática com dados reais da **Boia de Santos (PNBOIA)**:
- Verificação e visualização de dados NaN por ano e por variável
- Série temporal da Altura Significativa de Ondas (Hs) com linha de média
- Destaque de período específico com `axvspan`
- Série temporal de Pressão Atmosférica com linhas de máximo, média e mínimo

---

## 📐 Estatísticas Descritivas

- Medidas de tendência central: média simples, média ignorando NaN (`np.nanmean`), média ponderada
- Medidas de variabilidade: variância e desvio padrão (amostral e populacional)
- Descrição estatística completa com `scipy.stats.describe` e `pandas.describe()`
- Análise de percentis específicos (5%, 25%, 50%, 75%, 90%, 95%, 99%)

---

## 🗃️ Dados Utilizados

| Fonte | Período | Frequência |
|---|---|---|
| Boia de Santos (PNBOIA) | 2011 – 2018 | Horária |

**Variáveis analisadas:** Hs (m), Wmax, Tp, Dm, Wspd, Wdir, Pres, entre outras.

---

## 🛠️ Ferramentas Utilizadas

- Python
- pandas
- numpy
- matplotlib
- scipy

---

## ✍️ Autora

**Camila Mariana** – Graduação em Oceanografia (UERJ)
