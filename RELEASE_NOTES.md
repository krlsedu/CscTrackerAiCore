Release Notes - v26.49.001

Abaixo estão as notas de atualização para a versão v26.49.001. Esta versão implementa a instrumentação e persistência de métricas de tokens em cache (`tokens_cached`) juntamente com o cálculo de desconto financeiro associado nas chamadas de modelos de linguagem. Com essas alterações, o sistema aprimora a acurácia da telemetria de consumo de IA e viabiliza uma auditoria precisa de custos operacionais no ClickHouse, assegurada por novos testes automatizados de resiliência e telemetria.

## 🚀 Features
* **Telemetria / Core de IA:** Implementação da coleta, processamento e persistência da métrica de tokens em cache (`tokens_cached`) e cálculo de desconto de custo por requisição ao processar chamadas de LLM. A mudança estende o pipeline de telemetria e o esquema de armazenamento no ClickHouse para registrar o reaproveitamento de contexto em modelos generativos, mitigando distorções no faturamento estimado e viabilizando a auditoria detalhada de economia proporcionada por caching (`csctracker_ai_core/service/Telemetry.py`).
  * *Commit: `568947c` | Autor: @krlsedu*

## 🐛 Fixes
*(Nenhuma alteração desta categoria nesta versão)*

## 🔧 Chore
*(Nenhuma alteração desta categoria nesta versão)*