# Portal de Onboarding e Homologação de Fornecedores

## Objetivo e escopo da v1.0

O portal centraliza o cadastro e a homologação de fornecedores corporativos identificados por CNPJ. O comprador abre a solicitação e emite o convite. O fornecedor informa seus dados cadastrais, anexa os documentos comprobatórios e confirma o envio. O analista de Compliance confere o material apresentado e decide se aprova, devolve para ajustes ou rejeita a solicitação.

A v1.0 cobre o processo desde a emissão do convite até a entrega do cadastro aprovado a um webhook que simula o ERP. O escopo inclui preenchimento manual do cadastro, recebimento de PDFs de até 10 MB por arquivo, histórico das submissões e revisão humana. A extração assistiva em PDFs depende da validação descrita na seção de revisão documental. Gestão financeira e pedidos de compra ficam fora do escopo.

## Arquitetura da aplicação

O portal adota **Django Full Stack**. O Django renderiza as páginas no servidor com templates. As views verificam o usuário interno ou o convite e encaminham as ações autorizadas. Os formulários Django validam os dados recebidos e apresentam os erros na própria tela. O servidor aplica as regras de submissão, revisão e aprovação.

| Componente | Responsabilidade |
| --- | --- |
| Django | Páginas, formulários, autenticação dos usuários internos, autorização por papel e execução das regras de negócio. |
| PostgreSQL | Solicitações, convites, submissões, decisões, histórico e eventos de exportação para o ERP. |
| MinIO | Armazenamento privado dos documentos originais. |
| Taskiq e Redis | Execução em segundo plano da extração documental, quando habilitada, e das tarefas de entrega ao ERP. |
| Gemini, via `OcrAssistantAdapter` | Geração de sugestões cadastrais vinculadas ao documento analisado. |

## Papéis, telas e ações

| Papel e tela | Ações e efeitos |
| --- | --- |
| **Comprador — solicitações e convites** | Abrir uma solicitação, emitir o convite, consultar seu estado, revogá-lo ou emitir outro enquanto a solicitação aceitar preenchimento. |
| **Fornecedor — formulário de cadastro** | Informar manualmente o CNPJ, a razão social e os demais dados solicitados. Salvar o rascunho, anexar PDFs e retomar o preenchimento enquanto o convite estiver ativo. |
| **Fornecedor — conferência e envio** | Conferir os dados declarados e a lista de arquivos. Confirmar o envio e consultar o resultado da operação. |
| **Fornecedor — correção** | Consultar o motivo da devolução, ajustar os dados ou documentos e confirmar o reenvio. |
| **Analista — fila de revisão** | Localizar as solicitações que aguardam análise e abrir a submissão correspondente. |
| **Analista — revisão e decisão** | Comparar os dados declarados com os documentos originais, consultar as sugestões de extração disponíveis e aprovar, devolver para ajustes ou rejeitar. A devolução e a rejeição exigem motivo. |

A abertura de páginas usa `GET` e preserva o estado do processo. As ações que alteram dados usam formulários por `POST`, com proteção CSRF. O servidor verifica a autorização e o estado da solicitação em cada ação. O acesso interno exige autenticação e o papel correspondente. O convite dá acesso apenas à solicitação vinculada.

## Ciclo de vida da solicitação

| Estado atual | Evento | Próximo estado |
| --- | --- | --- |
| `DRAFT` | O fornecedor salva dados ou anexa documentos. | `DRAFT` |
| `DRAFT` | O fornecedor confirma o primeiro envio. | `SUBMITTED` |
| `SUBMITTED` | O portal disponibiliza a submissão na fila de Compliance. | `PENDING_REVIEW` |
| `PENDING_REVIEW` | O analista devolve a submissão e registra o motivo. | `NEEDS_REVISION` |
| `NEEDS_REVISION` | O fornecedor salva correções ou substitui documentos no rascunho. | `NEEDS_REVISION` |
| `NEEDS_REVISION` | O fornecedor confirma o reenvio. | `SUBMITTED` |
| `PENDING_REVIEW` | O analista aprova a submissão. | `APPROVED` |
| `PENDING_REVIEW` | O analista rejeita definitivamente a submissão e registra o motivo. | `REJECTED` |

O vencimento ou a revogação do convite encerra o acesso por aquele link e preserva o rascunho. Uma submissão confirmada segue para a fila independentemente do estado da extração documental.

## Convites, submissões e correções

### Emissão e reemissão

O comprador emite um convite individual, assinado com ItsDangerous, válido por 72 horas e vinculado a uma solicitação. O PostgreSQL guarda o hash do token e os instantes de emissão, vencimento, revogação e consumo. O fornecedor recebe o token no link de acesso. A chave de assinatura fica fora do banco.

