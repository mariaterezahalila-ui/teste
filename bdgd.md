# Documentação da BDGD (Base de Dados Geográfica da Distribuidora)

## 1. Visão Geral

A **BDGD**,  Base de Dados Geográfica da Distribuidora, é a base de dados geoespacial oficial da **ANEEL**, estabelecida no Módulo 10 do PRODIST, reunindo informações técnicas, físicas e comérciais sobre os ativos elétricos brasileiros, além de possibilitar análises regulatórias.

* **Formato oficial:** Geodatabase (.gdb) no Portal de Dados Abertos da ANEEL, de acordo com os padrões do Manual de Instruções da BDGD.
* **Estrutura interna:** composta por dois tipos de objetos:
* **Feature Classes (camadas geoespaciais):** possuem geometria (`Point`, `LineString` ou `Polygon`).
* **Tabelas alfanuméricas:** sem geometria própria; conectam-se às camadas espaciais por chaves relacionais.
* **Sistema de Referência de Coordenadas (CRS):** normalmente **SIRGAS 2000** (`EPSG:4674`, coordenadas geográficas em graus). Para cálculos métricos (distâncias, áreas, comprimento euclidiano), é obrigatório reprojetar para o fuso UTM correspondente em metros.
* **Periodicidade:** envio anual com data-base de 31 de dezembro do ano anterior, disponibilizado no **Portal de Dados Abertos da ANEEL**.

---

## 2. Organização das Camadas

As siglas da BDGD agrupam os elementos por nível de tensão e função na rede. Uma particularidade importante é o uso do sufixo **`_tab`** em tabelas alfanuméricas de consumidores e geradores em diversas versões da base, além da diferença entre o **nome da camada** (ex.: `UNTRMT`) e o **nome da chave estrangeira** que aponta para ela em outras tabelas (ex.: `UNI_TR_MT`).

### 2.1 Camadas de Referência Espacial e Administrativa

| Camada | Nome | Tipo | Descrição |
| :--- | :--- | :--- | :--- |
| `ARAT` | Área de Atuação | Polígono | Limite geográfico da área de concessão da distribuidora. |
| `CONJ` | Conjunto Elétrico | Polígono | Agrupamento de unidades consumidoras usado para cálculo de indicadores de continuidade (DEC/FEC). |
| `SUB` | Subestação | Polígono | Delimitação física da área das subestações AT/MT. |
| `PONNOT` | Ponto Notável | Ponto | Postes, torres, caixas e câmaras subterrâneas; ancora fisicamente equipamentos e tabelas sem geometria. |

### 2.2 Alta Tensão (AT) e Interface AT/MT

| Camada | Nome | Tipo | Descrição |
| :--- | :--- | :--- | :--- |
| `CTAT` | Circuito de Alta Tensão | Tabela | Metadados dos circuitos de subtransmissão/alta tensão (≥ 69 kV). |
| `SSDAT` | Segmento de Rede AT | Linha | Trechos condutores de alta tensão. |
| `UNTRAT` | Unidade Transformadora AT/MT | Ponto | Instalação física do transformador de força na subestação. |
| `EQTRAT` | Equipamento Transformador AT/MT | Tabela | Parâmetros elétricos individuais dos transformadores AT/MT (enrolamentos, impedâncias e perdas). |
| `UNSEAT` | Unidade Seccionadora AT | Ponto | Disjuntores e chaves seccionadoras de AT. |
| `UNREAT` | Unidade Reguladora AT | Ponto | Reguladores de tensão em AT (quando existentes). |

### 2.3 Média Tensão (MT)

