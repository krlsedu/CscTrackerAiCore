Release Notes - v26.53.001

Abaixo estão as notas de atualização para a versão v26.53.001. Esta versão foca na evolução da observabilidade e rastreabilidade operacional do pipeline de inteligência artificial através da introdução de telemetria detalhada de erros no ClickHouse. Com isso, os mecanismos de rotação de chaves e processamento de IA passam a registrar falhas de forma centralizada e resiliente, mitigando perda de visibilidade e facilitando diagnósticos rápidos em produção.

## 🚀 Features
* **Observabilidade e Telemetria de IA:** Implementação de telemetria especializada para captura e persistência de falhas (`ai_errors`) durante o ciclo de processamento de inteligência artificial. A alteração reestrutura a camada de banco de dados para ingestão contínua de métricas de erro no ClickHouse, integra o registro de falhas nas rotinas de rotação de credenciais (`ApiKeyRotator`) e no orquestrador principal de modelos (`IaProcessor`), além de expandir a suíte de testes com validações rigorosas de resiliência e telemetria (`csctracker_ai_core/service/ClickHouseDb.py`).
  * *Commit: `4cbb208` | Autor: @krlsedu*

## 🐛 Fixes
*(Nenhuma alteração desta categoria nesta versão)*

## 🔧 Chore
*(Nenhuma alteração desta categoria nesta versão)*