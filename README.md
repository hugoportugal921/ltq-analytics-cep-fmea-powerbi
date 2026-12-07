# LTQ Analytics — Análise Estatística, CEP, PFMEA, 5W2H & Power BI

[![Abrir no Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hugoportugal921/ltq-analytics-cep-fmea-powerbi/blob/main/analise_estatistica_ltq_colab.ipynb)

Projeto de portfólio **Lean Six Sigma Green Belt (DMAIC)** e **Business Intelligence** aplicado a um **Laminador de Tiras a Quente (LTQ)**, cobrindo toda a rota produtiva: Forno de Reaquecimento, Descarepação, Laminadores Desbastadores (R1–R2), Acabadores (F1–F7), Mesa de Resfriamento Laminar / Secagem e Bobinamento.

## Links Rápidos
- **Dashboard Interativo (GitHub Pages):** [Abrir LTQ Analytics](https://hugoportugal921.github.io/ltq-analytics-cep-fmea-powerbi/)
- **Relatório Técnico Completo (PDF):** [relatorio_tecnico_ltq_dmaic.pdf](./relatorio_tecnico_ltq_dmaic.pdf)
- **Base de Dados Star Schema para Power BI (.xlsx):** [projeto_ltq_powerbi_base.xlsx](./projeto_ltq_powerbi_base.xlsx)
- **Análise Estatística em Python (Google Colab):** [analise_estatistica_ltq_colab.ipynb](./analise_estatistica_ltq_colab.ipynb)

## Principais Entregas Técnicas
- **Base Simulada Consistente:** 180 bobinas (Jan–Jun 2026) em 4 graus de aço (**SAE 1008**, **SAE 1020**, **ASTM A36** e **API 5L X60**), com limites de especificação (LIE/LSE) diferenciados por grau.
- **CEP & Capabilidade:** Cartas de controle **I-MR** e **X-Barra**, índices **Cp / Cpk** dinâmicos, teste de normalidade Shapiro-Wilk e Pareto de não conformidades.
- **Inferência & Modelagem:** **ANOVA One-Way** por turno (`p = 0,0207` na umidade de secagem) e por grau de aço, além de **Regressão Linear** entre temperatura de acabamento e força de laminação (`R² = 0,758`) e Regressão Logística para probabilidade de refugo.
- **PFMEA & Plano 5W2H:** 12 modos de falha críticos mapeados (redução projetada de **70,5%** no NPR) integrados a um plano de ação 5W2H com controle de orçamento e status.
- **Confiabilidade de Laminadores:** Monitoramento de OEE, Disponibilidade, MTBF e desgaste de cilindros nas cadeiras R1–R2 e F1–F7.
