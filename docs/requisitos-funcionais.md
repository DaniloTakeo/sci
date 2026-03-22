# LabCal — Requisitos Funcionais v0.3

> Fonte convertida de `LabCal_Requisitos_Funcionais_v0_3.docx` para uso operacional no repositório e pelo Codex.

## Metadados

| Campo | Valor |
|---|---|
| Versão | 0.2 |
| Status | Rascunho consolidado |
| Escopo | Fluxo logístico |
| Base | Decisões funcionais discutidas |

**Objetivo desta versão:** consolidar o fluxo logístico do instrumento desde a verificação cadastral no SCI até a devolução ao cliente ou descarte, incluindo triagem, calibração interna/externa, exceções operacionais, evidências obrigatórias e critérios de encerramento do processo.

## 1. Objetivo

Este documento registra os requisitos funcionais do módulo de logística do sistema LabCal e sua integração com o contexto de calibração. O foco está na rastreabilidade do instrumento, nas decisões logísticas e no tratamento das exceções operacionais observadas no processo do laboratório.

## 2. Escopo

- verificação de cadastro do instrumento no SCI e cadastro quando necessário;
- classificação do instrumento como comum ou padrão;
- controle de entrada física, entrada sistêmica e movimentações logísticas;
- triagem técnica inicial e decisão sobre capacidade do laboratório;
- encaminhamento para calibração interna, calibração externa, manutenção ou descarte;
- retorno do módulo de calibração ao fluxo logístico;
- tratamento de instrumentos fora de tolerância com decisão formal do cliente;
- controle de saída, entrega, encerramento do processo e descarte.

## 3. Definições e premissas de negócio

- **SCI:** Sistema de Calibração de Instrumentos utilizado como base cadastral oficial do laboratório.
- **Instrumento comum:** Instrumento submetido ao fluxo regular de calibração para uso operacional pelo cliente.
- **Instrumento padrão:** Instrumento de alta confiabilidade metrológica utilizado como referência para calibração de outros instrumentos.
- **Entrada física:** Condição em que o instrumento já se encontra na sala de logística, porém ainda sem entrada sistêmica formal.
- **Entrada sistêmica:** Registro formal da entrada do instrumento no sistema, condição obrigatória para avanço ao ambiente interno do laboratório.
- **Cliente:** Área demandante, setor interno ou entidade equivalente responsável pelo instrumento.
- **Engenharia:** Instância autorizada do cliente para aceitar formalmente instrumento fora de tolerância.
- **Calibração garante o passado e não o futuro:** Premissa metrológica segundo a qual a calibração atesta a condição do instrumento até o momento da verificação, sem garantir seu comportamento futuro até o vencimento.

## 4. Modelo operacional do instrumento

### 4.1 Eixos de controle

O sistema deve controlar o instrumento em dois eixos independentes e complementares: **localização física** e **etapa do processo**. A localização física indica onde o instrumento está; a etapa do processo indica em que fase operacional ele se encontra.

### 4.2 Critério objetivo de aptidão

Para fins logísticos, o instrumento é considerado apto para calibração quando possui os elementos necessários à execução do procedimento aplicável. A aptidão não depende da presença de todos os acessórios do conjunto original, mas da completude funcional requerida para a calibração específica.

## 5. Visão geral do fluxo funcional

- o instrumento é apresentado ao laboratório e permanece fisicamente na área de logística até regularização sistêmica;
- o sistema verifica a existência de cadastro no SCI;
- na ausência de cadastro, o instrumento deve ser cadastrado e classificado como comum ou padrão antes da entrada sistêmica;
- a entrada sistêmica formaliza a permanência do instrumento no fluxo interno;
- o instrumento é submetido à triagem técnica inicial;
- o resultado da triagem define encaminhamento para calibração interna, calibração externa, manutenção/ajuste ou descarte;
- quando houver calibração, o contexto de calibração devolve ao fluxo logístico um resultado consolidado;
- a logística registra a destinação final e encerra o processo somente na saída física registrada do instrumento ou no descarte concluído.

## 6. Requisitos funcionais

### 6.1 Cadastro, identificação e entrada

