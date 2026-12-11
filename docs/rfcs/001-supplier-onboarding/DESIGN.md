# Portal de Onboarding e Homologação de Fornecedores

## Objetivo e escopo da v1.0

O portal centraliza o cadastro e a homologação de fornecedores corporativos identificados por CNPJ.

O comprador abre a solicitação e emite o convite. O fornecedor informa seus dados cadastrais, utiliza o preenchimento assistido por CNPJ, anexa os documentos comprobatórios e confirma o envio.

O analista de Compliance confere o material apresentado e decide se aprova, devolve para ajustes ou rejeita a solicitação.

A v1.0 cobre o processo desde a emissão do convite até a entrega do cadastro aprovado a um webhook que simula o ERP.

O escopo inclui:

- Cadastro assistido pela BrasilAPI, com fallback manual.
- Convites de resgate único com validade de 72 horas.
- Recebimento de PDFs de até 10 MB por arquivo.
- Histórico das submissões e versões dos documentos.
- Revisão documental humana.
- Extração documental assistida, condicionada à validação.
- Aprovação e exportação para o ERP.

Gestão financeira e pedidos de compra ficam fora do escopo.

## Arquitetura da aplicação

O portal adota **Django Full Stack**, utilizando os mecanismos nativos do framework.

O Django renderiza as páginas no servidor com templates. As views verificam o usuário interno ou o convite e encaminham as ações autorizadas. Os formulários Django validam os dados recebidos e apresentam os erros na própria tela.

O servidor aplica as regras de submissão, revisão e aprovação.

A jornada não exige Django REST Framework, HTMX ou frameworks JavaScript adicionais.

| Componente | Responsabilidade |
| --- | --- |
| Django | Páginas, formulários, autenticação, autorização, assinatura dos convites e execução das regras de negócio. |
| PostgreSQL | Solicitações, convites, submissões, decisões, histórico e eventos de exportação para o ERP. |
| BrasilAPI, via `BrasilAPIAdapter` | Consulta auxiliar de dados cadastrais por CNPJ. |
| MinIO | Armazenamento privado dos documentos originais. |
| Taskiq e Redis | Execução em segundo plano da extração documental, quando habilitada, e das tarefas de entrega ao ERP. |
| Gemini, via `OcrAssistantAdapter` | Geração de sugestões cadastrais vinculadas ao documento analisado. |

## Papéis, telas e ações

| Papel e tela | Ações e efeitos |
| --- | --- |
| **Comprador — solicitações e convites** | Abrir uma solicitação, emitir o convite, consultar seu estado, revogá-lo ou emitir outro enquanto a solicitação aceitar preenchimento. |
| **Fornecedor — formulário de cadastro** | Informar o CNPJ, solicitar a consulta cadastral, complementar ou corrigir os dados, salvar o rascunho, anexar PDFs e retomar o preenchimento enquanto o convite estiver ativo. |
| **Fornecedor — conferência e envio** | Conferir os dados declarados e a lista de arquivos. Confirmar o envio e consultar o resultado da operação. |
| **Fornecedor — correção** | Consultar o motivo da devolução, ajustar os dados ou documentos e confirmar o reenvio. |
| **Analista — fila de revisão** | Localizar as solicitações que aguardam análise e abrir a submissão correspondente. |
| **Analista — revisão e decisão** | Comparar os dados declarados com os documentos originais, consultar as sugestões de extração disponíveis e aprovar, devolver para ajustes ou rejeitar. A devolução e a rejeição exigem motivo. |

A abertura de páginas usa `GET` e preserva o estado do processo.

As ações que alteram dados e a solicitação de preenchimento assistido utilizam formulários por `POST`, com proteção CSRF.

O servidor verifica a autorização e o estado da solicitação em cada ação.

O acesso interno exige autenticação e o papel correspondente. O convite dá acesso apenas à solicitação vinculada.

## Cadastro assistido por CNPJ

O `CnpjProvider` define o contrato de consulta cadastral. O `BrasilAPIAdapter` implementa esse contrato mediante comunicação HTTP com a BrasilAPI.

O fornecedor informa o CNPJ e solicita a consulta por uma ação específica no formulário.

O fluxo ocorre da seguinte forma:

1. A Django View verifica a validade do convite e a possibilidade de preenchimento da solicitação.
2. O CNPJ é validado antes da consulta externa.
3. O backend consulta a BrasilAPI por meio do `CnpjProvider`.
4. Os dados disponíveis são apresentados no formulário renderizado pelo Django.
5. O fornecedor confere, complementa ou corrige os campos.
6. O cadastro segue para confirmação e envio.

A consulta será síncrona, com timeout limitado e tratamento explícito de erros.

A ação de consulta não exige que todos os campos obrigatórios da submissão estejam preenchidos e permanece separada da confirmação definitiva do envio.