Uma solicitação em `DRAFT` ou `NEEDS_REVISION` pode receber novo convite. A reemissão encerra o convite anterior ainda ativo e grava o novo na mesma transação. Essa operação preserva o rascunho e garante que haja, no máximo, um convite ativo por solicitação, inclusive em emissões simultâneas.

### Confirmação do envio

Salvar dados, anexar documentos e consultar o formulário preservam o convite. **A confirmação do envio consome o convite.** O portal executa as seguintes operações na mesma transação do PostgreSQL:

1. Obtém o bloqueio de escrita da solicitação e do convite e verifica novamente se ambos permitem o envio.
2. Confere o prazo, os dados obrigatórios do formulário e a presença dos documentos exigidos. O convite vence quando o horário atual alcança `expires_at`, inclusive se isso ocorrer durante a espera pelo bloqueio.
3. Cria uma submissão numerada, vinculada ao convite utilizado, com os dados declarados naquele momento e as referências às versões exatas dos documentos apresentados.
4. Registra o consumo do convite, a transição para `SUBMITTED` e a entrada no histórico.

Se faltar informação, o formulário indica o que precisa ser corrigido e o convite continua disponível até o vencimento. Uma falha antes da confirmação da transação preserva o estado anterior. Duas confirmações simultâneas produzem uma única submissão.

O portal verifica se o rascunho ainda aceita alterações ao concluir um salvamento ou associar um upload. Um arquivo cujo envio termine depois da confirmação não integra a submissão já registrada.

### Devolução e reenvio

Ao devolver o cadastro, o analista registra o motivo e identifica a submissão revisada. O comprador pode emitir novo convite para a mesma solicitação. O fornecedor parte dos dados já apresentados, faz os ajustes e confirma o reenvio. A nova submissão recebe outro número. As versões anteriores, seus documentos e as respectivas decisões ficam disponíveis no histórico.

### Fundamento da escolha