- **RF-001** - O sistema deve verificar se o instrumento já está cadastrado no SCI antes de permitir sua entrada sistêmica no laboratório.
- **RF-002** - O sistema deve impedir a formalização da entrada sistêmica de instrumentos não cadastrados no SCI.
- **RF-003** - Quando o instrumento não estiver cadastrado no SCI, o sistema deve permitir o cadastro prévio obrigatório do instrumento.
- **RF-004** - No cadastro inicial, o sistema deve exigir a classificação do instrumento como comum ou padrão.
- **RF-005** - O sistema deve permitir o registro da entrada física do instrumento em área de logística antes da entrada sistêmica, mantendo o item bloqueado para avanço interno até a regularização cadastral.
- **RF-006** - O sistema deve formalizar a entrada sistêmica do instrumento somente após validação de cadastro existente ou conclusão do novo cadastro.
- **RF-007** - O sistema deve registrar a movimentação de entrada do instrumento com rastreabilidade mínima de data, hora e responsável.
- **RF-008** - O sistema deve manter o histórico de movimentações do instrumento desde a entrada até a finalização do processo.
- **RF-009** - O sistema deve permitir o cadastro de acessórios associados ao instrumento no ato cadastral.
- **RF-010** - O sistema deve permitir o armazenamento de fotografia do instrumento completo como evidência de conferência física e de acessórios.
- **RF-011** - O sistema deve registrar a identificação principal do instrumento e suportar conferência posterior pelo técnico responsável.
- **RF-012** - Quando a identificação do instrumento estiver incompleta, ilegível, ausente ou divergente, o sistema deve permitir ao técnico registrar identificação complementar ou nova identificação criada no laboratório.
- **RF-013** - O sistema deve suportar o registro do método de marcação adotado para a nova identificação, incluindo gravação com lápis pneumático ou técnica equivalente quando fisicamente viável.

### 6.2 Controle logístico, estados e triagem técnica

- **RF-014** - O sistema deve controlar separadamente a localização física do instrumento e a etapa do processo em que ele se encontra.
- **RF-015** - O sistema deve permitir que a etapa do processo seja apresentada de forma visual em fluxo do tipo quadro de raias/Kanban, sem substituir o registro do estado do objeto.
- **RF-016** - Após a entrada sistêmica, o sistema deve encaminhar o instrumento para triagem técnica inicial.
- **RF-017** - O sistema deve permitir o registro do resultado da triagem técnica inicial.
- **RF-018** - O sistema deve distinguir, na triagem, instrumentos aptos e não aptos para calibração com base na completude funcional requerida para o procedimento aplicável.
- **RF-019** - O sistema deve permitir o registro da decisão de capacidade do laboratório para instrumentos aptos à calibração.
- **RF-020** - O sistema deve permitir classificar como fora da capacidade do laboratório casos de tipo não atendido, faixa não coberta, incerteza incompatível, falta de padrão, falta de recurso interno ou indisponibilidade temporária.
- **RF-021** - Quando o instrumento estiver apto e dentro da capacidade do laboratório, o sistema deve encaminhá-lo para calibração interna.
- **RF-022** - Quando o instrumento estiver apto e fora da capacidade do laboratório, o sistema deve encaminhá-lo para calibração externa em laboratório parceiro.
- **RF-023** - Quando o instrumento não estiver apto para calibração, o sistema deve permitir encaminhamento para manutenção/ajuste ou descarte.
- **RF-024** - O sistema deve registrar justificativa e responsável para toda decisão tomada na triagem técnica inicial.
- **RF-025** - Quando a manutenção/ajuste ocorrer internamente antes da calibração, o sistema deve permitir o encaminhamento direto do instrumento para calibração após a conclusão da manutenção.
- **RF-026** - Quando a manutenção/ajuste ocorrer externamente antes da calibração, o sistema deve exigir retorno do instrumento ao fluxo logístico para continuidade do processo.

### 6.3 Exceções operacionais

