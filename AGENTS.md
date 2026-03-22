# AGENTS.md

## Projeto
SCI é a base inicial do sistema LabCal, voltado à gestão de laboratório de calibração de instrumentos.

## Fonte de verdade
Use como referência principal:
- `docs/requisitos-funcionais.md`
- documentação funcional do projeto
- estrutura atual do código

Quando houver divergência entre o código atual e a documentação funcional, priorize a documentação e proponha ajustes incrementais.

## Objetivo atual
Nesta fase, o foco principal é o módulo logístico do instrumento.

Ainda não implementar cálculos metrológicos avançados, incerteza expandida, certificado completo ou fluxos externos complexos, a menos que isso seja explicitamente solicitado.

## Diretrizes de implementação
- Trabalhar em incrementos pequenos e revisáveis.
- Explicar antes de refatorar.
- Não fazer mudanças amplas sem necessidade clara.
- Sempre indicar como validar localmente.
- Sempre sugerir testes quando houver regra de negócio.
- Ao alterar entidades, considerar também DTOs, migrations, repositories e services.

## Estilo arquitetural
- Controllers finos
- Services com regra de negócio
- Repositories objetivos
- Entidades simples
- Evitar complexidade prematura

## Stack
- Java 25
- Spring Boot
- Maven
- Spring Web
- Spring Data JPA
- Flyway
- H2 para ambiente local inicial

## Convenções
- Preferir `record` para DTOs quando apropriado
- Usar linguagem de domínio em português quando fizer sentido
- Código fácil de revisar e com nomes claros

## Regras de domínio importantes
O sistema deve garantir rastreabilidade do instrumento desde a entrada no laboratório até a finalização.

Evitar modelar o fluxo com um único status se a documentação exigir mais de um eixo.
Preferir a separação entre:
- localização física
- etapa do processo

## Escopo prioritário
1. cadastro e entrada do instrumento
2. fluxo logístico interno
3. triagem
4. rastreabilidade e histórico
5. preparação para calibração

## Fora do escopo imediato
- cálculos completos de calibração
- automações não pedidas
- integrações complexas
- autenticação/autorização avançada antes do núcleo do domínio estabilizar

## Como responder em tarefas de código
- resumir o objetivo
- listar os arquivos alterados
- implementar o menor incremento viável
- explicar como validar
- evitar tocar em arquivos não relacionados