| Camada | Nome | Tipo | Descrição |
| :--- | :--- | :--- | :--- |
| `CTMT` | Circuito de Média Tensão | Tabela | Metadados dos alimentadores de MT que partem das subestações AT/MT. |
| `SSDMT` | Segmento de Rede MT | Linha | Trechos condutores da rede primária (≥ 2,3 kV e < 69 kV, ex.: 13,8 kV e 34,5 kV). |
| `UNTRMT` | Unidade Transformadora MT/BT | Ponto | Instalação física do transformador de distribuição (poste/cabine). |
| `EQTRMT` | Equipamento Transformador MT/BT | Tabela | Dados elétricos individuais dos transformadores MT/BT (permite modelar bancos trifásicos compostos por unidades monofásicas). |
| `UNSEMT` | Unidade Seccionadora MT | Ponto | Chaves fusíveis, religadores, disjuntores e seccionadoras de MT (essenciais para definir o estado aberto/fechado da rede). |
| `EQSE` | Equipamento Seccionador | Tabela | Detalhes nominais dos equipamentos de manobra/proteção. |
| `UNREMT` | Unidade Reguladora MT | Ponto | Reguladores de tensão instalados ao longo dos alimentadores de MT. |
| `UNCRMT` | Unidade Compensadora de Reativo MT | Ponto | Bancos de capacitores instalados na rede primária. |

### 2.4 Baixa Tensão (BT)

| Camada | Nome | Tipo | Descrição |
| :--- | :--- | :--- | :--- |
| `SSDBT` | Segmento de Rede BT | Linha | Trechos condutores da rede secundária (< 2,3 kV, ex.: 380/220 V ou 220/127 V). |
| `RAMLIG` | Ramal de Ligação | Linha | Trecho de ligação entre a rede BT/poste e o ponto de entrega do consumidor. |
| `UNSEBT` | Unidade Seccionadora BT | Ponto | Chaves/proteções na rede secundária. |
| `UNCRBT` | Unidade Compensadora de Reativo BT | Ponto | Bancos de capacitores em baixa tensão (quando existentes). |

### 2.5 Unidades Consumidoras, Geradoras e Iluminação Pública

| Camada | Nome | Tipo | Descrição |
| :--- | :--- | :--- | :--- |
| `UCAT_tab` | Unidade Consumidora AT | Tabela* | Consumidores do Grupo A atendidos em alta tensão (≥ 69 kV). |
| `UCMT_tab` | Unidade Consumidora MT | Tabela* | Consumidores do Grupo A atendidos em média tensão (subgrupos A4 e A3a). |
| `UCBT_tab` | Unidade Consumidora BT | Tabela* | Consumidores do Grupo B (residencial, comercial, rural, etc.). |
| `UGAT_tab` | Unidade Geradora AT | Tabela* | Usinas/geração conectadas em AT. |
| `UGMT_tab` | Unidade Geradora MT | Tabela* | Centrais geradoras e minigeração distribuída em MT. |
| `UGBT_tab` | Unidade Geradora BT | Tabela* | Microgeração distribuída conectada em BT. |
| `PIP` | Ponto de Iluminação Pública | Ponto/Tabela | Cargas de iluminação pública associadas à rede secundária. |

*\*Em versões mais recentes da BDGD, essas camadas são tabelas sem geometria direta (`_tab`), vinculadas espacialmente ao poste (`PONNOT`) via `PN_CON`, ao transformador (`UNTRMT`) via `UNI_TR_MT`, ou ao ponto de acoplamento via `PAC`.*

### 2.6 Catálogos e Tabelas Auxiliares

| Camada | Nome | Tipo | Descrição |
| :--- | :--- | :--- | :--- |
| `SEGCON` | Segmento Condutor | Tabela | Catálogo de cabos com resistência, reatância e limites de corrente (`R1`, `X1`, `R0`, `X0`, `CNOM`, `CMAX`). |
| `CRVCRG` | Curva de Carga Típica | Tabela | Perfis normalizados de 24 h em patamares de 15 minutos (`POT_01` a `POT_96`) para dia útil, sábado e domingo. |
| `BAR` | Barramento | Tabela/Ponto | Barramentos internos de subestações (verificar presença e tipo geométrico conforme a versão da BDGD). |