- **RF-027** - Quando todas as formas de identificação do instrumento estiverem ilegíveis ou divergentes, o sistema deve permitir a abertura de investigação para tentativa de identificação do item.
- **RF-028** - Se a investigação de identificação falhar, o sistema deve permitir registrar decisão do cliente entre recadastro com novo histórico ou descarte por falta de rastreabilidade.
- **RF-029** - Quando houver ausência de acessório crítico para a calibração, o sistema deve permitir solicitar o envio do acessório e manter o instrumento em espera por até 3 dias.
- **RF-030** - Ultrapassado o prazo de espera por acessório crítico sem regularização, o sistema deve encaminhar o instrumento para área de instrumentos sem uso.
- **RF-031** - Quando o instrumento permanecer parado aguardando definição operacional, o sistema deve controlar prazo máximo de 7 dias antes de seu encaminhamento para área de instrumentos sem uso.
- **RF-032** - Quando o cliente não responder sobre instrumento fora de tolerância, o sistema deve permitir registrar o esgotamento das tentativas de contato por telefone e e-mail antes de assumir canibalização e descarte.
- **RF-033** - O sistema não deve prever cancelamento do processo por desistência do cliente no contexto deste laboratório, por se tratar de processo mandatório interno.

### 6.4 Calibração interna e retorno ao fluxo logístico

- **RF-034** - O sistema deve tratar o módulo de calibração como contexto responsável por processar a calibração interna e devolver o instrumento ao fluxo logístico com resultado consolidado.
- **RF-035** - O sistema deve aceitar como resultados possíveis da calibração interna: conforme, conforme após ajuste e fora de tolerância sem recuperação viável.
- **RF-036** - Para fins logísticos, o sistema deve tratar os resultados conforme e conforme após ajuste como equivalentes quanto à aptidão para seguir o fluxo normal de devolução.
- **RF-037** - Quando o instrumento estiver conforme dentro das tolerâncias, o módulo de calibração deve poder aplicar a metodologia de frequência de Schummacher para eventual extensão do prazo de validade, respeitado o limite máximo definido pelo laboratório.
- **RF-038** - Quando o instrumento estiver fora das tolerâncias, mas puder ser ajustado com sucesso, o módulo de calibração deve registrar a condição inicial e a condição final após o ajuste no certificado.
- **RF-039** - Quando houver conformidade após ajuste, o módulo de calibração deve poder aplicar a metodologia de frequência de Schummacher para eventual redução do prazo de validade, respeitada a progressão mínima definida pelo laboratório.
- **RF-040** - Quando o instrumento permanecer fora das tolerâncias sem possibilidade de ajuste, ou quando o ajuste falhar, o sistema deve devolvê-lo ao fluxo logístico como não apto.
- **RF-041** - Sempre que houver desvio fora de tolerância, o sistema deve prever a emissão de relatório para o cliente, destinado à análise da engenharia quanto à gravidade e ao impacto do desvio.

### 6.5 Calibração externa

- **RF-042** - Quando o instrumento for encaminhado para calibração externa, o sistema deve registrar a saída física e sistêmica para `CALIBRACAO_EXTERNA`.
- **RF-043** - O sistema deve permitir o controle da localização física do instrumento durante o período em laboratório parceiro.
- **RF-044** - Após 20 dias de permanência externa, o sistema deve suportar regra operacional para realização de follow-ups semanais telefônicos e por e-mail ao parceiro.
- **RF-045** - No retorno do instrumento do parceiro, o sistema deve alterar sua localização para `AGUARDANDO_ANALISE` e permitir continuidade do fluxo logístico.
- **RF-046** - O sistema deve permitir o registro do certificado devolvido pelo laboratório parceiro.
- **RF-047** - O sistema deve prever funcionalidade futura de leitura automática do certificado externo para identificação do status operacional do instrumento e alimentação do sistema interno.
- **RF-048** - Quando a leitura automática do certificado externo falhar, o sistema deve permitir o lançamento manual do resultado da análise.
- **RF-049** - Quando o resultado da calibração externa indicar condição fora de tolerância, o sistema deve permitir o mesmo tratamento de decisão com o cliente aplicável ao resultado não conforme de calibração interna.

### 6.6 Instrumento fora de tolerância e decisão do cliente