ItsDangerous e PyJWT atenderam aos 13 cenários da spike com SQLite. A escolha de ItsDangerous considera a simplicidade de sua API temporal para convites de finalidade única. No instante exato do vencimento, `max_age` ainda aceitou o token no experimento. Por isso, a aplicação verifica explicitamente `expires_at`. Revogação, consumo único e recuperação após reinício dependem do estado persistido e das transações. A implementação deverá verificar essas garantias com PostgreSQL. [Resultados da spike no PR #132](https://github.com/campos-labs/project-hub/pull/132)

## Documentos e revisão assistida

O backend valida o tipo do arquivo e o limite de 10 MB, calcula o hash SHA-256 e armazena o PDF original no MinIO. Cada versão de documento possui referência própria. A substituição de um arquivo durante uma correção preserva o original vinculado às submissões anteriores.

O analista abre **uma submissão específica**. A tela apresenta lado a lado os dados declarados pelo fornecedor e os documentos correspondentes. O analista confere a identificação da empresa e os demais dados com a documentação apresentada. Se precisar de uma correção, registra a divergência e devolve a solicitação ao fornecedor.

O `DocumentReaderPort` define o contrato de extração. Quando habilitado para PDF, o `OcrAssistantAdapter` usa o Gemini em uma tarefa do Taskiq para sugerir campos legíveis associados ao fornecedor. Campos ausentes, ilegíveis ou de atribuição ambígua recebem `null`. Cada sugestão permanece vinculada ao documento de origem e aparece em área própria da revisão. Os dados declarados permanecem preservados na submissão. A decisão de homologação cabe ao analista.

| Situação da extração | O que o analista vê |
| --- | --- |
| Desabilitada para PDF | Documento original disponível para revisão manual. |
| Pendente | Documento original e indicação de que a extração foi solicitada. |
| Concluída | Documento original e sugestões disponíveis para conferência. |
| Falhou | Documento original e indicação da falha. A revisão pode prosseguir. |

A PoC usou Gemini, LangChain e Pydantic e obteve resultados estruturados em dois JPEGs, um de pessoa física e outro de pessoa jurídica. A amostra de pessoa física serviu para avaliar a identificação do fornecedor no documento. O cadastro do portal continua orientado a fornecedores corporativos com CNPJ. A habilitação da extração para PDF depende de validação com contratos e certidões representativos, incluindo documentos com múltiplas partes e campos ilegíveis. [Resultados da PoC no PR #125](https://github.com/campos-labs/project-hub/pull/125)

## Modelo de domínio

| Entidade | Responsabilidade |
| --- | --- |
| `Supplier` | Identifica o fornecedor corporativo pelo CNPJ e mantém seus dados cadastrais. |
| `OnboardingRequest` | Controla a solicitação, o estado do processo e o vínculo com o fornecedor. |
| `Invitation` | Representa uma emissão de convite e guarda seu vínculo com a solicitação, hash do token, emissão, vencimento, revogação e consumo. |
| `OnboardingSubmission` | Identifica uma versão confirmada do cadastro, com número, data, convite utilizado, dados declarados e referências aos documentos apresentados. |
| `Document` | Identifica uma versão do arquivo original, com tipo documental, referência no MinIO, hash, validade quando aplicável, estado da extração e sugestões. |
| `OnboardingRequestHistory` | Registra data, transição, motivo e submissão relacionada. Nas ações internas, identifica o usuário autenticado responsável. |
| `ErpExportEvent` | Guarda a referência à submissão aprovada, payload versionado, chave de idempotência, estado da entrega, tentativas e último erro. |

## Aprovação e exportação para o ERP

A ação de aprovação verifica se a solicitação continua em `PENDING_REVIEW` e se a submissão exibida ainda aguarda decisão. Na mesma transação, o portal registra a aprovação daquela versão, atualiza o estado para `APPROVED`, grava o histórico e cria o `ErpExportEvent`. Uma repetição da ação preserva a decisão e o evento já registrados.

O evento da Outbox contém o payload da submissão aprovada, versionado e inspirado no conceito de *Business Partner*. O worker Taskiq envia o evento ao webhook simulado do ERP. Novas tentativas reutilizam a chave de idempotência, e o receptor usa essa chave para reconhecer entregas repetidas.

Os estados de entrega são `PENDING`, `PROCESSING`, `SENT`, `FAILED` e `DEAD_LETTER`. Falhas recuperáveis permitem nova tentativa. Após o limite de tentativas, o evento segue para `DEAD_LETTER`, preservando o payload, o histórico de tentativas e o último erro para auditoria e reprocessamento.

## Segurança, auditoria e observabilidade

O portal verifica o papel do usuário interno ou a validade do convite antes de exibir dados ou aceitar alterações. O acesso aos documentos considera a solicitação vinculada e a autorização para consultá-la. Convites expirados, revogados ou consumidos encerram o acesso externo por aquele token.

O histórico vincula cada submissão ao convite utilizado e à versão dos dados e documentos apresentada. Na revisão, registra o analista autenticado, a versão examinada e a decisão tomada. Em caso de aprovação, o evento de exportação identifica a versão encaminhada ao ERP.

Os logs estruturados registram identificadores, operações e resultados. Tokens brutos, links de convite completos, chaves de assinatura e conteúdo documental ficam fora dos logs.

## Estratégia de testes e critérios de conclusão da implementação

- **Jornada pelas telas Django.** Exercitar emissão do convite, preenchimento manual do CNPJ e dos demais dados, salvamento do rascunho, submissão, devolução com motivo, reenvio e aprovação. Conferir que a tela de revisão apresenta os dados da versão enviada e que cada papel só executa as ações autorizadas.
- **Convites em PostgreSQL.** Cobrir consulta repetida, revogação, reemissão simultânea, vencimento exato, vencimento durante espera por escrita, consumo concorrente e recuperação após rollback ou reinício.
- **Integridade das submissões.** Confirmar que salvamentos ou uploads concluídos depois do envio não alteram a versão submetida e que as versões anteriores permanecem consultáveis após uma correção.
- **Revisão documental.** Verificar que o original está disponível nos quatro estados de extração e que as sugestões ficam associadas ao arquivo correspondente. Antes de habilitar o adaptador para PDFs, comparar os resultados com documentos representativos.
- **Integração com o ERP.** Verificar a gravação conjunta da aprovação, do histórico e do evento, a correspondência entre versão aprovada e payload e o efeito de uma entrega repetida.

A implementação da v1.0 prevê migrações aplicáveis, testes em Pytest e ambiente local capaz de executar a jornada completa até o webhook simulado.

## Referências

- [RFC #8 — Supplier Onboarding Compliance](https://github.com/campos-labs/project-hub/issues/8)
- [PoC #124 — Extração cadastral com Gemini](https://github.com/campos-labs/project-hub/issues/124) · [PR #125](https://github.com/campos-labs/project-hub/pull/125)
- [Spike #131 — PyJWT e ItsDangerous](https://github.com/campos-labs/project-hub/issues/131) · [PR #132](https://github.com/campos-labs/project-hub/pull/132)
- [Canal Fornecedor Petrobras](https://canalfornecedor.petrobras.com.br/) · [Petronect](https://www.petronect.com.br/irj/portal/anonymous/pt)
- [SAP — Managing Suppliers and Supplier Lifecycles](https://help.sap.com/docs/strategic-sourcing/managing-suppliers-and-supplier-lifecycles/managing-suppliers-and-supplier-lifecycles)
- [Lei Geral de Proteção de Dados Pessoais](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm) · [ISO/IEC 27001](https://www.iso.org/standard/27001)
