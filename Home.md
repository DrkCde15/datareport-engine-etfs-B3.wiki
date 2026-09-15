<html><head></head><body><h1>DataReport</h1><blockquote><p><strong>Automated Data Quality &amp; Analytics Platform</strong></p></blockquote><p>O <strong>DataReport</strong> é uma ferramenta CLI desenvolvida em Python para automatizar processos de <strong>qualidade, validação e análise exploratória de dados</strong>, transformando arquivos CSV em relatórios PDF profissionais.</p><p>O projeto foi desenvolvido com foco em cenários de <strong>Data Engineering, Data Quality e Data Analytics</strong>, permitindo identificar problemas nos dados antes que eles sejam utilizados em análises, dashboards ou processos de negócio.</p><hr><h2>Sumário</h2><ul><li><p><a href="#vis%C3%A3o-geral">Visão Geral</a></p></li><li><p><a href="#principais-recursos">Principais Recursos</a></p></li><li><p><a href="#stack-tecnol%C3%B3gica">Stack Tecnológica</a></p></li><li><p><a href="#arquitetura">Arquitetura</a></p></li><li><p><a href="#pipeline-de-processamento">Pipeline de Processamento</a></p></li><li><p><a href="#quality-checks">Quality Checks</a></p></li><li><p><a href="#quality-score">Quality Score</a></p></li><li><p><a href="#status-dos-dados">Status dos Dados</a></p></li><li><p><a href="#analytics">Analytics</a></p></li><li><p><a href="#visualiza%C3%A7%C3%B5es">Visualizações</a></p></li><li><p><a href="#relat%C3%B3rio-pdf">Relatório PDF</a></p></li><li><p><a href="#configura%C3%A7%C3%A3o">Configuração</a></p></li><li><p><a href="#cli">CLI</a></p></li><li><p><a href="#instala%C3%A7%C3%A3o">Instalação</a></p></li><li><p><a href="#exemplos">Exemplos</a></p></li><li><p><a href="#estrutura-do-projeto">Estrutura do Projeto</a></p></li><li><p><a href="#testes">Testes</a></p></li><li><p><a href="#desenvolvimento">Desenvolvimento</a></p></li><li><p><a href="#tratamento-de-erros">Tratamento de Erros</a></p></li><li><p><a href="#extensibilidade">Extensibilidade</a></p></li><li><p><a href="#roadmap">Roadmap</a></p></li><li><p><a href="#contribui%C3%A7%C3%A3o">Contribuição</a></p></li><li><p><a href="#licen%C3%A7a">Licença</a></p></li></ul><hr><h1>Visão Geral</h1><p>Em pipelines de dados, problemas de qualidade podem gerar resultados incorretos, indicadores inconsistentes e decisões baseadas em informações inválidas.</p><p>O DataReport foi criado para automatizar uma etapa importante desse processo:</p><pre><code class="language-text">                    DATAREPORT

CSV
 │
 ▼
┌──────────────────────┐
│      INGESTION       │
│ Leitura + validação  │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│    QUALITY CHECKS    │
│ Nulls                │
│ Duplicates           │
│ Schema               │
│ Validity             │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│       SCORING        │
│      Score 0–100     │
└──────────┬───────────┘
           │
           ├──────────────────┐
           ▼                  ▼
┌──────────────────────┐  ┌──────────────────┐
│      ANALYTICS       │  │ RECOMMENDATIONS  │
│ KPIs + Estatísticas  │  │ Problemas + Ações│
└──────────┬───────────┘  └─────────┬────────┘
           │                        │
           └────────────┬───────────┘
                        ▼
              ┌────────────────────┐
              │     PDF REPORT     │
              │ Quality + Analytics│
              │ Charts + KPIs      │
              └────────────────────┘