- **RF-050** - Quando o instrumento retornar ao fluxo logístico como fora de tolerância sem recuperação viável, o sistema deve exigir notificação formal ao cliente.
- **RF-051** - O sistema deve registrar a decisão do cliente sobre o destino do instrumento não conforme.
- **RF-052** - O sistema deve permitir duas decisões do cliente para instrumento fora de tolerância sem recuperação viável: descarte pelo laboratório ou recebimento do instrumento nas condições atuais.
- **RF-053** - Quando o cliente optar pelo descarte, o sistema deve registrar a autorização, a movimentação e a conclusão do descarte.
- **RF-054** - Quando o cliente optar por receber o instrumento nas condições atuais, o sistema deve exigir evidência formal do aceite por e-mail.
- **RF-055** - O sistema deve vincular o aceite formal por e-mail à calibração correspondente como evidência.
- **RF-056** - O sistema deve restringir o aceite formal de instrumento fora de tolerância à instância autorizada de Engenharia.
- **RF-057** - Quando o cliente aceitar receber o instrumento fora de tolerância, o sistema deve registrar a transferência de responsabilidade pelo uso para o cliente.
- **RF-058** - Quando o cliente aceitar receber o instrumento fora de tolerância, o sistema deve indicar que a etiqueta de calibração deverá sinalizar a condição fora de tolerância e o aceite do cliente.
- **RF-059** - O sistema deve permitir que o módulo de calibração registre, quando solicitado pelo cliente, a existência de tabela de correção associada ao certificado.
- **RF-060** - Quando não houver resposta do cliente após esgotamento dos contatos formais, o sistema deve permitir a conclusão do fluxo por canibalização e descarte.

### 6.7 Etiqueta, certificado, saída e encerramento

- **RF-061** - O sistema deve considerar obrigatória a emissão de etiqueta legível e válida para instrumentos liberados para uso em produção.
- **RF-062** - O sistema deve impedir a liberação operacional de instrumentos sem etiqueta legível ou fora do prazo de validade.
- **RF-063** - O sistema deve permitir o acesso do cliente ao certificado pelo sistema, dispensando anexo manual nos casos ordinários de laboratório interno.
- **RF-064** - Quando houver tabela de correção, o sistema deve exigir a vinculação do certificado e da tabela antes da liberação final do instrumento.
- **RF-065** - A calibração deve ser considerada encerrada quando o técnico concluir a calibração, emitir certificado e etiqueta e devolver fisicamente o instrumento para a sala de logística, em área de aguardando saída.
- **RF-066** - O sistema deve permitir a saída do instrumento somente quando a saída sistêmica for registrada pela logística.
- **RF-067** - No ato de saída ao cliente, o sistema deve registrar protocolo de entrega, aceite de recebimento, data, hora e responsável.
- **RF-068** - O processo completo deve ser considerado finalizado quando o instrumento sair fisicamente do laboratório e a saída estiver registrada no sistema, ou quando o descarte for concluído.
- **RF-069** - Quando o descarte for realizado pelo laboratório, o sistema deve desativar o instrumento no sistema e registrar a canibalização física do item.
- **RF-070** - Quando houver canibalização, o sistema deve permitir o registro do envio de peças úteis para a área de manutenção do laboratório.

## 7. Regras gerais de rastreabilidade

- Toda transição relevante do instrumento deve possuir rastreabilidade mínima de data, hora, responsável e justificativa quando aplicável.
- A localização física do instrumento e a fase do processo não devem ser tratadas como conceitos idênticos, ainda que se relacionem operacionalmente.
- O histórico do instrumento deve preservar evidências de cadastro, acessórios, fotografia, movimentações, certificados, e-mails de aceite e registros de descarte.
- Em caso de uso fora de tolerância aceito pelo cliente, o aceite por e-mail deve permanecer vinculado à calibração correspondente como evidência auditável.

## 8. Fluxo funcional consolidado

