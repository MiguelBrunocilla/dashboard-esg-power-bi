# Centro de Comando ESG Global – Dashboard em Power BI

Dashboard em **Power BI** para acompanhar indicadores ambientais de uma empresa fictícia com 10 unidades em 10 países: **emissões de gases de efeito estufa, água e resíduos**, comparados com metas anuais.

![Página Carbono](img/carbono.png)

> **Dados fictícios.** Todas as bases foram criadas para fins de estudo e não representam nenhuma empresa real.

## Objetivo

Reunir em um só painel os três temas ambientais mais cobrados em relatórios ESG e responder perguntas como:

- As emissões de cada unidade estão dentro da meta do ano? Em quais escopos elas se concentram?
- Quanto de água é captado em regiões de **alto risco hídrico** e quanto é reusado?
- Quanto resíduo vai para aterro e quanto é desviado (reciclagem, coprocessamento etc.)? Quanto custa cada destinação?

## Páginas do relatório

O painel tem três abas, com botões para navegar entre elas: **Carbono**, **Água** e **Resíduo**.

| Aba | O que mostra |
|---|---|
| **Carbono** | Emissões realizadas (tCO2e) contra o teto da meta, fontes de emissão por escopo (1, 2 e 3), evolução anual contra a meta, mapa por país com status em relação à meta, custo de compensação e um quadro de alertas e prioridades |
| **Água** | Captação total, consumo em áreas de alto risco hídrico, taxa de reuso, ranking de captação por instalação e evolução mensal de captação vs. reuso |
| **Resíduo** | Resíduos totais e perigosos, taxa de circularidade (desvio de aterro), destinação por tipo de material e por unidade, custo médio por tonelada e composição por periculosidade |

Todas as abas têm filtros de período e região, além de um filtro específico de cada tema (fonte de emissão, nível de risco hídrico ou tipo de material).

### Água

![Página Água](img/agua.png)

### Resíduo

![Página Resíduo](img/residuos.png)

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
| `img/` | Prints das três abas do painel |

Para abrir com os dados, baixe o repositório e, se o Power BI pedir, aponte as fontes para os arquivos da pasta `dados/` (**Transformar dados → Configurações da fonte de dados**).

## Autor

**Miguel Brunocilla Santos** – estudante de Ciência e Tecnologia do Mar (UNIFESP)
Projeto feito para praticar o curso *Power BI Completo – do Básico ao Avançado* (Udemy).
[LinkedIn](https://www.linkedin.com/in/miguelbrunocilla/)