</code></pre><p>O objetivo é fornecer uma visão consolidada sobre:</p><ul><li><p>qualidade dos dados;</p></li><li><p>completude;</p></li><li><p>validade;</p></li><li><p>unicidade;</p></li><li><p>consistência;</p></li><li><p>distribuição dos dados;</p></li><li><p>principais KPIs;</p></li><li><p>problemas encontrados;</p></li><li><p>recomendações de melhoria.</p></li></ul><hr><h1>Principais Recursos</h1><h2>Ingestão de dados</h2><ul><li><p>Leitura de arquivos CSV.</p></li><li><p>Detecção de encoding.</p></li><li><p>Validação inicial do arquivo.</p></li><li><p>Verificação de colunas esperadas.</p></li><li><p>Tratamento de arquivos inválidos.</p></li><li><p>Preparação dos dados para análise.</p></li></ul><h2>Data Quality</h2><p>O sistema executa verificações automatizadas para identificar:</p><ul><li><p>valores nulos;</p></li><li><p>registros duplicados;</p></li><li><p>tipos de dados incorretos;</p></li><li><p>valores fora de intervalos esperados;</p></li><li><p>formatos inválidos;</p></li><li><p>emails inválidos;</p></li><li><p>datas inconsistentes;</p></li><li><p>violações do schema.</p></li></ul><h2>Analytics</h2><p>O DataReport também realiza análises sobre o dataset:</p><ul><li><p>estatísticas descritivas;</p></li><li><p>quantidade de registros;</p></li><li><p>quantidade de colunas;</p></li><li><p>valores únicos;</p></li><li><p>distribuição numérica;</p></li><li><p>principais categorias;</p></li><li><p>métricas agregadas;</p></li><li><p>análise temporal.</p></li></ul><h2>Visualizações</h2><p>O sistema gera automaticamente gráficos para facilitar a interpretação dos dados.</p><h2>Relatório PDF</h2><p>Todos os resultados são consolidados em um relatório PDF contendo:</p><ul><li><p>resumo executivo;</p></li><li><p>score de qualidade;</p></li><li><p>problemas encontrados;</p></li><li><p>tabelas;</p></li><li><p>KPIs;</p></li><li><p>gráficos;</p></li><li><p>recomendações.</p></li></ul><hr><h1>Stack Tecnológica</h1>
Categoria | Tecnologia | Função
-- | -- | --
🐍 Linguagem | Python 3.10+ | Desenvolvimento principal
📊 Data Processing | pandas | Manipulação dos dados
🔢 Computação | NumPy | Operações numéricas
📈 Visualização | matplotlib | Geração de gráficos
📊 Visualização | seaborn | Visualizações estatísticas
📑 PDF | ReportLab | Geração dos relatórios
⚡ CLI | Click | Interface de linha de comando
⚙️ Configuração | YAML | Configuração do pipeline
🧪 Testes | pytest | Testes automatizados
📊 Coverage | coverage | Cobertura de testes
📦 Packaging | pyproject.toml | Empacotamento do projeto

<hr><h1>Tratamento de Erros</h1><p>O DataReport deve evitar falhas silenciosas.</p><p>Exemplos de situações tratadas:</p><h3>Arquivo inexistente</h3><pre><code class="language-text">ERROR: Input file not found:
data/samples/vendas.csv
</code></pre><h3>CSV inválido</h3><pre><code class="language-text">ERROR: Unable to parse CSV file.
</code></pre><h3>Configuração inválida</h3><pre><code class="language-text">ERROR: Invalid configuration:
missing required field 'dataset.expected_columns'
</code></pre><h3>Schema incompatível</h3><pre><code class="language-text">ERROR: Dataset schema mismatch.

Expected column:
valor_total

Column not found in input dataset.
</code></pre><hr><h1>Extensibilidade</h1><p>Um dos objetivos do projeto é permitir a adição de novos validadores sem modificar o pipeline principal.</p><p>A arquitetura permite adicionar novos Quality Checks.</p><p>Exemplos futuros:</p><pre><code class="language-text">quality/
├── nulls.py
├── duplicates.py
├── schema.py
├── validity.py
├── consistency.py
├── referential_integrity.py
├── outliers.py
└── freshness.py
</code></pre><p>Possíveis validações futuras:</p><ul><li><p>integridade referencial;</p></li><li><p>outliers;</p></li><li><p>data freshness;</p></li><li><p>regras de negócio;</p></li><li><p>distribuição estatística;</p></li><li><p>drift;</p></li><li><p>valores inesperados;</p></li><li><p>validação entre datasets.</p></li></ul><hr><h1>Possíveis Fontes de Dados</h1><p>Embora o MVP utilize CSV, a arquitetura pode evoluir para suportar diferentes fontes.</p><pre><code class="language-text">             ┌── CSV
             │
             ├── JSON
             │
             ├── Parquet
             │
             ├── PostgreSQL
             │
             ├── MySQL
             │
             └── APIs
                    │
                    ▼
              DataReport
                    │
          ┌─────────┴─────────┐
          ▼                   ▼
    Data Quality          Analytics
          │                   │
          └─────────┬─────────┘
                    ▼
                PDF Report