Em caso de indisponibilidade, timeout, ausência de dados ou resposta inválida, o formulário apresenta uma indicação adequada e permite o preenchimento manual.

Os dados anteriormente informados e os documentos já anexados permanecem preservados. A consulta não sobrescreve silenciosamente informações preenchidas pelo fornecedor.

Os campos retornados são sugestões de preenchimento e permanecem editáveis.

A consulta:

- Não consome o convite.
- Não cria uma submissão.
- Não altera automaticamente o estado da solicitação.
- Não constitui condição obrigatória para o envio.
- Não substitui a conferência documental pelo analista.

## Ciclo de vida da solicitação

| Estado atual | Evento | Próximo estado |
| --- | --- | --- |
| `DRAFT` | O fornecedor consulta o CNPJ, salva dados ou anexa documentos. | `DRAFT` |
| `DRAFT` | O fornecedor confirma o primeiro envio. | `SUBMITTED` |
| `SUBMITTED` | O portal disponibiliza a submissão na fila de Compliance. | `PENDING_REVIEW` |
| `PENDING_REVIEW` | O analista devolve a submissão e registra o motivo. | `NEEDS_REVISION` |
| `NEEDS_REVISION` | O fornecedor consulta o CNPJ, salva correções ou substitui documentos no rascunho. | `NEEDS_REVISION` |
| `NEEDS_REVISION` | O fornecedor confirma o reenvio. | `SUBMITTED` |
| `PENDING_REVIEW` | O analista aprova a submissão. | `APPROVED` |
| `PENDING_REVIEW` | O analista rejeita definitivamente a submissão e registra o motivo. | `REJECTED` |

O vencimento ou a revogação do convite encerra o acesso por aquele link e preserva o rascunho.

Uma submissão confirmada segue para a fila independentemente do estado da extração documental.

## Convites, submissões e correções

### Estratégia de assinatura dos convites

A solução prioritária para assinatura e validação temporal dos convites será o `django.core.signing.TimestampSigner`, recurso nativo do Django.

A escolha está alinhada à arquitetura Django Full Stack adotada na v1.0 e busca reduzir dependências externas e simplificar a manutenção da aplicação.

O TimestampSigner deverá ser validado durante a implementação, considerando os cenários aplicáveis da Spike #131 e os requisitos de segurança e integridade definidos neste documento.

Caso a solução nativa não atenda aos requisitos estabelecidos, será adotado o ItsDangerous como alternativa técnica, considerando sua aprovação nos 13 cenários avaliados na Spike #131 com SQLite.

ItsDangerous constitui uma alternativa de implementação, não uma dependência obrigatória ou um mecanismo automático de fallback durante a validação de tokens.

Independentemente da solução adotada, as garantias de revogação, consumo único, atomicidade, concorrência e recuperação permanecem sob responsabilidade do estado persistido e das transações no PostgreSQL.