---

## 3. Principais Atributos por Camada

A lista abaixo destaca os atributos mais relevantes para **análise elétrica, agregação *bottom-up* e modelagem em grafos**. Sempre confira a grafia exata na versão específica do arquivo `.gdb` utilizada (alguns campos variam de nome entre revisões da ANEEL).

| Camada | Atributos Principais | Significado / Unidade |
| :--- | :--- | :--- |
| **`SUB`** | `COD_ID`, `DIST`, `NOM`, `POS` | Identificador único, código da distribuidora, nome da subestação e posse. |
| **`CTMT`** | `COD_ID`, `NOM`, `SUB`, `UNI_TR_AT`, `TEN_NOM` | Código do alimentador, nome, subestação de origem, trafo AT/MT supridor e tensão nominal de operação (kV ou V conforme tabela). |
| **`SSDMT` / `SSDBT`** | `COD_ID`, `PAC_1`, `PAC_2`, `CTMT`, `SUB`, `UNI_TR_MT` *(só BT)*, `FAS_CON`, `TIP_CND`, `COMP`, `ARE_LOC` | Nós inicial/final (`PAC`), vinculação hierárquica, fases (`A`, `B`, `C`, `N`), código do cabo (liga com `SEGCON`), **comprimento em metros** e área (`UB` urbana / `NU` não urbana). |
| **`SEGCON`** | `COD_ID`, `R1`, `X1`, `R0`, `X0`, `CNOM`, `CMAX`, `MAT_FAS`, `BIT_FAS` | Resistência e reatância de sequência positiva/zero ($\Omega/\text{km}$), correntes nominal e máxima (A), material e bitola do condutor. |
| **`UNTRMT` / `UNTRAT`** | `COD_ID`, `PAC_1`, `PAC_2`, `SUB`, `CTMT`, `UNI_TR_AT`, `POT_NOM`, `FAS_CON_P`, `FAS_CON_S`, `TEN_LIN_SE`, `TIP_TRAFO`, `SIT_ATIV` | Identificação da unidade transformadora, conexão topológica, potência nominal (kVA), fases no primário/secundário, tensão secundária de linha e status de operação. |
| **`EQTRMT` / `EQTRAT`** | `COD_ID`, `UNI_TR_MT` / `UNI_TR_AT`, `POT_NOM`, `TEN_PRI`, `TEN_SEC`, `TEN_TER`, `PER_FER`, `PER_TOT`, `R`, `XHL` | Detalhamento elétrico do equipamento: tensões por enrolamento, perdas no ferro (W), perdas totais (W), resistência (%) e reatância de curto-circuito (%). |
| **`UNSEMT`** | `COD_ID`, `PAC_1`, `PAC_2`, `CTMT`, `SUB`, `P_N_OPE`, `TIP_UNID` | Posição normal de operação (**`F`** = fechada, **`A`** = aberta) e tipo da chave (religador, chave fusível, disjuntor, etc.). |
| **`UCBT_tab` / `UCMT_tab`** | `COD_ID`, `SUB`, `CTMT`, `UNI_TR_MT` *(BT)*, `PN_CON`, `PAC`, `CLAS_SUB`, `CNAE`, `GRU_TAR`, `TIP_CC`, `CAR_INST`, `SIT_ATIV`, `FAS_CON`, `ENE_01`–`ENE_12`, `DEM_01`–`DEM_12` *(MT)* | Vinculação elétrica e espacial, classe/subclasse (residencial, comercial, rural, industrial), atividade econômica, grupo tarifário, curva típica (`TIP_CC`), carga instalada (kW), energia mensal dos últimos 12 meses (kWh) e demanda medida em MT (kW). |
| **`UGBT_tab` / `UGMT_tab`** | `COD_ID`, `SUB`, `CTMT`, `UNI_TR_MT` *(BT)*, `PN_CON`, `PAC`, `POT_INST`, `ENE_01`–`ENE_12`, `SIT_ATIV` | Potência instalada de geração (kW) e energia injetada/gerada mensal (kWh). |
| **`PONNOT`** | `COD_ID`, `TIP_PN`, `POS`, `ALT`, `ESF` | Identificador do poste/estrutura, tipo, posse, altura e esforço mecânico. |
| **`CRVCRG`** | `COD_ID`, `TIP_DIA`, `POT_01`–`POT_96` | Relaciona-se a `TIP_CC`; traz 96 valores de potência/demanda (intervalos de 15 min) separados por tipo de dia (`DU` = útil, `SA` = sábado, `DO` = domingo). |

