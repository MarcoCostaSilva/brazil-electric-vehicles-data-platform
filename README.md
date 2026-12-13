<h1 align="center">Electric Vehicles Data Platform: Brazil<br>Plataforma de Dados de Veículos Elétricos: Brasil</h1>

<p align="center">
  <a href="https://www.python.org/"><img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white"></a>
  <a href="https://pandas.pydata.org/"><img alt="Pandas" src="https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white"></a>
  <a href="https://numpy.org/"><img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white"></a>
  <a href="https://www.mysql.com/"><img alt="MySQL" src="https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat&logo=mysql&logoColor=white"></a>
  <a href="https://aiven.io/"><img alt="Aiven" src="https://img.shields.io/badge/Aiven-cloud%20MySQL-FF3554?style=flat&logo=aiven&logoColor=white"></a>
  <a href="https://www.sqlalchemy.org/"><img alt="SQLAlchemy" src="https://img.shields.io/badge/SQLAlchemy-ETL-D71F00?style=flat&logo=sqlalchemy&logoColor=white"></a>
  <a href="https://streamlit.io/"><img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white"></a>
  <a href="https://plotly.com/python/"><img alt="Plotly" src="https://img.shields.io/badge/Plotly-3F4F75?style=flat&logo=plotly&logoColor=white"></a>
  <a href="https://geopandas.org/"><img alt="GeoPandas" src="https://img.shields.io/badge/GeoPandas-ETL%20geoespacial-139C5A?style=flat"></a>
  <a href="https://colab.research.google.com/"><img alt="Google Colab" src="https://img.shields.io/badge/Google%20Colab-F9AB00?style=flat&logo=googlecolab&logoColor=white"></a>
  <a href="https://openpyxl.readthedocs.io/"><img alt="openpyxl" src="https://img.shields.io/badge/openpyxl-Excel-217346?style=flat&logo=microsoftexcel&logoColor=white"></a>
  <img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white">
  <img alt="GitHub" src="https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white">
</p>

<p align="center"><a href="#português-pt-br">Português</a> | <a href="#english">English</a></p>

<p align="center">
  <img src="docs/images/arquitetura_pt.png" width="100%" alt="Arquitetura: Fórum VE e SENATRAN, Google Colab, MySQL na Aiven, Streamlit Cloud e saídas">
</p>

---

## Português (PT-BR)

Plataforma de engenharia e análise de dados sobre a **frota brasileira de veículos elétricos e híbridos**: dados oficiais do SENATRAN (via Fórum VE), banco relacional **MySQL** na nuvem, processo de ETL em **Python** e dashboards interativos em **Streamlit** com exportação de relatórios.

Projeto de Iniciação Científica do Bacharelado em Estatística do Centro Universitário FMU (março a outubro de 2025), com orientação do Prof. Dr. Eugênio Akihiro Nassu.

### Sumário

