# DataReport ETFs B3

> **Automated ETF Report Generator for B3**

O **DataReport** é uma ferramenta CLI desenvolvida em Python para gerar relatórios automatizados de **cotações de ETFs da B3**, seguindo o padrão **ELT** (Extract, Load, Transform) com **Data Lake** persistente.

O projeto foi desenvolvido com foco em **Data Engineering, Data Quality e Data Analytics**, permitindo analisar cotações de ETFs com validação de qualidade, métricas financeiras e relatórios PDF profissionais.

---

## Sumário

* [Visão Geral](#visão-geral)
* [Principais Recursos](#principais-recursos)
* [Stack Tecnológica](#stack-tecnológica)
* [Arquitetura ELT](#arquitetura-elt)
* [Pipeline de Processamento](#pipeline-de-processamento)
* [Quality Checks](#quality-checks)
* [Quality Score](#quality-score)
* [Analytics](#analytics)
* [Visualizações](#visualizações)
* [Relatório PDF](#relatório-pdf)
* [Data Lake](#data-lake)
* [Modo Offline](#modo-offline)
* [CLI](#cli)
* [Instalação](#instalação)
* [Estrutura do Projeto](#estrutura-do-projeto)
* [Testes](#testes)
* [Roadmap](#roadmap)
* [Licença](#licença)

---

# Visão Geral

Em pipelines de dados financeiros, a qualidade das cotações é essencial para análises confiáveis.

O DataReport foi criado para automatizar esse processo:

```text
                    DATAREPORT

Extract            Load              Transform
───────────────────────────────────────────────
API B3 / Static → Data Lake       → Quality Checks
                  (Parquet files) → Analytics (KPIs)
                                   → Charts
                                   → PDF Report
```

O objetivo é fornecer uma visão consolidada sobre:

* qualidade dos dados;
* cotações atuais dos ETFs;
* variação e volume negociado;
* principais KPIs financeiros;
* problemas encontrados;
* recomendações de melhoria.

---

# Principais Recursos

## Ingestão de dados

* Busca via API B3 (brapi.dev).
* Modo offline com dados estáticos.
* Fallback automático (API → Static).
* Suporte a JSON e TXT para listas de ETFs.

## Data Quality

O sistema executa verificações automatizadas para identificar:

* valores nulos;
* registros duplicados;
* tipos de dados incorretos;
* valores fora de intervalos esperados;
* violações do schema.

## Analytics

O DataReport calcula métricas financeiras:

* preço médio;
* faixa de preço (min/max);
* retorno médio;
* melhor/pior performance;
* volume total/médio;
* ETFs em alta/baixa;
* categoria dominante.

## Visualizações

O sistema gera automaticamente gráficos:

* comparação de preços;
* ranking de performance;
* análise de volume;
* distribuição de preços;
* top/bottom performers;
* resumo por categoria.

## Relatório PDF

Todos os resultados são consolidados em um relatório PDF contendo:

* capa com resumo;
* tabela de cotações;
* quality score;
* KPIs financeiros;
* gráficos;
* recomendações.

---

# Stack Tecnológica

| Categoria | Tecnologia | Função |
|-----------|------------|--------|
| 🐍 Linguagem | Python 3.10+ | Desenvolvimento principal |
| 📊 Data Processing | pandas | Manipulação dos dados |
| 📈 Visualização | matplotlib | Geração de gráficos |
| 📑 PDF | ReportLab | Geração dos relatórios |
| ⚡ CLI | Click | Interface de linha de comando |
| ⚙️ Configuração | YAML | Configuração do pipeline |
| 🗄️ Data Lake | PyArrow | Armazenamento Parquet |
| 🧪 Testes | pytest | Testes automatizados |

---

# Arquitetura ELT

O projeto segue o padrão **ELT** (Extract, Load, Transform):

```text
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│     EXTRACT      │     │      LOAD       │     │    TRANSFORM    │
├─────────────────┤     ├─────────────────┤     ├─────────────────┤
│ • API B3        │ ──▶ │ • Parquet files │ ──▶ │ • Quality checks│
│ • Dados Offline │     │ • Data Lake     │     │ • KPIs          │
│ • JSON/CSV      │     │ • data/raw/     │     │ • Charts        │
└─────────────────┘     └─────────────────┘     │ • PDF Report    │
                                                └─────────────────┘
```

## Vantagens do ELT

* Dados brutos preservados no lake.
* Re-processamento sem buscar novamente da API.
* Flexível para novas transformações.
* Histórico completo de cotações.

---

# Pipeline de Processamento

O processamento completo segue seis etapas principais.

## 1. Extract

Busca dados via API ou modo offline:

```bash
datareport --top --static
```

## 2. Load

Dados são salvos no Data Lake (Parquet):

```text
data/raw/etf_quotes/2026/09/16/quotes_143022.parquet
```

## 3. Quality Checks

```text
                    Dataset
                       │
       ┌───────────────┼───────────────┐
       ▼               ▼               ▼
     Nulls         Duplicates        Schema
       │               │               │
       └───────────────┼───────────────┘
                       │
                       ▼
                   Validity
                       │
                       ▼
                Quality Results
```

## 4. Scoring

```text
Completeness ──────── 30%
Validity ──────────── 30%
Uniqueness ────────── 20%
Consistency ───────── 20%
```

## 5. Analytics

Cálculo de KPIs financeiros e estatísticas.

## 6. PDF Report

Geração do relatório final.

---

# Quality Checks

O DataReport possui quatro categorias principais de validação.

## Null Check

Analisa valores ausentes por coluna.

## Duplicate Check

Identifica registros duplicados.

## Schema Check

Compara tipos reais com tipos esperados.

## Validity Check

Verifica regras de validade (preços, volumes, etc).

---

# Quality Score

A pontuação varia entre **0 e 100**.

| Score | Status | Interpretação |
|------:|--------|---------------|
| ≥ 80 | ✅ APROVADO | Dados confiáveis |
| 50–79 | ⚠️ APROVADO COM RESSALVAS | Requer revisão |
| < 50 | ❌ REPROVADO | Problemas graves |

---

# Analytics

Métricas financeiras calculadas automaticamente:

* **Preço Médio** — Média dos preços atuais
* **Faixa de Preço** — Min e max dos preços
* **Retorno Médio** — Média das variações percentuais
* **Melhor/Pior Performance** — ETFs com maior e menor variação
* **Volume Total/Médio** — Volume negociado
* **ETFs em Alta/Baixa** — Contagem de positivos e negativos
* **Maior Volume** — ETF com maior liquidez
* **Categoria Dominante** — Tipo predominante

---

# Visualizações

O relatório inclui:

* **Comparação de Preços** — Barras com preços atuais
* **Ranking de Performance** — Barras horizontais ordenadas por retorno
* **Análise de Volume** — Top ETFs por volume negociado
* **Distribuição de Preços** — Histograma dos preços
* **Top/Bottom Performers** — Painel lado a lado dos destaques
* **Resumo por Categoria** — Pizza com distribuição por tipo

---

# Relatório PDF

O PDF é dividido em seções:

1. **Capa** — Resumo executivo
2. **Cotações** — Tabela com todos os ETFs
3. **Qualidade** — Resultados das validações
4. **Score** — Quality Score geral
5. **Analytics** — KPIs e estatísticas
6. **Gráficos** — Visualizações geradas
7. **Recomendações** — Insights e ações

---

# Data Lake

O projeto utiliza um **Data Lake** com arquivos Parquet para armazenamento persistente.

## Estrutura

```text
data/
├── raw/
│   └── etf_quotes/
│       └── 2026/
│           └── 09/
│               └── 16/
│                   └── quotes_143022.parquet
└── processed/
    └── kpis/
        └── 2026/
            └── 09/
                └── 16/
                    └── kpis_143022.parquet
```

## Uso

```python
from datareport.storage import DataLakeStorage

storage = DataLakeStorage()

# Carregar últimas cotações
df = storage.load_latest_quotes()

# Histórico de preços
history = storage.get_price_history("BOVA11", days=30)
```

---

# Modo Offline

O DataReport pode funcionar completamente offline:

```bash
# Forçar modo offline
datareport --top --static
```

### Vantagens

* Sem necessidade de API
* Sem token necessário
* Dados estáveis para testes
* Fallback automático

### Dados incluídos (31 ETFs)

| Categoria | ETFs |
|-----------|------|
| Renda Variável | BOVA11, BOVV11, IVVB11, SMAL11, PIBB11, XBOV11, BRAX11, BRAZ11 |
| Criptomoedas | HASH11, BITH11, QETH11, QBTC11, ETHE11, BITC11 |
| Renda Fixa | LFTS11, LFTB11, LFTI11, IMAB11, IRFM11 |
| Commodities | GOLD11, SLVR11, OURO11 |
| Internacional | WRLD11, ACWI11, NASD11, EURP11 |
| Setoriais | FIND11, ISUS11, ELAS11, FOOD11, TECK11 |

---

# CLI

## Opções

| Flag | Descrição | Default |
|------|-----------|---------|
| `--tickers`, `-t` | Lista de tickers separados por vírgula | - |
| `--list`, `-l` | Arquivo com lista de tickers (JSON ou TXT) | - |
| `--top` | Usa lista dos top ETFs mais negociados | - |
| `--output`, `-o` | Diretório de saída | `reports/` |
| `--config`, `-c` | Arquivo de configuração YAML | `config/config.yaml` |
| `--static` | Usa dados offline (sem API) | - |
| `--save` | Salva dados no Data Lake (Parquet) | - |
| `--lake-path` | Caminho customizado do Data Lake | `data/` |

## Exemplos

```bash
# Top ETFs (offline)
datareport --top --static

# Top ETFs (tenta API, fallback offline)
datareport --top

# Salvar no Data Lake
datareport --top --save

# Tickers específicos
datareport -t BOVA11,IVVB11,HASH11

# Lista de arquivo
datareport -l data/etfs_b3.json
```

---

# Instalação

## Requisitos

* Python 3.10+
* pip
* Git

## Clone

```bash
git clone https://github.com/DrkCde15/DataReport.git
cd DataReport
```

## Ambiente Virtual

```bash
python3 -m venv .venv
source .venv/bin/activate
```

## Instalação

```bash
pip install -e .
```

## Com Data Lake (opcional)

```bash
pip install -e ".[storage]"
```

---

# Estrutura do Projeto

```text
DataReport/
│
├── pyproject.toml
├── README.md
├── LICENSE
│
├── config/
│   └── config.yaml
│
├── data/
│   ├── etfs_b3.json
│   ├── raw/
│   └── processed/
│
├── src/datareport/
│   │
│   ├── main.py
│   │
│   ├── ingestion/
│   │   ├── b3_fetcher.py
│   │   └── static_etfs.py
│   │
│   ├── storage/
│   │   └── data_lake.py
│   │
│   ├── quality/
│   │   ├── nulls.py
│   │   ├── duplicates.py
│   │   ├── schema.py
│   │   ├── validity.py
│   │   └── scoring.py
│   │
│   ├── analytics/
│   │   └── kpis.py
│   │
│   ├── visualization/
│   │   └── charts.py
│   │
│   └── reporting/
│       └── pdf_generator.py
│
├── scripts/
│   └── list_etfs_b3.py
│
└── tests/
    ├── test_b3_fetcher.py
    ├── test_static_etfs.py
    ├── test_data_lake.py
    ├── test_etf_kpis.py
    ├── test_etf_charts.py
    └── test_etf_pdf.py
```

---

# Testes

```bash
# Executar todos os testes
pytest tests/ -v

# Executar com coverage
pytest tests/ --cov=datareport
```

**142 testes automatizados.**

---

# Roadmap

## v2.0 — MVP ETFs

* [x] CLI
* [x] B3 API integration
* [x] Modo offline (static data)
* [x] Quality checks
* [x] Quality score
* [x] Analytics (KPIs)
* [x] Charts
* [x] PDF generation
* [x] YAML configuration
* [x] Automated tests

## v2.1 — Data Lake (ELT)

* [x] Data Lake com Parquet
* [x] Persistência de dados
* [x] Histórico de cotações
* [x] JSON para listas de ETFs

## v2.2 — Análise Técnica

* [ ] Médias móveis
* [ ] RSI
* [ ] Bollinger Bands
* [ ] Análise de tendência

## v3.0 — Dashboard

* [ ] Dashboard web interativo
* [ ] Gráficos interativos
* [ ] Filtros avançados

## v4.0 — Alertas

* [ ] Alertas de preço por e-mail
* [ ] Notificações push
* [ ] Webhooks

## v5.0 — Backtesting

* [ ] Backtesting de estratégias
* [ ] Simulação de portfólio
* [ ] Métricas de risco

---

# Filosofia do Projeto

### 1. Automatizar o que é repetitivo

Análises de cotações não deveriam depender de verificações manuais.

### 2. Detectar problemas cedo

Quanto mais cedo um problema é identificado, menor o custo para corrigi-lo.

### 3. Transformar dados em métricas

Um score facilita o acompanhamento da qualidade ao longo do tempo.

### 4. Produzir resultados compreensíveis

O relatório deve explicar o impacto e possíveis ações.

### 5. Ser simples de executar

```bash
datareport --top --static
```

---

# Contribuição

Contribuições são bem-vindas.

1. Fork
2. Crie uma branch (`git checkout -b feature/nova-feature`)
3. Desenvolva
4. Execute os testes (`pytest tests/ -v`)
5. Commit (`git commit -m "Adiciona nova feature"`)
6. Push (`git push origin feature/nova-feature`)
7. Pull Request

---

# License

O DataReport é distribuído sob a licença **MIT**.

---

# Autor

**Júlio César Santana**

Projeto desenvolvido como parte do portfólio de **Data Engineering, Data Quality e Analytics**.

GitHub: [https://github.com/DrkCde15](https://github.com/DrkCde15)

Repositório: https://github.com/DrkCde15/datareport-engine-etfs-B3