</code></pre><hr><h1>Roadmap</h1><h2>v0.1 — MVP</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" checked="checked" disabled="disabled"> CLI</p></li><li class="task-list-item"><p><input type="checkbox" checked="checked" disabled="disabled"> CSV ingestion</p></li><li class="task-list-item"><p><input type="checkbox" checked="checked" disabled="disabled"> Null checks</p></li><li class="task-list-item"><p><input type="checkbox" checked="checked" disabled="disabled"> Duplicate checks</p></li><li class="task-list-item"><p><input type="checkbox" checked="checked" disabled="disabled"> Schema validation</p></li><li class="task-list-item"><p><input type="checkbox" checked="checked" disabled="disabled"> Validity checks</p></li><li class="task-list-item"><p><input type="checkbox" checked="checked" disabled="disabled"> Quality Score</p></li><li class="task-list-item"><p><input type="checkbox" checked="checked" disabled="disabled"> Analytics</p></li><li class="task-list-item"><p><input type="checkbox" checked="checked" disabled="disabled"> Charts</p></li><li class="task-list-item"><p><input type="checkbox" checked="checked" disabled="disabled"> PDF generation</p></li><li class="task-list-item"><p><input type="checkbox" checked="checked" disabled="disabled"> YAML configuration</p></li><li class="task-list-item"><p><input type="checkbox" checked="checked" disabled="disabled"> Automated tests</p></li></ul><hr><h2>v0.2 — Data Quality</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Mais validadores</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Regras de negócio configuráveis</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Outlier detection</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Data freshness</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Referential integrity</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Melhor sistema de recomendações</p></li></ul><hr><h2>v0.3 — Novas Fontes</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> JSON</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Parquet</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Excel</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> PostgreSQL</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> MySQL</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> APIs REST</p></li></ul><hr><h2>v0.4 — Plataforma</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Execução agendada</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Histórico de relatórios</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Comparação entre execuções</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Quality Score histórico</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Data Quality Dashboard</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Exportação JSON</p></li><li class="task-list-item"><p><input type="checkbox" disabled="disabled"> Exportação HTML</p></li></ul><hr><h2>Futuro</h2><p>Possíveis evoluções:</p><pre><code class="language-text">CLI
 │
 ├── Local
 │
 ├── CI/CD
 │
 ├── Airflow
 │
 ├── dbt
 │
 └── Cloud
        │
        ├── Azure
        ├── AWS
        └── GCP
</code></pre><p>O objetivo de longo prazo é transformar o DataReport de uma ferramenta CLI em uma plataforma de <strong>Data Quality &amp; Analytics Automation</strong>.</p><hr><h1>Integração com Data Engineering</h1><p>O DataReport pode funcionar como uma etapa dentro de um pipeline de engenharia de dados.</p><pre><code class="language-text">Source
  │
  ▼
Ingestion
  │
  ▼
Transformation
  │
  ▼
DataReport
  │
  ├── Quality Check
  ├── Quality Score
  └── Recommendations
  │
  ▼
Data Warehouse
  │
  ▼
BI / Analytics
</code></pre><p>Uma possível integração futura seria:</p><pre><code class="language-text">Airflow
   │
   ▼
Extract
   │
   ▼
Transform
   │
   ▼
DataReport
   │
   ├── PASS ────────► Load
   │
   └── FAIL ────────► Alert
</code></pre><p>Isso permitiria utilizar o DataReport como um <strong>Quality Gate</strong> dentro de pipelines de dados.</p><hr><h1>Integração com CI/CD</h1><p>Outra possibilidade é executar as validações automaticamente durante o processo de desenvolvimento.</p><pre><code class="language-text">Git Push
   │
   ▼
CI Pipeline
   │
   ▼
DataReport
   │
   ├── Score &gt;= 80
   │      │
   │      ▼
   │    PASS
   │
   └── Score &lt; 50
          │
          ▼
        FAIL
</code></pre><p>Isso permite impedir que datasets com problemas graves avancem para ambientes de produção.</p><hr><h1>Filosofia do Projeto</h1><p>O DataReport segue alguns princípios:</p><h3>1. Automatizar o que é repetitivo</h3><p>Validações de qualidade não deveriam depender exclusivamente de verificações manuais.</p><h3>2. Detectar problemas cedo</h3><p>Quanto mais cedo um problema é identificado, menor o custo para corrigi-lo.</p><h3>3. Transformar dados de qualidade em métricas</h3><p>Um score facilita o acompanhamento da qualidade ao longo do tempo.</p><h3>4. Produzir resultados compreensíveis</h3><p>O relatório não deve apenas apontar problemas técnicos, mas também explicar o impacto e possíveis ações.</p><h3>5. Ser simples de executar</h3><p>A operação básica deve ser possível com um único comando:</p><pre><code class="language-bash">datareport -i vendas.csv
</code></pre><hr><h1>Contribuição</h1><p>Contribuições são bem-vindas.</p><h2>1. Fork</h2><p>Faça um fork do projeto.</p><h2>2. Crie uma branch</h2><pre><code class="language-bash">git checkout -b feature/nova-feature
</code></pre><h2>3. Desenvolva</h2><p>Faça as alterações necessárias.</p><h2>4. Execute os testes</h2><pre><code class="language-bash">pytest tests/ -v
</code></pre><h2>5. Commit</h2><pre><code class="language-bash">git commit -m "Adiciona nova feature"
</code></pre><h2>6. Push</h2><pre><code class="language-bash">git push origin feature/nova-feature
</code></pre><h2>7. Pull Request</h2><p>Abra um Pull Request descrevendo:</p><ul><li><p>o problema;</p></li><li><p>a solução;</p></li><li><p>as alterações realizadas;</p></li><li><p>os testes executados.</p></li></ul><hr><h1>License</h1><p>O DataReport é distribuído sob a licença <strong>MIT</strong>.</p><p>Consulte o arquivo <code>LICENSE</code> para obter os termos completos da licença.</p><hr><h1>Autor</h1><p><strong>Júlio César Santana</strong></p><p>Projeto desenvolvido como parte do portfólio de <strong>Data Engineering, Data Quality e Analytics</strong>.</p><p>GitHub:</p><pre><code class="language-text">https://github.com/DrkCde15
</code></pre><p>Repositório:</p><pre><code class="language-text">https://github.com/DrkCde15/DataReport
</code></pre></body></html># DataReport

