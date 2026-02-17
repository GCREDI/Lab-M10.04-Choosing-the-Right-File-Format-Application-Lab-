Scenario Analysis
Scenario 1: Streaming Clickstream Ingestion

Selected Format: JSON

Justification:

Write pattern: streaming, high volume → JSON soporta inserciones continuas

Read pattern: exploratorio → JSON legible para debugging

Schema: flexible → JSON permite evolucionar

Performance: escritura rápida, lectura inmediata

Interoperability: legible, universal

Trade-offs: mayor tamaño vs velocidad

Scenario 2: Daily Sales Analytics

Selected Format: Parquet

Justification:

Write pattern: batch diario

Read pattern: analítico, agregaciones → solo algunas columnas

Schema: estable

Performance: Column pruning + compresión → consultas rápidas y almacenamiento eficiente

Interoperability: herramientas analíticas soportan Parquet

Trade-offs: menos legible, necesita herramientas especializadas

Scenario 3: Data Exchange with External Partners

Selected Format: CSV

Justification:

Write pattern: batch moderado

Read pattern: universal, fácil de abrir

Schema: estable

Performance: suficiente para volúmenes moderados

Interoperability: máxima compatibilidad

Trade-offs: no optimizado para analytics, mayor tamaño vs legibilidad

Scenario 4: Ad-Hoc Analyst Exploration

Selected Format: CSV

Justification:

Write pattern: exploratorio

Read pattern: rápido inspeccionable

Schema: flexible, aún no definido

Performance: pequeño volumen → CSV suficiente

Interoperability: legible, fácil de abrir

Trade-offs: no eficiente para consultas grandes

Scenario 5: Long-Term Archival Storage

Selected Format: ORC

Justification:

Write pattern: append-only

Read pattern: ocasional, analítico

Schema: estable

Performance: compresión alta → almacenamiento barato

Interoperability: herramientas de big data soportan ORC

Trade-offs: no legible, necesita herramientas especializadas

2️⃣ Decision Table
Scenario	Selected Format	Primary Justification	Read Pattern	Write Pattern	Schema	Performance	Interoperability	Trade-offs
Streaming Clickstream	JSON	Flexible + rápido	Exploratory	Streaming	Flexible	Fast writes	Universal	Mayor tamaño
Daily Sales Analytics	Parquet	Column pruning + compression	Analytical	Batch	Stable	Fast analytics	Specialized	Legibilidad baja
Data Exchange	CSV	Legible + universal	Moderate	Batch	Stable	Adequate	Universal	No optimizado analytics
Ad-Hoc Exploration	CSV	Quick inspection	Exploratory	Small batch	Flexible	Adequate	Universal	No escalable
Long-Term Archive	ORC	Compression + storage cost	Occasional analytics	Append-only	Stable	Efficient	Specialized	No legible
3️⃣ Justification Details
Scenario 1 – Streaming Clickstream

Read/write: streaming, alta frecuencia → JSON

Schema: evoluciona → JSON flexible

Performance: escritura rápida, lectura inmediata

Interoperability: legible, universal

Trade-offs: mayor tamaño

Scenario 2 – Daily Sales Analytics

Read/write: batch diario → Parquet optimizado

Schema: estable

Performance: Column pruning + compresión → consultas rápidas

Interoperability: soportado por herramientas analíticas

Trade-offs: legibilidad baja

Scenario 3 – Data Exchange

Read/write: batch moderado

Schema: estable

Performance: suficiente para volumen moderado

Interoperability: universal → CSV

Trade-offs: no optimizado analytics

Scenario 4 – Ad-Hoc Exploration

Read/write: exploratorio, pequeño volumen

Schema: flexible

Performance: suficiente → CSV

Interoperability: legible, inspección rápida

Trade-offs: no eficiente para grandes datos

Scenario 5 – Long-Term Archive

Read/write: append-only

Schema: estable

Performance: compresión alta → ORC

Interoperability: compatible con big data tools

Trade-offs: no legible

4️⃣ Decision Framework

Format Selection Decision Tree:

Primary access pattern:

Analytical → Parquet, ORC

Transactional/full row → CSV, JSON

Exploratory → CSV, JSON

Write pattern:

Streaming → JSON, CSV

Batch → Parquet, ORC

Append-only → Parquet, ORC

Schema evolution:

Yes → JSON, Parquet

No → CSV, Parquet, ORC

Interoperability:

Universal → CSV, JSON

Specialized tools OK → Parquet, ORC

Primary concern:

Storage cost → Parquet, ORC

Query performance → Parquet, ORC

Human readability → CSV, JSON

Universal compatibility → CSV, JSON