- [Visão geral](#visão-geral)
- [Aplicações online](#aplicações-online)
- [Principais números](#principais-números)
- [Arquitetura](#arquitetura)
- [Modelo de dados](#modelo-de-dados)
- [Dimensões analíticas](#dimensões-analíticas)
- [Resultados](#resultados)
- [Alinhamento com políticas públicas](#alinhamento-com-políticas-públicas)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Como executar](#como-executar)
- [Limitações e melhorias futuras](#limitações-e-melhorias-futuras)
- [Autoria](#autoria)
- [Contato](#contato)

### Visão geral

O projeto integra coleta, modelagem relacional, tratamento de dados e visualização para analisar a frota de veículos elétricos e híbridos registrada no país até **maio de 2025**.

**Objetivo geral:** implementar um banco de dados relacional em MySQL para consolidar, validar e analisar estatisticamente os dados de veículos elétricos, integrado a uma plataforma interativa de visualização.

**Objetivos específicos**

- Coletar e padronizar os dados do SENATRAN/Fórum VE.
- Modelar um esquema relacional normalizado, com integridade referencial.
- Tratar e validar os dados em Python (ETL) e carregá-los no MySQL.
- Desenvolver dashboards interativos com filtros, indicadores e gráficos.
- Exportar relatórios em CSV, Excel, Word e PDF.
- Documentar as etapas para garantir transparência e reprodutibilidade.

### Aplicações online

O sistema tem quatro páginas Streamlit, publicadas como aplicativos separados no Streamlit Cloud:

| Página | Conteúdo | Código |
|---|---|---|
| [Home](https://veiculos-home.streamlit.app/) | Apresentação do projeto, ODS e políticas, tipos de tecnologia, equipe | [`Home.py`](veiculos/Home.py) |
| [Dashboard](https://veiculos-dashboard.streamlit.app/) | Mapa coroplético da frota por estado, com filtros geográficos e técnicos | [`Dashboard.py`](veiculos/Dashboard.py) |
| [Analytics](https://veiculos-analytics.streamlit.app/) | Indicadores e gráficos por cidade, modelo, tecnologia e classificação | [`Analitycs.py`](veiculos/Analitycs.py) |
| [Relatórios](https://veiculos-relatorios.streamlit.app/) | Tabela filtrável e download em CSV, Excel, Word e PDF | [`Relatorios.py`](veiculos/Relatorios.py) |

### Principais números

Resultados do relatório final da pesquisa, com dados consolidados até maio de 2025:

| Indicador | Valor |
|---|---|
| Frota de veículos elétricos e híbridos | **487.114** |
| Fabricantes | **123** |
| Modelos distintos | **560** |
| Líder de mercado | BYD (172.324 veículos, 35,4% da frota) |
| Estado com maior frota | São Paulo (150.572 veículos) |
| Período dos registros | de 1973 a maio de 2025 |

### Arquitetura

1. **Coleta:** planilhas mensais (`.xlsx`) do Fórum VE, que consolida dados do SENATRAN.
2. **Tratamento (Google Colab):** limpeza, padronização e validação com Pandas, NumPy e expressões regulares, com GeoPandas para a consistência geográfica. A carga no banco usa SQLAlchemy e `mysql-connector-python`.
3. **Armazenamento:** MySQL 8.0 hospedado na Aiven, com conexão TLS/SSL e verificação de certificado.
4. **Apresentação:** aplicativos Streamlit com Plotly, que consultam o banco e exportam relatórios (Excel com openpyxl, Word com python-docx e PDF com FPDF).

### Modelo de dados

O banco é normalizado até a terceira forma normal, com chaves primárias e estrangeiras. A tabela central `cidade_tipo_modelo` guarda a quantidade de veículos por cidade, modelo, tecnologia, fabricante e classificação, com o intervalo de anos de fabricação. A tabela `registro_mensal` guarda a série mensal por cidade e modelo.

<p align="center">
  <img src="docs/images/diagrama_er.png" width="80%" alt="Diagrama entidade-relacionamento: regiao, estado, cidade, fabricante, tecnologia, classificacao_veiculo, modelo, cidade_tipo_modelo e registro_mensal">
</p>

| Tabela | Papel |
|---|---|
| `regiao`, `estado`, `cidade` | Hierarquia geográfica |
| `fabricante`, `modelo` | Atributos comerciais dos veículos |
| `tecnologia`, `classificacao_veiculo` | Tipo de propulsão e classificação |
| `cidade_tipo_modelo` | Estoque de veículos (fonte dos totais da frota) |
| `registro_mensal` | Registros mensais por cidade e modelo |

A soma de `registro_mensal` conta eventos mensais e não o estoque de unidades. Por isso o total da frota (487.114) vem de `cidade_tipo_modelo`.

### Dimensões analíticas

- **Espacial:** região, estado e cidade.
- **Tecnológica:** BEV, PHEV, HEV, HEV Flex, MHEV (12V e 48V) e FCEV, além da classificação de veículo.
- **Temporal:** ano de fabricação e mês.
- **Mercado:** modelos e fabricantes, na estrutura do banco e no relatório final.

Os painéis filtram por região, estado, cidade, tecnologia, classificação, ano e mês (variando por página) e mostram os resultados por estado, cidade e modelo.

### Resultados

<p align="center">
  <img src="docs/images/tecnologias_pt.png" width="85%" alt="Frota por tecnologia: PHEV 139.859, BEV 138.355, HEV Flex 122.437, HEV 61.016, MHEV 48V 24.427">
</p>

- **Tecnologia:** PHEV (28,71%), BEV (28,40%), HEV Flex (25,14%) e HEV (12,53%) concentram mais de 82% da frota. Os MHEV somam 5,21% e os FCEV são residuais (3 veículos).
- **Distribuição espacial:** concentração no Sudeste e no Sul. São Paulo lidera (150.572), seguido por Distrito Federal (35.501) e Rio de Janeiro (33.507). Norte e Nordeste têm penetração menor.
- **Evolução temporal:** três fases, de introdução lenta (1973 a 2001), crescimento moderado (2002 a 2017) e expansão acelerada a partir de 2018.

<p align="center">
  <img src="docs/images/mercado_pt.png" width="85%" alt="Participação dos fabricantes: BYD, Toyota, GWM e demais; maiores frotas por UF: SP, DF e RJ">
</p>

Percentuais de fabricantes calculados sobre os 487.114 veículos. Detalhes, metodologia e referências estão no [relatório final da pesquisa](FORMULARIO_ENTREGA_RELATORIO_FINAL-Integracao_e_Analise_Estatistica_de%20Dados_de%20Veiculos_Eletricos.pdf).

### Alinhamento com políticas públicas

O projeto apoia análises baseadas em dados alinhadas aos ODS 7, 9, 11, 12 e 13 e a políticas nacionais como Rota 2030, PNME (Plataforma Nacional de Mobilidade Elétrica) e PNE 2050 (Plano Nacional de Energia).

### Estrutura do repositório

```
banco-veiculos-eletricos/
├── veiculos/
│   ├── Home.py                  Página inicial
│   ├── Dashboard.py             Mapa coroplético por estado
│   ├── Analitycs.py             Indicadores e gráficos
│   ├── Relatorios.py            Tabelas e exportação (CSV, Excel, Word, PDF)
│   ├── requirements.txt         Dependências com versões fixas
│   ├── ca.pem                   Certificado CA para a conexão TLS com o MySQL
│   └── data/
│       └── brazil_states.geojson   Limites dos estados
├── docs/
│   └── images/                  Figuras usadas neste README
├── Certificado-IC-04-Veículos.pdf
├── FORMULARIO_ENTREGA_RELATORIO_FINAL-...Veiculos_Eletricos.pdf   Relatório final da pesquisa
└── README.md
```

O código de ETL foi executado no Google Colab e não faz parte deste repositório, que contém os aplicativos Streamlit.

### Como executar

Os aplicativos leem o banco MySQL remoto, então é preciso ter acesso a uma instância com o esquema acima e os dados carregados.

```bash
git clone https://github.com/MarcoCostaSilva/banco-veiculos-eletricos.git
cd banco-veiculos-eletricos/veiculos

python -m venv .venv
source .venv/bin/activate      # Linux/macOS
.venv\Scripts\Activate.ps1     # Windows PowerShell

pip install -r requirements.txt
```

Crie o arquivo `.streamlit/secrets.toml` dentro de `veiculos/` com as credenciais do banco (nunca versione esse arquivo):

```toml
MYSQL_HOST = "seu-host"
MYSQL_PORT = 3306
MYSQL_USER = "seu-usuario"
MYSQL_PASSWORD = "sua-senha"
MYSQL_DATABASE = "seu-banco"
SSL_CA_PATH = "ca.pem"       # caminho relativo à pasta veiculos/
```

Execute a página desejada:

```bash
streamlit run Home.py
streamlit run Dashboard.py
streamlit run Analitycs.py
streamlit run Relatorios.py
```

Se o seu servidor MySQL usar outro certificado, substitua `ca.pem` pelo CA correspondente.

### Limitações e melhorias futuras

**Limitações**

- Os aplicativos dependem de um banco remoto privado, e o repositório não inclui o script de carga nem um dump dos dados, o que limita a reprodução completa.
- Os painéis montam as consultas SQL por concatenação de texto, com valores vindos de listas carregadas do próprio banco.
- A página Dashboard baixa o GeoJSON dos estados de uma URL externa em tempo de execução.
- A base é de **maio de 2025**: não há atualização automática.

**Melhorias futuras**

- Migrar as consultas para parâmetros do driver (consultas parametrizadas).
- Versionar o script de ETL e um dump anonimizado ou amostra dos dados.
- Usar o GeoJSON local de `data/` no mapa.
- Integração automática com a fonte de dados (API ou coleta agendada).
- Índices e otimização de consultas no banco em nuvem.
- Modelagem preditiva do crescimento da frota e análise de agrupamento geográfico.

### Autoria

**Marco Aurélio Costa da Silva**, pesquisador, graduando em Estatística (FMU).
**Prof. Dr. Eugênio Akihiro Nassu**, orientador, Doutor em Ciência da Computação.

### Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/marco-costadasilva)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:marco.dev.data@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/MarcoCostaSilva)
[![Lattes](https://img.shields.io/badge/Lattes-CNPq-blue?style=flat)](https://lattes.cnpq.br/8887305754672433)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-050D1A?style=flat&logo=githubpages&logoColor=00C8FF)](https://marcocostasilva.github.io)

<p align="right"><a href="#português-pt-br">↑ Voltar ao topo</a></p>

---

## English

<p align="center">
  <img src="docs/images/arquitetura_en.png" width="100%" alt="Architecture: Fórum VE and SENATRAN, Google Colab, MySQL on Aiven, Streamlit Cloud and outputs">
</p>

Data engineering and analytics platform on the **Brazilian electric and hybrid vehicle fleet**: official SENATRAN data (through Fórum VE), a cloud **MySQL** relational database, a **Python** ETL process and interactive **Streamlit** dashboards with report export.

A Scientific Initiation project in the Bachelor's Degree in Statistics at Centro Universitário FMU (March to October 2025), supervised by Prof. Dr. Eugênio Akihiro Nassu.

### Table of contents

- [Overview](#overview)
- [Live applications](#live-applications)
- [Key figures](#key-figures)
- [Architecture](#architecture)
- [Data model](#data-model)
- [Analytical dimensions](#analytical-dimensions)
- [Results](#results)
- [Public policy alignment](#public-policy-alignment)
- [Repository structure](#repository-structure)
- [Running the apps](#running-the-apps)
- [Limitations and future work](#limitations-and-future-work)
- [Credits](#credits)
- [Contact](#contact)

### Overview

The project integrates data collection, relational modeling, data processing and visualization to analyze the electric and hybrid vehicle fleet registered in Brazil up to **May 2025**.

**General objective:** implement a relational MySQL database to consolidate, validate and statistically analyze electric vehicle data, integrated with an interactive visualization platform.

**Specific objectives**

- Collect and standardize SENATRAN/Fórum VE data.
- Design a normalized relational schema with referential integrity.
- Clean and validate the data in Python (ETL) and load it into MySQL.
- Build interactive dashboards with filters, indicators and charts.
- Export reports as CSV, Excel, Word and PDF.
- Document the steps to ensure transparency and reproducibility.

### Live applications

The system has four Streamlit pages, deployed as separate apps on Streamlit Cloud:

| Page | Content | Code |
|---|---|---|
| [Home](https://veiculos-home.streamlit.app/) | Project presentation, SDGs and policies, technology types, team | [`Home.py`](veiculos/Home.py) |
| [Dashboard](https://veiculos-dashboard.streamlit.app/) | Choropleth map of the fleet by state, with geographic and technical filters | [`Dashboard.py`](veiculos/Dashboard.py) |
| [Analytics](https://veiculos-analytics.streamlit.app/) | Indicators and charts by city, model, technology and classification | [`Analitycs.py`](veiculos/Analitycs.py) |
| [Reports](https://veiculos-relatorios.streamlit.app/) | Filterable table and download as CSV, Excel, Word and PDF | [`Relatorios.py`](veiculos/Relatorios.py) |

### Key figures

Results from the final research report, with data consolidated up to May 2025:

| Indicator | Value |
|---|---|
| Electric and hybrid vehicle fleet | **487,114** |
| Manufacturers | **123** |
| Distinct models | **560** |
| Market leader | BYD (172,324 vehicles, 35.4% of the fleet) |
| State with the largest fleet | São Paulo (150,572 vehicles) |
| Records period | 1973 to May 2025 |

### Architecture

1. **Collection:** monthly spreadsheets (`.xlsx`) from Fórum VE, which consolidates SENATRAN data.
2. **Processing (Google Colab):** cleaning, standardization and validation with Pandas, NumPy and regular expressions, with GeoPandas for geographic consistency. Loading into the database uses SQLAlchemy and `mysql-connector-python`.
3. **Storage:** MySQL 8.0 hosted on Aiven, with TLS/SSL connection and certificate verification.
4. **Presentation:** Streamlit apps with Plotly that query the database and export reports (Excel with openpyxl, Word with python-docx and PDF with FPDF).

### Data model

The database is normalized to the third normal form, with primary and foreign keys. The central table `cidade_tipo_modelo` stores the number of vehicles per city, model, technology, manufacturer and classification, with the manufacturing year range. The `registro_mensal` table stores the monthly series per city and model.

<p align="center">
  <img src="docs/images/diagrama_er.png" width="80%" alt="Entity-relationship diagram: regiao, estado, cidade, fabricante, tecnologia, classificacao_veiculo, modelo, cidade_tipo_modelo and registro_mensal">
</p>

| Table | Role |
|---|---|
| `regiao`, `estado`, `cidade` | Geographic hierarchy |
| `fabricante`, `modelo` | Commercial vehicle attributes |
| `tecnologia`, `classificacao_veiculo` | Propulsion type and classification |
| `cidade_tipo_modelo` | Vehicle stock (source of fleet totals) |
| `registro_mensal` | Monthly records per city and model |

The sum of `registro_mensal` counts monthly events, not the stock of units. That is why the fleet total (487,114) comes from `cidade_tipo_modelo`.

### Analytical dimensions

- **Spatial:** region, state and city.
- **Technology:** BEV, PHEV, HEV, HEV Flex, MHEV (12V and 48V) and FCEV, plus vehicle classification.
- **Temporal:** manufacturing year and month.
- **Market:** models and manufacturers, in the database structure and in the final report.

The dashboards filter by region, state, city, technology, classification, year and month (varying by page) and show results by state, city and model.

### Results

<p align="center">
  <img src="docs/images/tecnologias_en.png" width="85%" alt="Fleet by technology: PHEV 139,859, BEV 138,355, HEV Flex 122,437, HEV 61,016, MHEV 48V 24,427">
</p>

- **Technology:** PHEV (28.71%), BEV (28.40%), HEV Flex (25.14%) and HEV (12.53%) make up over 82% of the fleet. MHEV adds up to 5.21% and FCEV is residual (3 vehicles).
- **Spatial distribution:** concentration in the Southeast and South. São Paulo leads (150,572), followed by Distrito Federal (35,501) and Rio de Janeiro (33,507). The North and Northeast have lower penetration.
- **Temporal evolution:** three phases, slow introduction (1973 to 2001), moderate growth (2002 to 2017) and accelerated expansion from 2018.

<p align="center">
  <img src="docs/images/mercado_en.png" width="85%" alt="Manufacturer share: BYD, Toyota, GWM and others; largest fleets by state: SP, DF and RJ">
</p>

Manufacturer percentages are calculated over the 487,114 vehicles. Details, methodology and references are in the [final research report](FORMULARIO_ENTREGA_RELATORIO_FINAL-Integracao_e_Analise_Estatistica_de%20Dados_de%20Veiculos_Eletricos.pdf) (in Portuguese).

### Public policy alignment

The project supports data-driven analyses aligned with SDGs 7, 9, 11, 12 and 13 and national policies such as Rota 2030, PNME (National Electric Mobility Platform) and PNE 2050 (National Energy Plan).

### Repository structure

```
banco-veiculos-eletricos/
├── veiculos/
│   ├── Home.py                  Landing page
│   ├── Dashboard.py             Choropleth map by state
│   ├── Analitycs.py             Indicators and charts
│   ├── Relatorios.py            Tables and export (CSV, Excel, Word, PDF)
│   ├── requirements.txt         Pinned dependencies
│   ├── ca.pem                   CA certificate for the TLS connection to MySQL
│   └── data/
│       └── brazil_states.geojson   State boundaries
├── docs/
│   └── images/                  Figures used in this README
├── Certificado-IC-04-Veículos.pdf
├── FORMULARIO_ENTREGA_RELATORIO_FINAL-...Veiculos_Eletricos.pdf   Final research report
└── README.md
```

The ETL code ran on Google Colab and is not part of this repository, which contains the Streamlit apps.

### Running the apps

The apps read from the remote MySQL database, so you need access to an instance with the schema above and the data loaded.

```bash
git clone https://github.com/MarcoCostaSilva/banco-veiculos-eletricos.git
cd banco-veiculos-eletricos/veiculos

python -m venv .venv
source .venv/bin/activate      # Linux/macOS
.venv\Scripts\Activate.ps1     # Windows PowerShell

pip install -r requirements.txt
```

Create the `.streamlit/secrets.toml` file inside `veiculos/` with the database credentials (never commit this file):

```toml
MYSQL_HOST = "your-host"
MYSQL_PORT = 3306
MYSQL_USER = "your-user"
MYSQL_PASSWORD = "your-password"
MYSQL_DATABASE = "your-database"
SSL_CA_PATH = "ca.pem"       # path relative to the veiculos/ folder
```

Run the page you want:

```bash
streamlit run Home.py
streamlit run Dashboard.py
streamlit run Analitycs.py
streamlit run Relatorios.py
```

If your MySQL server uses a different certificate, replace `ca.pem` with the matching CA.

### Limitations and future work

**Limitations**

- The apps depend on a private remote database, and the repository does not include the load script or a data dump, which limits full reproduction.
- The dashboards build SQL queries by string concatenation, with values coming from lists loaded from the database itself.
- The Dashboard page downloads the states GeoJSON from an external URL at runtime.
- The data is from **May 2025**: there is no automatic update.

**Future work**

- Migrate queries to driver parameters (parameterized queries).
- Version the ETL script and an anonymized dump or sample of the data.
- Use the local GeoJSON in `data/` for the map.
- Automatic integration with the data source (API or scheduled collection).
- Indexes and query optimization on the cloud database.
- Predictive modeling of fleet growth and geographic clustering analysis.

### Credits

**Marco Aurélio Costa da Silva**, researcher, Statistics undergraduate (FMU).
**Prof. Dr. Eugênio Akihiro Nassu**, supervisor, PhD in Computer Science.

### Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/marco-costadasilva)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:marco.dev.data@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/MarcoCostaSilva)
[![Lattes](https://img.shields.io/badge/Lattes-CNPq-blue?style=flat)](https://lattes.cnpq.br/8887305754672433)
[![Portfolio](https://img.shields.io/badge/Portfolio-050D1A?style=flat&logo=githubpages&logoColor=00C8FF)](https://marcocostasilva.github.io)

<p align="right"><a href="#english">↑ Back to top</a></p>
