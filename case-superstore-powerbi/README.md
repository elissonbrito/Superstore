# 📊 Case 01 — Dashboard de Vendas Superstore

Dashboard analítico completo construído com Power BI sobre o dataset **Sample Superstore**, cobrindo modelagem de dados, medidas DAX e visualizações interativas.

---

## 🎯 Objetivo

Analisar o desempenho de vendas de uma rede de varejo americana entre 2014 e 2017, identificando padrões de receita, lucro e rentabilidade por categoria, região e cliente.

---

## 🗂️ Estrutura do Projeto

```
case-superstore-powerbi/
├── data/
│   └── Sample - Superstore.csv
├── prints/
│   ├── visao-geral.png
│   ├── analise-regiao.png
│   └── analise-produto.png
├── superstore.pbix
└── README.md
```

---

## 🔧 Ferramentas Utilizadas

- **Power BI Desktop** — modelagem, DAX e visualizações
- **Power Query (M)** — limpeza e transformação dos dados
- **DAX** — medidas calculadas e inteligência de tempo

---

## 🏗️ Modelagem de Dados

O modelo segue a arquitetura **Star Schema** com uma tabela fato central e dimensões ao redor:

| Tabela | Tipo | Descrição |
|---|---|---|
| `fVendas` | Fato | 9.994 transações de vendas |
| `dCliente` | Dimensão | ID, nome e segmento do cliente |
| `dCalendário` | Dimensão | Hierarquia completa de datas |
| `dEnvio` | Dimensão | Modalidades de envio |

---

## 📐 Medidas DAX

```dax
Receita Total = SUM(fVendas[Receita])

Lucro Total = SUM(fVendas[Lucro])

Margem de Lucro = DIVIDE([Lucro Total], [Receita Total])

Total Pedidos = DISTINCTCOUNT(fVendas[ID Pedido])

Ticket Médio = DIVIDE([Receita Total], [Total Pedidos])

Receita Mês Anterior = 
CALCULATE([Receita Total], DATEADD('dCalendário'[Date], -1, MONTH))

Crescimento MoM = 
DIVIDE([Receita Total] - [Receita Mês Anterior], [Receita Mês Anterior])
```

---

## 📋 Páginas do Dashboard

### 1. Visão Geral
KPIs principais, evolução mensal de receita e lucro, receita por categoria e distribuição por segmento de cliente.

### 2. Análise por Região
Ranking de estados por receita, comparativo entre regiões e tabela de top clientes com receita e lucro individual.

### 3. Análise por Produto
Desempenho por categoria e subcategoria, e tabela de produtos com prejuízo para identificar itens que precisam de atenção.

---

## 💡 Principais Insights

- **West é a região mais forte**, liderada por California — o estado com maior receita absoluta do portfólio
- **Furniture tem alta receita mas margem quase nula** — a categoria movimenta volume mas não gera lucro proporcional
- **Technology apresenta a melhor margem** entre as categorias, sendo a mais rentável do mix
- **Bookcases e Chairs** são as subcategorias com maior receita, mas Products como Tables e Bookcases apresentam prejuízo recorrente
- **Consumer responde por 52,95% da receita**, sendo o segmento dominante, seguido de Corporate (29,54%)
- Produtos de **Office Supplies concentram a maioria dos itens com prejuízo**, sugerindo política de precificação ou desconto excessivo

---

## 📁 Dataset

- **Fonte:** [Kaggle — Sample Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- **Período:** Janeiro 2014 a Dezembro 2017
- **Volume:** 9.994 linhas, 21 colunas originais

---

## 👤 Autor

**Élisson Conceição**  
Analista de Dados | Power BI · SQL · Python  
[LinkedIn](https://linkedin.com/in/seu-perfil) · [GitHub](https://github.com/seu-usuario)