---

## 4. Relacionamentos, Hierarquia e Topologia

### 4.1 Diagrama Entidade-Relacionamento e Hierarquia

Linhas sólidas indicam a **hierarquia elétrica** (da subestação até a ponta); linhas tracejadas indicam **tabelas de catálogo, equipamentos e referência espacial/perfil**.

```mermaid
flowchart TD
SUB["SUB<br/>Subestação (Polígono)"] --> UNTRAT["UNTRAT<br/>Transformador AT/MT"]
EQTRAT["EQTRAT<br/>Equip. Trafo AT/MT"] -.->|UNI_TR_AT| UNTRAT
UNTRAT -->|UNI_TR_AT| CTMT["CTMT<br/>Circuito de MT (Alimentador)"]
CTMT -->|CTMT| SSDMT["SSDMT<br/>Segmentos de Rede MT"]
CTMT -->|CTMT| UNSEMT["UNSEMT<br/>Chaves / Religadores MT"]
CTMT -->|CTMT| UCMT["UCMT_tab<br/>Consumidores MT (Grupo A)"]
CTMT -->|CTMT| UGMT["UGMT_tab<br/>Geradores MT"]
SSDMT --> UNTRMT["UNTRMT<br/>Transformador MT/BT"]
EQTRMT["EQTRMT<br/>Equip. Trafo MT/BT"] -.->|UNI_TR_MT| UNTRMT
UNTRMT -->|UNI_TR_MT| SSDBT["SSDBT<br/>Segmentos de Rede BT"]
UNTRMT -->|UNI_TR_MT| PIP["PIP<br/>Iluminação Pública"]
SSDBT --> RAMLIG["RAMLIG<br/>Ramal de Ligação"]
RAMLIG --> UCBT["UCBT_tab<br/>Consumidores BT (Grupo B)"]
UNTRMT -->|UNI_TR_MT| UGBT["UGBT_tab<br/>Geradores BT"]

SEGCON["SEGCON<br/>Catálogo de Cabos"] -.->|TIP_CND| SSDMT
SEGCON -.->|TIP_CND| SSDBT
PONNOT["PONNOT<br/>Postes / Estruturas"] -.->|PN_CON| UCBT
PONNOT -.->|PN_CON| UCMT
CRVCRG["CRVCRG<br/>Curvas de Carga (15 min)"] -.->|TIP_CC| UCBT
CRVCRG -.->|TIP_CC| UCMT
```

### 4.2 Diferença entre Chaves Hierárquicas, Topológicas e Espaciais

Para manipular corretamente a BDGD em um modelo de redes, existem **três tipos distintos de ligação**:

1. **Chaves hierárquicas (agregação *bottom-up*):**
* Permitem agrupar rapidamente todos os ativos pertencentes a uma subestação, alimentador ou transformador sem rodar algoritmos de grafo.
* Cadeia principal: `UCBT_tab.UNI_TR_MT` $\rightarrow$ `UNTRMT.COD_ID` $\rightarrow$ `UNTRMT.CTMT` $\rightarrow$ `CTMT.COD_ID` $\rightarrow$ `CTMT.SUB` $\rightarrow$ `SUB.COD_ID`.
* *Atenção:* nas tabelas filhas, o nome da coluna costuma ter *underscore* (`UNI_TR_MT`, `UNI_TR_AT`), enquanto o nome da camada pai não tem (`UNTRMT`, `UNTRAT`).