> **Automated Data Quality & Analytics Platform**

O **DataReport** é uma ferramenta CLI desenvolvida em Python para automatizar processos de **qualidade, validação e análise exploratória de dados**, transformando arquivos CSV em relatórios PDF profissionais.

O projeto foi desenvolvido com foco em cenários de **Data Engineering, Data Quality e Data Analytics**, permitindo identificar problemas nos dados antes que eles sejam utilizados em análises, dashboards ou processos de negócio.

---

## Sumário

* [[Visão Geral](https://github.com/DrkCde15/datareport-engine/wiki/_new#vis%C3%A3o-geral)](#visão-geral)
* [[Principais Recursos](https://github.com/DrkCde15/datareport-engine/wiki/_new#principais-recursos)](#principais-recursos)
* [[Stack Tecnológica](https://github.com/DrkCde15/datareport-engine/wiki/_new#stack-tecnol%C3%B3gica)](#stack-tecnológica)
* [[Arquitetura](https://github.com/DrkCde15/datareport-engine/wiki/_new#arquitetura)](#arquitetura)
* [[Pipeline de Processamento](https://github.com/DrkCde15/datareport-engine/wiki/_new#pipeline-de-processamento)](#pipeline-de-processamento)
* [[Quality Checks](https://github.com/DrkCde15/datareport-engine/wiki/_new#quality-checks)](#quality-checks)
* [[Quality Score](https://github.com/DrkCde15/datareport-engine/wiki/_new#quality-score)](#quality-score)
* [[Status dos Dados](https://github.com/DrkCde15/datareport-engine/wiki/_new#status-dos-dados)](#status-dos-dados)
* [[Analytics](https://github.com/DrkCde15/datareport-engine/wiki/_new#analytics)](#analytics)
* [[Visualizações](https://github.com/DrkCde15/datareport-engine/wiki/_new#visualiza%C3%A7%C3%B5es)](#visualizações)
* [[Relatório PDF](https://github.com/DrkCde15/datareport-engine/wiki/_new#relat%C3%B3rio-pdf)](#relatório-pdf)
* [[Configuração](https://github.com/DrkCde15/datareport-engine/wiki/_new#configura%C3%A7%C3%A3o)](#configuração)
* [[CLI](https://github.com/DrkCde15/datareport-engine/wiki/_new#cli)](#cli)
* [[Instalação](https://github.com/DrkCde15/datareport-engine/wiki/_new#instala%C3%A7%C3%A3o)](#instalação)
* [[Exemplos](https://github.com/DrkCde15/datareport-engine/wiki/_new#exemplos)](#exemplos)
* [[Estrutura do Projeto](https://github.com/DrkCde15/datareport-engine/wiki/_new#estrutura-do-projeto)](#estrutura-do-projeto)
* [[Testes](https://github.com/DrkCde15/datareport-engine/wiki/_new#testes)](#testes)
* [[Desenvolvimento](https://github.com/DrkCde15/datareport-engine/wiki/_new#desenvolvimento)](#desenvolvimento)
* [[Tratamento de Erros](https://github.com/DrkCde15/datareport-engine/wiki/_new#tratamento-de-erros)](#tratamento-de-erros)
* [[Extensibilidade](https://github.com/DrkCde15/datareport-engine/wiki/_new#extensibilidade)](#extensibilidade)
* [[Roadmap](https://github.com/DrkCde15/datareport-engine/wiki/_new#roadmap)](#roadmap)
* [[Contribuição](https://github.com/DrkCde15/datareport-engine/wiki/_new#contribui%C3%A7%C3%A3o)](#contribuição)
* [[Licença](https://github.com/DrkCde15/datareport-engine/wiki/_new#licen%C3%A7a)](#licença)

---

# Visão Geral

Em pipelines de dados, problemas de qualidade podem gerar resultados incorretos, indicadores inconsistentes e decisões baseadas em informações inválidas.

O DataReport foi criado para automatizar uma etapa importante desse processo:

```text
                    DATAREPORT

CSV
 │
 ▼
┌──────────────────────┐
│      INGESTION       │
│ Leitura + validação  │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│    QUALITY CHECKS    │
│ Nulls                │
│ Duplicates           │
│ Schema               │
│ Validity             │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│       SCORING        │
│      Score 0–100     │
└──────────┬───────────┘
           │
           ├──────────────────┐
           ▼                  ▼
┌──────────────────────┐  ┌──────────────────┐
│      ANALYTICS       │  │ RECOMMENDATIONS  │
│ KPIs + Estatísticas  │  │ Problemas + Ações│
└──────────┬───────────┘  └─────────┬────────┘
           │                        │
           └────────────┬───────────┘
                        ▼
              ┌────────────────────┐
              │     PDF REPORT     │
              │ Quality + Analytics│
              │ Charts + KPIs      │
              └────────────────────┘
```

O objetivo é fornecer uma visão consolidada sobre:

* qualidade dos dados;
* completude;
* validade;
* unicidade;
* consistência;
* distribuição dos dados;
* principais KPIs;
* problemas encontrados;
* recomendações de melhoria.

---

# Principais Recursos

## Ingestão de dados

* Leitura de arquivos CSV.
* Detecção de encoding.
* Validação inicial do arquivo.
* Verificação de colunas esperadas.
* Tratamento de arquivos inválidos.
* Preparação dos dados para análise.

## Data Quality

O sistema executa verificações automatizadas para identificar:

* valores nulos;
* registros duplicados;
* tipos de dados incorretos;
* valores fora de intervalos esperados;
* formatos inválidos;
* emails inválidos;
* datas inconsistentes;
* violações do schema.

## Analytics

O DataReport também realiza análises sobre o dataset:

* estatísticas descritivas;
* quantidade de registros;
* quantidade de colunas;
* valores únicos;
* distribuição numérica;
* principais categorias;
* métricas agregadas;
* análise temporal.

## Visualizações

O sistema gera automaticamente gráficos para facilitar a interpretação dos dados.

## Relatório PDF

Todos os resultados são consolidados em um relatório PDF contendo:

* resumo executivo;
* score de qualidade;
* problemas encontrados;
* tabelas;
* KPIs;
* gráficos;
* recomendações.

---

# Stack Tecnológica

| Categoria          | Tecnologia     | Função                        |
| ------------------ | -------------- | ----------------------------- |
| 🐍 Linguagem       | Python 3.10+   | Desenvolvimento principal     |
| 📊 Data Processing | pandas         | Manipulação dos dados         |
| 🔢 Computação      | NumPy          | Operações numéricas           |
| 📈 Visualização    | matplotlib     | Geração de gráficos           |
| 📊 Visualização    | seaborn        | Visualizações estatísticas    |
| 📑 PDF             | ReportLab      | Geração dos relatórios        |
| ⚡ CLI              | Click          | Interface de linha de comando |
| ⚙️ Configuração    | YAML           | Configuração do pipeline      |
| 🧪 Testes          | pytest         | Testes automatizados          |
| 📊 Coverage        | coverage       | Cobertura de testes           |
| 📦 Packaging       | pyproject.toml | Empacotamento do projeto      |

---

# Arquitetura

O projeto utiliza uma arquitetura modular para separar responsabilidades.

```mermaid
flowchart LR
    A[CSV Input] --> B[Ingestion]
    B --> C[Quality Engine]
    C --> D[Scoring Engine]
    D --> E[Analytics Engine]
    E --> F[Visualization]
    F --> G[PDF Reporting]

    C --> H[Quality Results]
    D --> I[Quality Score]
    E --> J[KPIs]
    G --> K[PDF Report]
```

## Camadas

### Ingestion

Responsável pela entrada dos dados.

```text
CSV
 ↓
Encoding Detection
 ↓
CSV Reader
 ↓
DataFrame
```

### Quality

Executa as validações de qualidade.

```text
DataFrame
 ↓
Null Checks
 ↓
Duplicate Checks
 ↓
Schema Checks
 ↓
Validity Checks
 ↓
Quality Results
```

### Scoring

Converte os resultados das validações em um score de qualidade.

```text
Quality Checks
      ↓
Dimension Scores
      ↓
Weighted Score
      ↓
0–100
```

### Analytics

Executa análises estatísticas e gera KPIs.

### Visualization

Transforma os resultados analíticos em gráficos.

### Reporting

Consolida todos os resultados em um documento PDF.

---

# Pipeline de Processamento

O processamento completo segue seis etapas principais.

## 1. Ingestão

O DataReport recebe um arquivo CSV através da CLI:

```bash
datareport --input vendas.csv
```

O arquivo é carregado e convertido em um DataFrame pandas.

---

## 2. Quality Checks

Após a ingestão, o dataset passa pelas validações.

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

---

## 3. Scoring

Cada dimensão recebe uma pontuação.

```text
Completeness ──────── 30%
Validity ──────────── 30%
Uniqueness ────────── 20%
Consistency ───────── 20%
```

O resultado final varia entre:

```text
0 ─────────────────────────────── 100
│                                  │
Ruim                              Excelente
```

---

## 4. Analytics

O sistema calcula:

* número de registros;
* número de colunas;
* valores nulos;
* valores únicos;
* média;
* mediana;
* mínimo;
* máximo;
* desvio padrão;
* distribuições;
* agregações;
* métricas temporais.

---

## 5. Visualization

Os resultados são convertidos em gráficos.

---

## 6. PDF

Finalmente, todas as informações são consolidadas em um relatório.

```text
Dataset
   │
   ├── Quality
   ├── Score
   ├── Analytics
   ├── Charts
   └── Recommendations
          │
          ▼
       PDF Report
```

---

# Quality Checks

O DataReport atualmente possui quatro categorias principais de validação.

## Null Check

Analisa valores ausentes por coluna.

Exemplo:

```text
email
├── Total: 1.000
├── Nulls: 23
└── Null Rate: 2.3%
```

---

## Duplicate Check

Identifica registros duplicados.

Exemplo:

```text
Total Records: 1.000
Duplicates:       15
Duplicate Rate:  1.5%
```

---

## Schema Check

Compara os tipos reais encontrados no dataset com os tipos esperados na configuração.

Exemplo:

```text
Expected:
valor_unitario → float

Found:
valor_unitario → string

Result:
FAIL
```

---

## Validity Check

Verifica regras de validade.

Exemplos:

```text
Email:
✓ 997 válidos
✗ 3 inválidos
```

```text
Quantidade:
✓ Valores >= 1
✗ 4 valores inválidos
```

```text
Data:
✓ Datas válidas
✗ 2 datas fora do intervalo esperado
```

---

# Quality Score

O Quality Score representa uma avaliação geral da qualidade do dataset.

A pontuação varia entre **0 e 100**.

## Pesos

| Dimensão     | Peso |
| ------------ | ---: |
| Completeness |  30% |
| Validity     |  30% |
| Uniqueness   |  20% |
| Consistency  |  20% |

## Fórmula

```text
Score =
    Completeness × 0.30
  + Validity × 0.30
  + Uniqueness × 0.20
  + Consistency × 0.20
```

### Exemplo

Supondo:

```text
Completeness = 95
Validity     = 90
Uniqueness   = 98
Consistency  = 85
```

O score seria:

```text
95 × 0.30 = 28.5
90 × 0.30 = 27.0
98 × 0.20 = 19.6
85 × 0.20 = 17.0
```

Resultado:

```text
Quality Score = 92.1
```

---

# Status dos Dados

O score determina o status final do dataset.

|   Score | Status                    | Interpretação                 |
| ------: | ------------------------- | ----------------------------- |
|  `≥ 80` | ✅ APROVADO                | Dados considerados confiáveis |
| `50–79` | ⚠️ APROVADO COM RESSALVAS | Requer revisão                |
|  `< 50` | ❌ REPROVADO               | Problemas graves de qualidade |

---

# Analytics

Além da qualidade, o DataReport fornece uma visão analítica do dataset.

## Métricas gerais

Exemplo:

```text
Dataset: vendas.csv

Rows:              10.000
Columns:              11
Memory Usage:      1.42 MB
Duplicate Rows:       35
Missing Values:      127
Quality Score:       91.4
Status:          APROVADO
```

## Estatísticas

Para colunas numéricas:

```text
count
mean
std
min
25%
50%
75%
max
```

Para colunas categóricas:

```text
count
unique
top
frequency
```

---

# Visualizações

O relatório pode conter diferentes tipos de gráficos.

## Distribuição por categoria

Representa a quantidade de registros por categoria.

## Distribuição regional

Mostra a participação de cada região.

## Timeline

Apresenta a evolução das vendas ao longo do tempo.

## Distribuição de preços

Utiliza:

* histograma;
* boxplot.

## Top 10 produtos

Apresenta os produtos com maior volume de vendas.

---

# Relatório PDF

O PDF é dividido em seções.

## 1. Capa

Contém:

* nome do dataset;
* data de processamento;
* quantidade de registros;
* quantidade de colunas;
* Quality Score;
* status.

---

## 2. Data Quality

Apresenta os resultados das validações:

* nulls;
* duplicates;
* schema;
* validity.

---

## 3. Quality Score

Exibe:

* score geral;
* score por dimensão;
* pesos utilizados;
* status.

---

## 4. Analytics

Apresenta:

* KPIs;
* estatísticas;
* tabelas;
* distribuições.

---

## 5. Visualizations

Contém os gráficos gerados automaticamente.

---

## 6. Recommendations

Apresenta recomendações baseadas nos problemas encontrados.

Exemplo:

```text
Problema:
2.3% dos registros possuem email nulo.

Recomendação:
Revisar o processo de ingestão e implementar uma
validação obrigatória do campo email na origem.
```

---

# Configuration

A configuração principal está localizada em:

```text
config/config.yaml
```

A configuração permite definir o schema esperado e os critérios de qualidade.

## Schema

```yaml
dataset:
  expected_columns:
    id:
      type: integer
      nullable: false
      unique: true

    customer_id:
      type: integer
      nullable: false

    nome:
      type: string
      nullable: false

    email:
      type: string
      nullable: false
      format: email

    produto:
      type: string
      nullable: false

    categoria:
      type: string
      nullable: false

    quantidade:
      type: integer
      nullable: false
      min: 1

    valor_unitario:
      type: float
      nullable: false
      min: 0

    valor_total:
      type: float
      nullable: false
      min: 0

    data_venda:
      type: datetime
      nullable: false

    regiao:
      type: string
      nullable: false
```

---

# Quality Configuration

## Scoring

```yaml
quality:
  scoring_weights:
    completeness: 0.30
    validity: 0.30
    uniqueness: 0.20
    consistency: 0.20
```

## Thresholds

```yaml
quality:
  thresholds:
    null_warning_pct: 1.0
    null_fail_pct: 5.0

    duplicate_warning_pct: 1.0
    duplicate_fail_pct: 5.0
```

## Status Rules

```yaml
quality:
  status_rules:
    approved_min_score: 80
    conditional_min_score: 50
```

---

# CLI

O DataReport pode ser executado diretamente pelo terminal.

```text
datareport [OPTIONS]
```

## Sintaxe

```bash
datareport \
  --input <csv> \
  --output <directory> \
  [--config <yaml>] \
  [--format <format>]
```

---

# CLI Options

| Flag             | Tipo   | Obrigatório | Descrição            |
| ---------------- | ------ | ----------- | -------------------- |
| `--input`, `-i`  | Path   | Sim         | CSV de entrada       |
| `--output`, `-o` | Path   | Não         | Diretório de saída   |
| `--config`, `-c` | Path   | Não         | Configuração YAML    |
| `--format`, `-f` | String | Não         | Formato do relatório |

---

# Instalação

## Requisitos

Antes de instalar o DataReport, certifique-se de possuir:

* Python 3.10 ou superior;
* pip;
* Git.

Verifique:

```bash
python3 --version
```

```bash
pip --version
```

---

## Clone

```bash
git clone https://github.com/DrkCde15/DataReport.git
```

Entre no projeto:

```bash
cd DataReport
```

---

## Ambiente Virtual

```bash
python3 -m venv .venv
```

Ative:

### Linux/macOS

```bash
source .venv/bin/activate
```

### Windows

```powershell
.venv\Scripts\activate
```

---

## Instalação

```bash
pip install -e .
```

---

# Desenvolvimento

Para instalar todas as dependências de desenvolvimento:

```bash
pip install -e ".[dev]"
```

---

# Exemplos

## Relatório básico

```bash
datareport -i vendas.csv
```

---

## Definir diretório de saída

```bash
datareport \
  -i vendas.csv \
  -o reports/
```

---

## Utilizar configuração personalizada

```bash
datareport \
  -i vendas.csv \
  -o reports/ \
  -c config/custom.yaml
```

---

## Verificar somente a qualidade

```bash
datareport \
  -i vendas.csv \
  --format none
```

---

# Estrutura do Projeto

```text
DataReport/
│
├── 📄 pyproject.toml
├── 📄 README.md
├── 📄 LICENSE
│
├── ⚙️ config/
│   └── config.yaml
│
├── 📊 data/
│   └── samples/
│       └── vendas.csv
│
├── 📑 reports/
│
├── 📦 src/
│   └── datareport/
│       │
│       ├── main.py
│       │
│       ├── ingestion/
│       │   ├── __init__.py
│       │   └── csv_reader.py
│       │
│       ├── quality/
│       │   ├── __init__.py
│       │   ├── nulls.py
│       │   ├── duplicates.py
│       │   ├── schema.py
│       │   └── validity.py
│       │
│       ├── analytics/
│       │   ├── __init__.py
│       │   └── metrics.py
│       │
│       ├── visualization/
│       │   ├── __init__.py
│       │   └── charts.py
│       │
│       └── reporting/
│           ├── __init__.py
│           └── pdf.py
│
└── 🧪 tests/
    ├── test_ingestion.py
    ├── test_quality.py
    ├── test_validity.py
    └── test_pdf.py
```

---

# Testes

O projeto utiliza **pytest** para testes automatizados.

## Executar todos os testes

```bash
pytest tests/ -v
```

## Executar com coverage

```bash
pytest tests/ \
  --cov=datareport \
  --cov-report=term-missing
```

## Executar um arquivo específico

```bash
pytest tests/test_quality.py -v
```

---

# Test Coverage

| Arquivo             | Testes | Cobertura                           |
| ------------------- | -----: | ----------------------------------- |
| `test_ingestion.py` |      5 | CSV, encoding e erros               |
| `test_quality.py`   |      8 | Nulls, duplicates, schema e scoring |
| `test_validity.py`  |      6 | Emails, datas e ranges              |
| `test_pdf.py`       |      4 | PDF, seções e formatação            |

---

# Tratamento de Erros

O DataReport deve evitar falhas silenciosas.

Exemplos de situações tratadas:

### Arquivo inexistente

```text
ERROR: Input file not found:
data/samples/vendas.csv
```

### CSV inválido

```text
ERROR: Unable to parse CSV file.
```

### Configuração inválida

```text
ERROR: Invalid configuration:
missing required field 'dataset.expected_columns'
```

### Schema incompatível

```text
ERROR: Dataset schema mismatch.

Expected column:
valor_total

Column not found in input dataset.
```

---

# Extensibilidade

Um dos objetivos do projeto é permitir a adição de novos validadores sem modificar o pipeline principal.

A arquitetura permite adicionar novos Quality Checks.

Exemplos futuros:

```text
quality/
├── nulls.py
├── duplicates.py
├── schema.py
├── validity.py
├── consistency.py
├── referential_integrity.py
├── outliers.py
└── freshness.py
```

Possíveis validações futuras:

* integridade referencial;
* outliers;
* data freshness;
* regras de negócio;
* distribuição estatística;
* drift;
* valores inesperados;
* validação entre datasets.

---

# Possíveis Fontes de Dados

Embora o MVP utilize CSV, a arquitetura pode evoluir para suportar diferentes fontes.

```text
             ┌── CSV
             │
             ├── JSON
             │
             ├── Parquet
             │
             ├── PostgreSQL
             │
             ├── MySQL
             │
             └── APIs
                    │
                    ▼
              DataReport
                    │
          ┌─────────┴─────────┐
          ▼                   ▼
    Data Quality          Analytics
          │                   │
          └─────────┬─────────┘
                    ▼
                PDF Report
```

---

# Roadmap

## v0.1 — MVP

* [x] CLI
* [x] CSV ingestion
* [x] Null checks
* [x] Duplicate checks
* [x] Schema validation
* [x] Validity checks
* [x] Quality Score
* [x] Analytics
* [x] Charts
* [x] PDF generation
* [x] YAML configuration
* [x] Automated tests

---

## v0.2 — Data Quality

* [ ] Mais validadores
* [ ] Regras de negócio configuráveis
* [ ] Outlier detection
* [ ] Data freshness
* [ ] Referential integrity
* [ ] Melhor sistema de recomendações

---

## v0.3 — Novas Fontes

* [ ] JSON
* [ ] Parquet
* [ ] Excel
* [ ] PostgreSQL
* [ ] MySQL
* [ ] APIs REST

---

## v0.4 — Plataforma

* [ ] Execução agendada
* [ ] Histórico de relatórios
* [ ] Comparação entre execuções
* [ ] Quality Score histórico
* [ ] Data Quality Dashboard
* [ ] Exportação JSON
* [ ] Exportação HTML

---

## Futuro

Possíveis evoluções:

```text
CLI
 │
 ├── Local
 │
 ├── CI/CD
 │
 ├── Airflow
 │
 ├── dbt
 │
 └── Cloud
        │
        ├── Azure
        ├── AWS
        └── GCP
```

O objetivo de longo prazo é transformar o DataReport de uma ferramenta CLI em uma plataforma de **Data Quality & Analytics Automation**.

---

# Integração com Data Engineering

O DataReport pode funcionar como uma etapa dentro de um pipeline de engenharia de dados.

```text
Source
  │
  ▼
Ingestion
  │
  ▼
Transformation
  │
  ▼
DataReport
  │
  ├── Quality Check
  ├── Quality Score
  └── Recommendations
  │
  ▼
Data Warehouse
  │
  ▼
BI / Analytics
```

Uma possível integração futura seria:

```text
Airflow
   │
   ▼
Extract
   │
   ▼
Transform
   │
   ▼
DataReport
   │
   ├── PASS ────────► Load
   │
   └── FAIL ────────► Alert
```

Isso permitiria utilizar o DataReport como um **Quality Gate** dentro de pipelines de dados.

---

# Integração com CI/CD

Outra possibilidade é executar as validações automaticamente durante o processo de desenvolvimento.

```text
Git Push
   │
   ▼
CI Pipeline
   │
   ▼
DataReport
   │
   ├── Score >= 80
   │      │
   │      ▼
   │    PASS
   │
   └── Score < 50
          │
          ▼
        FAIL
```

Isso permite impedir que datasets com problemas graves avancem para ambientes de produção.

---

# Filosofia do Projeto

O DataReport segue alguns princípios:

### 1. Automatizar o que é repetitivo

Validações de qualidade não deveriam depender exclusivamente de verificações manuais.

### 2. Detectar problemas cedo

Quanto mais cedo um problema é identificado, menor o custo para corrigi-lo.

### 3. Transformar dados de qualidade em métricas

Um score facilita o acompanhamento da qualidade ao longo do tempo.

### 4. Produzir resultados compreensíveis

O relatório não deve apenas apontar problemas técnicos, mas também explicar o impacto e possíveis ações.

### 5. Ser simples de executar

A operação básica deve ser possível com um único comando:

```bash
datareport -i vendas.csv
```

---

# Contribuição

Contribuições são bem-vindas.

## 1. Fork

Faça um fork do projeto.

## 2. Crie uma branch

```bash
git checkout -b feature/nova-feature
```

## 3. Desenvolva

Faça as alterações necessárias.

## 4. Execute os testes

```bash
pytest tests/ -v
```

## 5. Commit

```bash
git commit -m "Adiciona nova feature"
```

## 6. Push

```bash
git push origin feature/nova-feature
```

## 7. Pull Request

Abra um Pull Request descrevendo:

* o problema;
* a solução;
* as alterações realizadas;
* os testes executados.

---

# License

O DataReport é distribuído sob a licença **MIT**.

Consulte o arquivo `LICENSE` para obter os termos completos da licença.

---

# Autor

**Júlio César Santana**

Projeto desenvolvido como parte do portfólio de **Data Engineering, Data Quality e Analytics**.

GitHub:

```text
https://github.com/DrkCde15
```

Repositório:

```text
https://github.com/DrkCde15/DataReport
```