1. Instrumento é apresentado ao laboratório e permanece fisicamente em área de logística aguardando regularização sistêmica.
2. Sistema verifica se o instrumento já está cadastrado no SCI.
3. Se não houver cadastro, o instrumento é cadastrado e classificado como comum ou padrão.
4. Entrada sistêmica é formalizada e a movimentação inicial é registrada.
5. Instrumento segue para triagem técnica inicial.
6. Na triagem, são avaliados identificação, rastreabilidade, completude funcional para calibração e capacidade do laboratório.
7. Se houver identificação ilegível ou divergente, abre-se investigação; se a identificação não for resolvida, o cliente decide entre recadastro com novo histórico ou descarte.
8. Se faltar acessório crítico, solicita-se envio e o sistema mantém o instrumento em espera por até 3 dias; após isso, o item segue para área sem uso.
9. Se o instrumento estiver apto e dentro da capacidade, ele é encaminhado para calibração interna.
10. Se o instrumento estiver apto e fora da capacidade, ele é encaminhado para calibração externa.
11. Se o instrumento estiver inapto, ele é direcionado para manutenção ou descarte conforme a decisão operacional.
12. Na calibração interna, o contexto de calibração devolve resultado conforme, conforme após ajuste ou fora de tolerância sem recuperação viável.
13. Na calibração externa, o instrumento sai sistemicamente para `CALIBRACAO_EXTERNA`, recebe follow-up semanal após 20 dias e retorna para `AGUARDANDO_ANALISE`, com leitura automática do certificado e fallback manual.
14. Se o resultado final for conforme ou conforme após ajuste, o instrumento segue para devolução normal ao cliente.
15. Se o resultado final for fora de tolerância sem recuperação viável, a logística notifica o cliente para decisão entre descarte ou recebimento nas condições atuais.
16. Se o cliente aceitar o uso nas condições atuais, o aceite por e-mail é anexado como evidência e o instrumento segue com etiqueta indicando fora de tolerância; o certificado pode incluir tabela de correção quando aplicável.
17. Se o cliente optar por descarte ou não responder após esgotamento dos contatos, o instrumento é canibalizado, desativado no sistema e as peças úteis são direcionadas para manutenção.
18. A calibração termina quando certificado e etiqueta são emitidos e o técnico devolve o instrumento à logística.
19. O processo termina quando a logística registra a saída sistêmica e o instrumento deixa fisicamente o laboratório, ou quando o descarte é concluído.

## 9. Matriz de estados do módulo logístico

### 9.1 Premissa de modelagem

O módulo logístico deve controlar o instrumento por dois eixos independentes: a **etapa do processo**, que representa a situação operacional do item no fluxo, e a **localização física**, que representa onde o instrumento se encontra materialmente. Os dois controles podem coexistir e ser apresentados em interface visual do tipo quadro de raias.

### 9.2 Estados do processo e localizações físicas (consolidação)

| Localização física | Etapa do processo |
|---|---|
| `AGUARDANDO_ENTRADA`; `LOGISTICA`; `LABORATORIO`; `CALIBRACAO_EXTERNA`; `AGUARDANDO_ANALISE`; `AGUARDANDO_SAIDA`; `COM_CLIENTE`; `AREA_SEM_USO`; `MANUTENCAO_LABORATORIO`; `DESCARTE` | `AGUARDANDO_VERIFICACAO_CADASTRAL`; `AGUARDANDO_CADASTRO`; `ENTRADA_FORMALIZADA`; `EM_TRIAGEM`; `AGUARDANDO_ACESSORIO`; `APTO_PARA_CALIBRACAO`; `EM_CALIBRACAO_INTERNA`; `EM_CALIBRACAO_EXTERNA`; `AGUARDANDO_ANALISE_RESULTADO`; `AGUARDANDO_DECISAO_CLIENTE`; `AGUARDANDO_DEVOLUCAO`; `FINALIZADO`; `DESCARTADO` |

### 9.3 Estados do processo detalhados