2. **Chaves topológicas (conectividade do grafo):**
* **`PAC_1` e `PAC_2` (Pontos de Acoplamento Comum):** são os códigos dos nós elétricos nas extremidades de cada elemento série (`SSDMT`, `SSDBT`, `UNTRMT`, `UNSEMT`, `RAMLIG`).
* Dois elementos estão eletricamente conectados quando compartilham o mesmo identificador `PAC`.
* Para respeitar a **operação radial real**, chaves em `UNSEMT` com `P_N_OPE = 'A'` (normalmente aberta) **não** devem formar arestas ativas no grafo da condição normal de operação.

3. **Chaves espaciais e de catálogo:**
* **`PN_CON` $\rightarrow$ `PONNOT.COD_ID`:** atribui coordenadas geográficas `(x, y)` às tabelas sem geometria (`UCBT_tab`, `UCMT_tab`, `UGBT_tab`, `UGMT_tab`).
* **`TIP_CND` $\rightarrow$ `SEGCON.COD_ID`:** associa parâmetros físicos ($R_1, X_1, R_0, X_0, I_{\max}$) a cada trecho `SSDMT`/`SSDBT`.
* **`TIP_CC` $\rightarrow$ `CRVCRG.COD_ID`:** associa cada consumidor à sua curva típica diária normalizada.

---

## 5. Como Fazer a Extração dos Dados

### 5.1 Obtenção da Base
1. Acesse o **Portal de Dados Abertos da ANEEL** e pesquise por **BDGD**.
2. Baixe o arquivo `.zip` da distribuidora e ano-base desejados e extraia a pasta `.gdb` em um diretório local (ex.: `data/raw/<DISTRIBUIDORA>_<DATA_BASE>.gdb`).
3. **Nunca faça commit da pasta `.gdb` no GitHub** (os arquivos costumam ultrapassar centenas de MB ou vários GB). Adicione ao `.gitignore`:

```gitignore
# Dados brutos e arquivos intermediários pesados
data/raw/
*.gdb/
*.zip
*.gpkg
*.parquet
```

### 5.2 Inspeção Visual Rápida (QGIS)
Antes de escrever scripts, recomenda-se abrir a base no **QGIS** para entender a cobertura geográfica e inspecionar visualmente subestações e alimentadores:
1. Menu **Camada → Adicionar Camada → Adicionar Camada Vetorial**.
2. Em **Tipo de Fonte**, selecione **Diretório** e em **Tipo**, escolha **OpenFileGDB**.
3. Aponte para a pasta `.gdb` e selecione apenas as camadas iniciais (`SUB`, `CTMT`, `SSDMT`, `UNTRMT`) para evitar lentidão ao carregar milhões de feições de uma só vez.

### 5.3 Extração Programática em Python

Instale as dependências recomendadas (o `pyogrio` utiliza o driver GDAL `OpenFileGDB` de forma significativamente mais rápida que o `fiona` tradicional):

```bash
pip install geopandas pyogrio pandas networkx matplotlib
```

#### Passo A — Listar todas as camadas, geometrias e testar leitura

```python
import pyogrio
import geopandas as gpd
import pandas as pd

CAMINHO_GDB = "data/raw/DISTRIBUIDORA_ANO_BASE.gdb"

# Lista todas as camadas e seus tipos geométricos (None = tabela sem geometria)
camadas = pyogrio.list_layers(CAMINHO_GDB)
df_camadas = pd.DataFrame(camadas, columns=["camada", "geometria"])
print(df_camadas.to_string(index=False))

# Inspecionar colunas exatas de uma camada sem carregar toda a tabela na memória
info_ssdmt = pyogrio.read_info(CAMINHO_GDB, layer="SSDMT")
print("\nTotal de registros em SSDMT:", info_ssdmt["features"])
print("CRS de SSDMT:", info_ssdmt["crs"])
print("Colunas de SSDMT:", list(info_ssdmt["fields"]))
```