A fundamentação técnica, as alternativas consideradas e os resultados da Spike estão registrados na [ADR #144](https://github.com/campos-labs/project-hub/issues/144).

### Emissão e reemissão

O comprador emite um convite individual, assinado por meio da estratégia selecionada, válido por 72 horas e vinculado a uma solicitação.

O PostgreSQL guarda o hash do token e os instantes de emissão, vencimento, revogação e consumo.

O fornecedor recebe o token no link de acesso. A chave de assinatura fica fora do banco.

Uma solicitação em `DRAFT` ou `NEEDS_REVISION` pode receber novo convite.

A reemissão encerra o convite anterior ainda ativo e grava o novo na mesma transação. Essa operação preserva o rascunho e garante que haja, no máximo, um convite ativo por solicitação, inclusive em emissões simultâneas.

### Validação do convite

A aplicação verifica:

- Integridade da assinatura.
- Conformidade do conteúdo assinado com o contrato do convite.
- Existência do convite no banco de dados.
- Correspondência entre o hash do token apresentado e o registro persistido.
- Vínculo com a solicitação.
- Prazo de validade.
- Ausência de revogação ou consumo anterior.
- Compatibilidade do estado da solicitação com a ação pretendida.

A validação temporal da biblioteca não substitui a verificação explícita de `expires_at`.

O convite é considerado expirado quando o horário atual alcança `expires_at`.

A consulta de um convite válido não implica seu consumo.

### Confirmação do envio

Consultar o CNPJ, salvar dados, anexar documentos e consultar o formulário preservam o convite.

**A confirmação do envio consome o convite.**

O portal executa as seguintes operações na mesma transação do PostgreSQL:

1. Obtém o bloqueio de escrita da solicitação e do convite e verifica novamente se ambos permitem o envio.
2. Confere o prazo, os dados obrigatórios do formulário e a presença dos documentos exigidos. O convite vence quando o horário atual alcança `expires_at`, inclusive se isso ocorrer durante a espera pelo bloqueio.
3. Cria uma submissão numerada, vinculada ao convite utilizado, com os dados declarados naquele momento e as referências às versões exatas dos documentos apresentados.
4. Registra o consumo do convite, a transição para `SUBMITTED` e a entrada no histórico.

Se faltar informação, o formulário indica o que precisa ser corrigido e o convite continua disponível até o vencimento.

Uma falha antes da confirmação da transação preserva o estado anterior.

Duas confirmações simultâneas produzem uma única submissão.

O portal verifica se o rascunho ainda aceita alterações ao concluir um salvamento ou associar um upload.

Um arquivo cujo envio termine depois da confirmação não integra a submissão já registrada.

### Devolução e reenvio

Ao devolver o cadastro, o analista registra o motivo e identifica a submissão revisada.

O comprador pode emitir novo convite para a mesma solicitação.

O fornecedor parte dos dados já apresentados, faz os ajustes e confirma o reenvio.

A nova submissão recebe outro número. As versões anteriores, seus documentos e as respectivas decisões ficam disponíveis no histórico.

## Documentos e revisão assistida

O backend valida o tipo do arquivo e o limite de 10 MB, calcula o hash SHA-256 e armazena o PDF original no MinIO.

Cada versão de documento possui referência própria.

A substituição de um arquivo durante uma correção preserva o original vinculado às submissões anteriores.

O analista abre **uma submissão específica**.

A tela apresenta lado a lado os dados declarados pelo fornecedor e os documentos correspondentes.

O analista confere a identificação da empresa e os demais dados com a documentação apresentada. Se precisar de uma correção, registra a divergência e devolve a solicitação ao fornecedor.

### Extração documental

O `DocumentReaderPort` define o contrato de extração.

Quando habilitado para PDF, o `OcrAssistantAdapter` utiliza Gemini em uma tarefa do Taskiq para sugerir campos legíveis associados ao fornecedor.

Campos ausentes, ilegíveis ou de atribuição ambígua recebem `null`.

Cada sugestão permanece vinculada ao documento de origem e aparece em área própria da revisão.

Os dados declarados permanecem preservados na submissão.

A decisão de homologação cabe ao analista.

| Situação da extração | O que o analista vê |
| --- | --- |
| Desabilitada para PDF | Documento original disponível para revisão manual. |
| Pendente | Documento original e indicação de que a extração foi solicitada. |
| Concluída | Documento original e sugestões disponíveis para conferência. |
| Falhou | Documento original e indicação da falha. A revisão pode prosseguir. |

### Critério de habilitação

A revisão manual dos documentos originais constitui requisito obrigatório da v1.0.

A entrega da v1.0 não depende da habilitação da extração assistida em PDFs.

Antes de habilitar a funcionalidade, deverão ser validados documentos representativos, incluindo:

- Contratos.
- Certidões.
- Documentos com múltiplas partes.
- Campos ausentes, ilegíveis ou ambíguos.

A validação deverá utilizar resultados esperados conferidos por pessoas e verificar a atribuição correta dos dados ao fornecedor, a conformidade com o schema de extração e a representação de informações ausentes ou ambíguas.

A indisponibilidade ou falha da extração não impede a revisão ou homologação.

As evidências e limitações da PoC estão registradas na [ADR #144](https://github.com/campos-labs/project-hub/issues/144).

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

A ação de aprovação verifica se a solicitação continua em `PENDING_REVIEW` e se a submissão exibida ainda aguarda decisão.

Na mesma transação, o portal registra a aprovação daquela versão, atualiza o estado para `APPROVED`, grava o histórico e cria o `ErpExportEvent`.

Uma repetição da ação preserva a decisão e o evento já registrados.

O evento da Outbox contém o payload da submissão aprovada, versionado e inspirado no conceito de *Business Partner*.

O worker Taskiq envia o evento ao webhook simulado do ERP.

Novas tentativas reutilizam a chave de idempotência, e o receptor usa essa chave para reconhecer entregas repetidas.

Os estados de entrega são `PENDING`, `PROCESSING`, `SENT`, `FAILED` e `DEAD_LETTER`.

Falhas recuperáveis permitem nova tentativa.

Após o limite de tentativas, o evento segue para `DEAD_LETTER`, preservando o payload, o histórico de tentativas e o último erro para auditoria e reprocessamento.

## Segurança, auditoria e observabilidade

O portal verifica o papel do usuário interno ou a validade do convite antes de exibir dados, realizar consultas cadastrais ou aceitar alterações.

O acesso aos documentos considera a solicitação vinculada e a autorização para consultá-la.

Convites expirados, revogados ou consumidos encerram o acesso externo por aquele token.

A assinatura dos convites utiliza uma finalidade específica, isolada de outros mecanismos de assinatura da aplicação.

O conteúdo assinado não deve incluir dados pessoais ou informações cadastrais sensíveis, pois a assinatura garante integridade, mas não confidencialidade.

A integração cadastral transmite à BrasilAPI somente os dados necessários à consulta do CNPJ.

O histórico vincula cada submissão ao convite utilizado e à versão dos dados e documentos apresentada.

Na revisão, registra o analista autenticado, a versão examinada e a decisão tomada.

Em caso de aprovação, o evento de exportação identifica a versão encaminhada ao ERP.

Os logs estruturados registram identificadores, operações e resultados.

Tokens brutos, links de convite completos, chaves de assinatura e conteúdo documental ficam fora dos logs.

## Estratégia de testes e critérios de conclusão da implementação

### Jornada pelas telas Django

Exercitar emissão do convite, consulta cadastral, preenchimento manual, salvamento do rascunho, submissão, devolução com motivo, reenvio e aprovação.

Conferir que a tela de revisão apresenta os dados da versão enviada e que cada papel só executa as ações autorizadas.

### Integração cadastral

Validar:

- Consulta bem-sucedida.
- CNPJ inválido.
- Cadastro não encontrado.
- Timeout e indisponibilidade da BrasilAPI.
- Respostas incompletas ou inválidas.
- Preservação dos campos anteriormente informados.
- Edição dos dados retornados.
- Preenchimento manual e submissão durante indisponibilidade.
- Preservação do convite durante a consulta.
- Preservação dos documentos já anexados.

Os testes automatizados deverão utilizar respostas simuladas do provedor cadastral.

### Convites e validação da solução nativa do Django

Validar o TimestampSigner considerando os cenários aplicáveis da Spike #131.

Os testes deverão contemplar:

- Emissão e consultas repetidas sem consumo.
- Adulteração do token.
- Assinatura com chave incorreta.
- Conteúdo fora do contrato.
- Token sem registro correspondente.
- Limites de expiração.
- Revogação.
- Tentativas sequenciais de consumo.
- Tentativas simultâneas de consumo.
- Revalidação do vencimento após obtenção do bloqueio de escrita.
- Rollback antes da confirmação da transação.
- Recuperação após reinício.
- Isolamento dos registros utilizados nos testes comparativos, quando aplicável.

As garantias transacionais deverão ser verificadas em PostgreSQL, incluindo a reemissão simultânea dos convites.

Caso o TimestampSigner não atenda aos requisitos estabelecidos, adotar o ItsDangerous e validar as mesmas garantias.

A aprovação da estratégia selecionada constitui critério obrigatório para a conclusão da implementação da v1.0.

### Integridade das submissões

Confirmar que salvamentos ou uploads concluídos depois do envio não alteram a versão submetida e que as versões anteriores permanecem consultáveis após uma correção.

### Revisão documental

Verificar que o documento original está disponível nos quatro estados de extração e que as sugestões ficam associadas ao arquivo correspondente.

Garantir que a revisão e a homologação possam ser realizadas com a extração desabilitada ou indisponível.

Antes de habilitar o adaptador para PDFs, comparar os resultados com documentos representativos, conforme os critérios de habilitação definidos neste documento.

### Integração com o ERP

Verificar a gravação conjunta da aprovação, do histórico e do evento, a correspondência entre versão aprovada e payload e o efeito de uma entrega repetida.

A implementação da v1.0 prevê migrações aplicáveis, testes em Pytest e ambiente local capaz de executar a jornada completa até o webhook simulado.

## Referências

### Decisões arquiteturais e pesquisas

- [RFC #8 — Supplier Onboarding Compliance](https://github.com/campos-labs/project-hub/issues/8)
- [ADR #144 — Decisões arquiteturais e evidências técnicas](https://github.com/campos-labs/project-hub/issues/144)

### Referências técnicas

- [Django — Cryptographic signing](https://docs.djangoproject.com/en/stable/topics/signing/) — assinatura e validação temporal dos convites.
- [BrasilAPI](https://brasilapi.com.br/) — consulta assistida de dados cadastrais.

### Referências de negócio e segurança

- [Canal Fornecedor Petrobras](https://canalfornecedor.petrobras.com.br/) e [Petronect](https://www.petronect.com.br/irj/portal/anonymous/pt) — referências de jornadas de cadastro de fornecedores.
- [SAP — Managing Suppliers and Supplier Lifecycles](https://help.sap.com/docs/strategic-sourcing/managing-suppliers-and-supplier-lifecycles/managing-suppliers-and-supplier-lifecycles) — referência para gestão do ciclo de vida de fornecedores.
- [Lei Geral de Proteção de Dados Pessoais](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm) — tratamento e proteção dos dados.
- [ISO/IEC 27001](https://www.iso.org/standard/27001) — referência de segurança da informação.
