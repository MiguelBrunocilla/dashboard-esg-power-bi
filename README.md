# Centro de Comando ESG Global – Dashboard em Power BI

Dashboard em **Power BI** para acompanhar indicadores ambientais de uma empresa fictícia com 10 unidades em 10 países: **emissões de gases de efeito estufa, água e resíduos**, comparados com metas anuais.

> **Dados fictícios.** Todas as bases foram criadas para fins de estudo e não representam nenhuma empresa real.

## Objetivo

Reunir em um só painel os três temas ambientais mais cobrados em relatórios ESG e responder perguntas como:

- As emissões de cada unidade estão dentro da meta do ano? Em quais escopos elas se concentram?
- Quanto de água é captado em regiões de **alto risco hídrico** e quanto é reusado?
- Quanto resíduo vai para aterro e quanto é desviado (reciclagem, coprocessamento etc.)? Quanto custa cada destinação?

## Páginas do relatório

| Página | O que mostra |
|---|---|
| **Emissões** | Total de emissões (tCO2e) por escopo (1, 2 e 3), evolução mensal contra a meta, mapa por país com desvio da meta, custo de compensação (offset) e alertas de unidades acima da meta |
| **Recursos Hídricos** | Captação e reuso de água, taxa de reuso, consumo em áreas de alto risco hídrico e ranking das instalações |
| **Resíduos** | Resíduos gerados e perigosos, taxa de desvio de aterro (circularidade), destinação por país, custo total e custo médio por tonelada |

Todas as páginas têm filtros de período (ano e mês), país e fonte, e botões de navegação entre as páginas.

## Modelo de dados

Modelo em **esquema estrela**, com tabelas de dimensão (d) e de fato (f):

| Tabela | Tipo | Conteúdo |
|---|---|---|
| `dCalendario` | Dimensão | Datas de 2024 e 2025, com ano, mês e trimestre |
| `dUnidades` | Dimensão | 10 instalações, com país, região e nível de risco hídrico |
| `dCategorias_ESG` | Dimensão | Pilar (Emissões, Água, Resíduos), escopo e fonte |
| `fEmissoes` | Fato | tCO2e e custo de compensação por data, unidade e categoria |
| `fAgua` | Fato | Volume captado e reusado (m³) por data e unidade |
| `fResiduos` | Fato | Toneladas, método de destinação e custo de tratamento |
| `fMetas_ESG` | Fato | Meta anual (teto) por unidade e pilar |

## Principais medidas (DAX)

- **Emissões:** Total Emissões, Meta Ambiental, Desvio da Meta %, Status Emissões, Total Custo Offset USD
- **Água:** Total Captação Água m³, Total Reuso Água m³, Taxa Reuso Água %, Consumo Água Alto Risco m³
- **Resíduos:** Total Resíduos Gerados (t), Resíduos Perigosos (t), Taxa de Desvio de Aterro (Circularidade), Custo Total Resíduos USD, Custo Médio por Tonelada USD
- **Apoio:** texto do período selecionado e um visual de alertas em SVG

## Ferramentas

Power BI Desktop · DAX · Power Query · Excel

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `Centro de Comando ESG Global.pbix` | Relatório do Power BI (abra no Power BI Desktop) |
| `dados/` | As 7 bases em Excel usadas no modelo |

Para abrir com os dados, baixe o repositório e, se o Power BI pedir, aponte as fontes para os arquivos da pasta `dados/` (**Transformar dados → Configurações da fonte de dados**).

## Autor

**Miguel Brunocilla Santos** – estudante de Ciência e Tecnologia do Mar (UNIFESP)
Projeto feito para praticar o curso *Power BI Completo – do Básico ao Avançado* (Udemy).
[LinkedIn](https://www.linkedin.com/in/miguelbrunocilla/)