#### Passo B — Extração filtrada por Subestação ou Alimentador

Como bases completas possuem milhões de linhas (especialmente `UCBT_tab`, `SSDBT` e `PONNOT`), utilize **`columns`** (seleção de atributos) e **`where`** (filtro SQL direto no GDAL) para extrair apenas o recorte de estudo:

```python
# 1. Ler subestações para escolher o COD_ID de interesse
subs = gpd.read_file(
CAMINHO_GDB,
layer="SUB",
engine="pyogrio",
columns=["COD_ID", "NOM"]
)
print(subs.head())

SUB_ALVO = subs.loc[0, "COD_ID"] # substitua pelo COD_ID desejado
filtro_sub = f"SUB = '{SUB_ALVO}'"

# 2. Carregar apenas os ativos da subestação alvo
ssdmt = gpd.read_file(
CAMINHO_GDB,
layer="SSDMT",
engine="pyogrio",
columns=["COD_ID", "PAC_1", "PAC_2", "CTMT", "SUB", "TIP_CND", "COMP", "FAS_CON"],
where=filtro_sub,
)

untrmt = gpd.read_file(
CAMINHO_GDB,
layer="UNTRMT",
engine="pyogrio",
columns=["COD_ID", "PAC_1", "PAC_2", "CTMT", "SUB", "POT_NOM", "TEN_LIN_SE"],
where=filtro_sub,
)

ucbt = gpd.read_file(
CAMINHO_GDB,
layer="UCBT_tab",
engine="pyogrio",
columns=["COD_ID", "CTMT", "SUB", "UNI_TR_MT", "PN_CON", "CLAS_SUB",
"TIP_CC", "CAR_INST", "SIT_ATIV"] + [f"ENE_{i:02d}" for i in range(1, 13)],
where=filtro_sub,
)

# 3. Tabela catálogo de cabos (pequena — pode ser lida inteira)
segcon = gpd.read_file(
CAMINHO_GDB,
layer="SEGCON",
engine="pyogrio",
columns=["COD_ID", "R1", "X1", "CNOM", "CMAX"],
)
```

#### Passo C — Enriquecimento por *Join* (Impedâncias e Geometria de UCs)

```python
# Associar impedância unitária aos trechos de MT e calcular R e X totais do trecho
# Atenção: COMP está em metros (m); R1 e X1 geralmente estão em ohm/km
ssdmt = ssdmt.merge(
segcon[["COD_ID", "R1", "X1", "CNOM", "CMAX"]],
left_on="TIP_CND",
right_on="COD_ID",
how="left",
suffixes=("", "_seg"),
).drop(columns=["COD_ID_seg"])

ssdmt["R_ohm"] = ssdmt["R1"] * (ssdmt["COMP"] / 1000.0)
ssdmt["X_ohm"] = ssdmt["X1"] * (ssdmt["COMP"] / 1000.0)

# Exemplo: atribuir coordenadas de postes (PONNOT) às UCs de BT sem geometria
ponnot = gpd.read_file(
CAMINHO_GDB,
layer="PONNOT",
engine="pyogrio",
columns=["COD_ID", "geometry"],
)

ucbt_geo = gpd.GeoDataFrame(
ucbt.merge(
ponnot.rename(columns={"COD_ID": "PN_CON"}),
on="PN_CON",
how="left",
),
geometry="geometry",
crs=ponnot.crs,
)
```

#### Passo D — Salvamento em Formato Intermediário

Evite **Shapefile (`.shp`)**, pois ele trunca nomes de colunas com mais de 10 caracteres e corrompe atributos da BDGD. Prefira **GeoPackage (`.gpkg`)** ou **GeoParquet (`.parquet`)**:

