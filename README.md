# 📊 Análise de Estoque

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black) ![Power Query](https://img.shields.io/badge/Power%20Query-107C41?style=for-the-badge&logo=microsoft-excel&logoColor=white) ![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)

## 🎯 Sobre o Projeto

Este projeto tem como objetivo monitorar, analisar e otimizar a gestão de estoques de diferentes unidades e categorias de produtos.
Com o uso do Power BI, foi construído um dashboard interativo que permite acompanhar métricas de desempenho, identificar produtos em falta e apoiar a tomada de decisão estratégica.

### 🏢 **Contexto de Negócio**

- **Volume de Dados**: Controle de **229 mil unidades** distribuídas em múltiplas categorias
- **Valor Financeiro**: Monitoramento de **R$ 7 milhões** em ativos de estoque
- **Performance Operacional**: Giro de estoque de **2,52** com taxa de ruptura controlada em **6,5%**
- **Cobertura Multi-Regional**: Análise integrada de 4 unidades estratégicas (Canção, Colina, Flores, Garoa)

## 🖼️ Visualizações do Dashboard

### Página Principal

![Dashboard Principal](/reports/exports/images/slide1.png)

### Página Detalhada - Análise por Unidade

![Análise Detalhada](/reports/exports/images/slide2.png)

## 🌐 Dashboard Online

[![Acessar Dashboard Power BI](https://img.shields.io/badge/🔗%20Acessar%20Dashboard%20Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://app.powerbi.com/view?r=eyJrIjoiMmFhYmU5N2UtZTVkNS00YmUyLTg4ZmQtMDdhZjRlNzI1Y2U0IiwidCI6IjdlYmVmODBjLTEwMjctNDEyOS1iNDg0LWNjZjJiZDNmZDU4ZiJ9&pageName=ReportSection)

## 💡 Insights e Benefícios

- Identificação dos Top 5 produtos por giro, facilitando foco em itens de maior saída

- Monitoramento de produtos fora de estoque com data da ruptura

- Comparativo entre unidades de negócio, permitindo detectar gargalos e boas práticas

- Análise de custo médio mensal, auxiliando na negociação com fornecedores

- Redução de perdas e otimização da alocação de capital no estoque

## 📁 Estrutura do Projeto

```text
📁 analise_estoque_powerbi/
├── 📁 data/                              
│   └── raw/                                               # Dados brutos                         
│      └── bd_estoque.xlsx                             
│ 
├── 📁 reports/                                           # Relatórios e análises
│   ├── powerbi/                                         
│   │   └── link_estoque_v1.txt         
│   └── exports/                                           # Arquivos exportados
│       └── images/
│           ├── slide1.png                                 # Capturas de Tela
│           └── slide2.png                      
│
└── 📄 README.md                                           # Documentação do projeto
```

## 🛠️ Tecnologias Utilizadas

- **Excel**: Fonte de dados estruturada (bd_estoque.xlsx)
- **Power Query**: ETL (Extract, Transform, Load) e transformação de dados
- **Power BI Desktop**: Desenvolvimento do dashboard e modelagem de dados
- **DAX (Data Analysis Expressions)**: Criação de medidas calculadas e KPIs
- **Power BI Service**: Publicação e compartilhamento online do dashboard

## 📋 Recomendações Estratégicas

### **Ações Imediatas**

1. **Reposição Urgente**: Priorizar produtos com estoque zero
2. **Revisão de Política**: Analisar produtos com baixo giro
3. **Otimização de Compras**: Focar em produtos TOP 5 com alta rotatividade

### **Melhorias de Processo**

1. **Automatização**: Implementar alertas automáticos para produtos próximos da ruptura
2. **Análise Preditiva**: Desenvolver modelos de previsão de demanda baseados no histórico
3. **Integração**: Conectar com sistemas ERP para atualizações automáticas e frequentes
