# Backend Specification
<!-- yourlab: capability=despesas-caixa; module=despesas-caixa -->

## Purpose

Por definir.

## Requirements

### Requirement: Uma linha por despesa, com categoria
<!-- yourlab: id=FR-05; type=functional; priority=high; module=Backend -->

O sistema SHALL guardar cada despesa em `despesa_caixa` com casa, dia, categoria (FORNECEDOR, ORDENADO_CASH, FERIADO, OUTROS), valor maior que zero e descrição. A gravação SHALL ser linha a linha, nunca apagando e recriando as linhas do dia.

### Requirement: Campos obrigatórios por categoria
<!-- yourlab: id=FR-06; type=functional; priority=high; module=Backend -->

Uma despesa FORNECEDOR SHALL ter fornecedor (a partir da fase 05). Uma despesa ORDENADO_CASH ou FERIADO SHALL ter funcionário.

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-002; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

#### Scenario: Extra sem funcionário
<!-- yourlab: id=TC-014; requirementId=FR-06 -->
- **WHEN** o gerente grava um extra de 600,00 € sem escolher funcionário
- **THEN** o sistema recusa e pede o funcionário

### Requirement: Compra com fatura conta uma vez
<!-- yourlab: id=FR-07; type=functional; priority=medium; module=Backend -->

Uma despesa ligada a uma fatura (`faturaID`) SHALL NOT entrar no food cost pela despesa, só pela fatura.

### Requirement: Totais do mês sem dupla digitação
<!-- yourlab: id=TC-01; type=functional; priority=high; module=Backend -->

Os totais por categoria do mês SHALL ser a soma das linhas ativas.

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-003; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

#### Scenario: Julho da folha
<!-- yourlab: id=TC-015; requirementId=TC-01 -->
- **WHEN** as despesas de julho são as da especificação da folha
- **THEN** fornecedores = 22 891,04 €, extras = 857,32 €, outros = 1 148,53 € e total = 24 896,89 €

### Requirement: Linhas antigas preservadas
<!-- yourlab: id=FR-08; type=functional; priority=high; module=Backend -->

As linhas existentes de `fecho_financeiro_item` SHALL ficar inalteradas e aparecer como "não classificado".

### Requirement: Despesas auditadas
<!-- yourlab: id=RNF-02; type=non_functional; priority=high; module=Backend -->

Criar, editar ou desativar uma despesa SHALL emitir um evento de auditoria.