```python
# Salvar recortes processados para reuso rápido nos notebooks
ssdmt.to_parquet("data/processed/ssdmt_sub.parquet")
untrmt.to_parquet("data/processed/untrmt_sub.parquet")
ucbt_geo.to_parquet("data/processed/ucbt_sub.parquet")

# Alternativa compatível diretamente com QGIS:
# ssdmt.to_file("data/processed/rede_sub.gpkg", layer="SSDMT", driver="GPKG")
```

---

## 6. Pontos de Atenção, Qualidade de Dados e Limitações

Antes de alimentar modelos de agregação ou algoritmos de *greenfield planning*, vale aplicar verificações sistemáticas:

1. **Unidades de medida:**
* `COMP` está em **metros**, enquanto `R1` e `X1` na `SEGCON` costumam estar em **$\Omega/\text{km}$** (dividir `COMP` por `1000` antes de multiplicar).
* Sempre conferir se `TEN_NOM` / `TEN_LIN_SE` está expressa em **V** ou **kV** em cada camada.
* `POT_NOM` de transformadores geralmente está em **kVA** (`UNTRMT`), enquanto `CAR_INST`, `DEM_xx` e `POT_INST` costumam estar em **kW** e `ENE_xx` em **kWh**.
2. **Sistemas de Coordenadas (CRS):**
* Não use `gdf.geometry.length` ou `gdf.geometry.distance()` diretamente em `EPSG:4674`, pois o resultado sai em **graus**, não em metros. Converta para UTM (ex.: `gdf.to_crs(epsg=31983)` para o fuso 23S no Centro-Oeste/Sudeste) ou utilize o atributo `COMP`.
3. **Inconsistências topológicas comuns:**
* Trechos isolados ("ilhas") desconectados da subestação por falha de cadastro de `PAC_1`/`PAC_2`.
* Fechamento indevido de anéis se chaves normalmente abertas (`UNSEMT` com `P_N_OPE = 'A'`) forem incluídas como arestas ativas.
* Transformadores ou UCs com `CTMT`, `SUB` ou `UNI_TR_MT` nulos/órfãos (sem correspondência na tabela pai).
* `TIP_CND` sem correspondência em `SEGCON`, gerando `NaN` nas impedâncias.
4. **Inconsistências comerciais / de carga:**
* Filtrar ou sinalizar unidades desativadas (`SIT_ATIV`) e registros com `ENE_01`–`ENE_12` todos zerados ou nulos.
* A BDGD traz o **consumo acumulado mensal** (`ENE_01`–`ENE_12`) e não medições horárias individuais reais; para estimação de demanda de ponta, é necessário combinar com a tabela `CRVCRG` (curvas típicas) ou fatores de carga/coincidência.
* Por requisitos de privacidade (LGPD), dados pessoais de clientes não constam na base e as coordenadas das UCs frequentemente coincidem com o poste (`PONNOT`) ou ficam omitidas em tabelas `_tab`.
5. **Reprodutibilidade entre versões:**
* O esquema da BDGD recebe ajustes periódicos da ANEEL. Registre sempre no `README.md` do projeto qual distribuidora, ano-base e versão da BDGD foram utilizados.

---

## 7. Checklist de Validação da Extração

- [ ] Todas as camadas necessárias estão listadas e com CRS identificado.
- [ ] Percentual de registros sem chave pai (`SUB`, `CTMT`, `UNI_TR_MT`, `PN_CON`, `TIP_CND`) medido e documentado.
- [ ] Chaves `UNSEMT` classificadas entre `F` (fechada) e `A` (aberta).
- [ ] Unidades consumidoras inativas ou com energia nula identificadas.
- [ ] Recortes salvos em `.parquet` ou `.gpkg` dentro de `data/processed/` (fora do versionamento do Git).
- [ ] Próxima etapa: documentar a **metodologia de agregação *bottom-up*** (`docs/agregacao_rede.md`).

