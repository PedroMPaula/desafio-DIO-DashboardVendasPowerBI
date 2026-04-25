# 📊 Desafio Power BI — Financial Sample Report

Projeto desenvolvido como parte do desafio prático do curso de Power BI. O objetivo é replicar páginas de um relatório usando a amostra financeira disponibilizada e criar uma terceira página com visuais de mapa e segmentação.

---

## 📄 Páginas do Relatório

### Página 1 — Visão Geral
Replicada a partir do modelo apresentado no curso. Contém:
- Gráfico de pizza
- Gráfico de área
- Gráfico de colunas agrupadas
- Segmentação de dados (slicer)

### Página 2 — Detalhes
Replicada a partir do modelo apresentado no curso. Contém:
- Cartões de métricas (cards)
- Gráfico de pizza
- Dois gráficos de colunas agrupadas

### Página 3 — Mapas & Segmentos *(criada no desafio)*
Página criada de forma independente, composta por:

| Visual | Tipo | Campos utilizados |
|---|---|---|
| Vendas por País | Mapa | Localização: `Country` · Tamanho: `SUM(Sales)` · Tooltip: `SUM(Units Sold)` |
| Lucro por País | Mapa | Localização: `Country` · Tamanho: `SUM(Profit)` |
| Lucro por Segmento | Pizza | Legenda: `Segment` · Valores: `SUM(Profit)` |

---

## 🗂️ Dataset

O relatório utiliza a tabela `financials` da amostra financeira do Power BI, com os seguintes campos principais:

- `Country` — país de venda
- `Segment` — segmento de mercado (Government, Midmarket, Enterprise, etc.)
- `Sales` — receita de vendas
- `Profit` — lucro
- `Units Sold` — unidades vendidas

---

## 💡 Destaques Técnicos

**Dicas de ferramenta (tooltips)**
No visual *Vendas por País*, o campo `Units Sold` foi adicionado como dica de ferramenta. Ele não aparece diretamente no mapa, mas é exibido ao passar o cursor sobre cada país, enriquecendo a análise sem poluir o visual.

**Nomenclatura dos visuais**
Os títulos de todos os visuais foram personalizados para refletir claramente o contexto do dado exibido, seguindo boas práticas de legibilidade em relatórios.

**Disposição dos visuais**
Os dois mapas ocupam a parte superior da página (lado a lado), enquanto o gráfico de pizza fica centralizado na parte inferior, facilitando a leitura comparativa entre regiões e segmentos.

---

## 🚀 Como Abrir

1. Instale o [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (gratuito)
2. Abra o arquivo `desafio.pbix`
3. Navegue pelas três páginas usando as abas na parte inferior

---

## 📤 Publicação

O relatório foi publicado no Power BI Service e exportado como suplemento para PowerPoint.  
Caso não haja acesso ao Power BI Service, o arquivo `.pbix` pode ser compartilhado diretamente.

---

## 🛠️ Ferramentas

- Power BI Desktop
- Power BI Service *(para publicação)*