| Estado do processo | Descrição | Entrada | Saída | Localização típica | Responsável |
|---|---|---|---|---|---|
| `EM_USO_PRODUTIVO` | Estado operacional padrão quando o instrumento está com o cliente e em uso regular. | Início do ciclo ou retorno do cliente após finalização anterior. | Quando o instrumento é encaminhado ao laboratório para nova calibração. | `COM_CLIENTE` | Cliente/área usuária |
| `AGUARDANDO_VERIFICACAO_CADASTRAL` | Estado inicial no laboratório para validação de cadastro no SCI antes da entrada sistêmica. | Recebimento físico na logística. | Após validação cadastral ou conclusão do cadastro obrigatório. | `LOGISTICA` | Logística |
| `EM_TRIAGEM` | Avaliação inicial para definição de aptidão e capacidade do laboratório. | Entrada sistêmica formalizada. | Quando a triagem encaminha o instrumento para calibração, manutenção ou descarte. | `LOGISTICA` ou `LABORATORIO` | Logística/Técnico |
| `AGUARDANDO_CALIBRACAO` | Instrumento apto, aguardando fila interna ou despacho para parceiro externo. | Triagem concluída com aptidão para calibração. | Ao ingressar em calibração interna ou ao ser despachado para calibração externa. | `LABORATORIO` | Logística/Técnico |
| `EM_CALIBRACAO_INTERNA` | Instrumento inserido na fila e em processamento pelo laboratório interno. | Encaminhamento para calibração interna. | Quando a calibração é concluída e o instrumento retorna à logística. | `LABORATORIO` | Técnico de calibração |
| `EM_CALIBRACAO_EXTERNA` | Instrumento despachado a laboratório parceiro para execução externa. | Despacho físico e sistêmico para parceiro. | Quando o instrumento retorna e passa para análise do certificado e do resultado. | `CALIBRACAO_EXTERNA` | Logística |
| `AGUARDANDO_ANALISE` | Instrumento retornado de calibração externa, aguardando análise interna do resultado. | Retorno do parceiro externo. | Quando a análise conclui conformidade, uso condicional ou descarte. | `LOGISTICA` | Logística/Técnico |
| `AGUARDANDO_DECISAO_CLIENTE` | Resultado fora das tolerâncias sem recuperação viável exige manifestação do cliente. | Conclusão de calibração com não conformidade sem recuperação. | Quando o cliente autoriza descarte ou aceita uso nas condições atuais. | `LOGISTICA` | Logística/Engenharia do cliente |
| `AGUARDANDO_SAIDA` | Instrumento liberado para retorno ao cliente e aguardando trâmites de devolução. | Calibração concluída com instrumento apto ou aceite formal do cliente para uso condicional. | Quando a saída sistêmica e física é concluída. | `AGUARDANDO_SAIDA` | Logística |
| `FINALIZADO` | Estado terminal do processo após devolução registrada ao cliente. | Saída sistêmica e física concluída. | Não se aplica; novo ciclo exige nova entrada no laboratório. | `COM_CLIENTE` | Logística |
| `DESCARTADO` | Estado terminal para instrumento inapto cujo descarte foi autorizado ou assumido por ausência de resposta do cliente. | Decisão de descarte formalizada. | Não se aplica; o item é desativado no sistema. | `DESCARTE / MANUTENCAO_INTERNA` | Logística |

### 9.4 Localizações físicas detalhadas

| Localização física | Descrição |
|---|---|
| `LOGISTICA` | Área de recebimento e devolução, incluindo conferência inicial, documentação e controle de saída. |
| `LABORATORIO` | Ambiente interno onde o instrumento aguarda ou passa por calibração interna. |
| `CALIBRACAO_EXTERNA` | Situação física em que o instrumento já foi despachado para parceiro externo. |
| `AGUARDANDO_SAIDA` | Área ou subárea logística em que o instrumento permanece após liberação, aguardando devolução ao cliente. |
| `AREA_SEM_USO` | Local de estoque para instrumentos sem uso ou parados por ausência de definição, acessório ou retorno. |
| `COM_CLIENTE` | Localização física padrão quando o instrumento está fora do laboratório e devolvido ao cliente. |
| `MANUTENCAO_INTERNA` | Área técnica do laboratório para intervenção corretiva executada internamente. |
| `MANUTENCAO_EXTERNA` | Localização atribuída quando a manutenção depende de recurso externo ao laboratório. |

### 9.5 Observações de uso

- a etapa do processo e a localização física não devem ser tratadas como sinônimos;
- o estado `AGUARDANDO_SAIDA` pode ser tratado como subárea da logística na implementação física, mas deve ser visível no controle operacional;
- o estado `FINALIZADO` encerra o ciclo processual, enquanto a localização típica resultante do instrumento é `COM_CLIENTE`;
- o estado `DESCARTADO` encerra o ciclo processual e implica baixa sistêmica do instrumento.

## 10. Itens futuros fora do escopo desta versão

- detalhamento completo do módulo de calibração;
- automação plena de leitura de certificados externos;
- automatização de follow-ups e alertas operacionais;
- tratamento de SLAs, quarentenas administrativas e exceções adicionais.

## 11. Observação final

Este documento registra os requisitos funcionais consolidados até o momento para o módulo logístico do LabCal, incluindo a matriz de estados do processo e de localização física. Ele deve servir como base para o refinamento do módulo de calibração e para a futura modelagem das transições entre estados.
