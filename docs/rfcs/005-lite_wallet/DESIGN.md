# LiteWallet — DESIGN

## 🎯 Objetivo (Problema de Negócio)

O LiteWallet tem como objetivo facilitar o registro e a organização de despesas pessoais por meio da interpretação automatizada de comprovantes em imagem e informações fornecidas por áudio.

A aplicação utilizará agentes de IA para interpretar as mídias e extrair informações estruturadas. A aplicação validará os dados e registrará despesas quando as regras de negócio permitirem. Concluir o processamento de uma mídia não implica criar uma despesa.

A solução será multiusuário, com isolamento de dados por tenant, garantindo que cada usuário tenha acesso exclusivamente às suas próprias informações.

## 📌 Premissas e Decisões

- A aplicação será disponibilizada por meio de uma API HTTP.
- A arquitetura será orientada a workflows, utilizando LangChain e o objeto `create_agent` para criação e execução dos agentes.
- FastAPI será responsável pela interface HTTP, autenticação, autorização e gerenciamento das solicitações.
- O processamento será assíncrono, utilizando Celery e RabbitMQ. `POST /media/{media_id}/complete` será o único ponto de entrada para iniciar o processamento na v1.0.
- Cada usuário possuirá seu próprio tenant.
- O banco PostgreSQL será compartilhado, com isolamento lógico por `tenant_id` e PostgreSQL Row-Level Security (RLS).
- O ambiente de hospedagem será escolhido durante a implementação, conforme as necessidades operacionais do LiteWallet. As opções incluem execução local, infraestrutura própria ou um provedor de nuvem.
- O armazenamento de mídias será realizado por meio de um serviço de Object Storage centralizado.
- Os objetos armazenados terão isolamento lógico por tenant.
- A escolha de hospedagem será avaliada separadamente da escolha do fornecedor de Object Storage e da escolha do provedor e do modelo de LLM. Essas escolhas ficam para a implementação.
- O envio de mídias ocorrerá diretamente do cliente para o Object Storage, por meio de URLs temporárias de autorização emitidas pela API.
- A integração com modelos de linguagem será realizada por meio das abstrações disponibilizadas pelo LangChain.
- Pydantic será utilizado para validação e estruturação dos dados.

## ⚙️ Escopo da Solução

A solução contemplará:

- Cadastro e autenticação de usuários.
- Criação e gerenciamento do tenant individual de cada usuário.
- Solicitação de autorização para upload de imagens e áudios.
- Armazenamento centralizado das mídias.
- Processamento assíncrono por workflows.
- Extração de informações de comprovantes.
- Interpretação de informações fornecidas por áudio.
- Validação e categorização das despesas.
- Persistência dos registros financeiros.
- Consulta de despesas e relatórios.
- Consulta do estado de execução dos workflows.

Fora do escopo inicial:

- Compartilhamento de dados entre usuários.
- Integração com Open Finance.
- Aplicação frontend.
- Gestão de múltiplos usuários dentro de um mesmo tenant.
- Início de processamento por uma rota separada (`POST /workflows`).

## 👥 Usuários e Papéis

### Usuário autenticado

- Possui um tenant individual.
- Pode enviar imagens e áudios.
- Pode consultar suas mídias e despesas.
- Pode acompanhar o processamento de suas solicitações.
- Não pode acessar dados pertencentes a outros tenants.

### Sistema

- Autentica e autoriza as operações.
- Gerencia as solicitações de armazenamento de mídias.
- Orquestra o processamento assíncrono.
- Executa os agentes de IA.
- Aplica as regras de isolamento dos dados.
- Registra e disponibiliza os resultados do processamento.

## 🧩 Modelo de Domínio e Dados

Entidades principais:

- `User`: representa o usuário da aplicação.
- `Tenant`: representa o espaço individual de dados do usuário.
- `Category`: representa as categorias de despesas.
- `MediaAsset`: representa uma mídia armazenada.
- `WorkflowExecution`: representa e acompanha o processamento de uma mídia confirmada, mesmo quando a execução não cria uma despesa.
- `Expense`: representa uma despesa identificada e registrada.

As entidades pertencentes ao contexto de um usuário deverão possuir `tenant_id`.

O PostgreSQL utilizará RLS para restringir o acesso aos registros conforme o tenant autenticado. As políticas deverão ser aplicadas também às operações de escrita.

O Object Storage utilizará uma estrutura lógica de identificação dos objetos por tenant, sem exigir uma infraestrutura ou instância exclusiva para cada usuário.

## 🔌 Serviços de Aplicação e Integrações

### FastAPI

- Interface HTTP da aplicação.
- Autenticação e autorização.
- Gerenciamento das solicitações de armazenamento de mídias.
- Emissão de autorizações temporárias de upload, conforme os recursos do provider.
- Confirmação do upload pelo cliente e verificação da mídia no contexto do tenant autorizado.
- Registro da execução e da intenção de enviá-la à fila na mesma transação.
- Consulta de mídias, execuções, despesas e relatórios no contexto do tenant autenticado.

### LangChain

- Criação e execução de agentes por meio de `create_agent`.
- Interpretação de imagens de comprovantes.
- Interpretação de áudios.
- Extração estruturada de informações.
- Apoio à categorização. Pydantic valida a saída estruturada. O agente não define o tenant nem autoriza gravações. A aplicação aplica as regras de negócio e decide se deve registrar uma despesa.

### Provedor de LLM

- Provedor e modelo configuráveis por ambiente.
- A opção escolhida deverá aceitar imagens e áudios e produzir saída estruturada conforme o contrato validado pelo Pydantic.
- Os detalhes do provedor ficam na integração com o LLM. As regras de negócio permanecem na aplicação.
- Credenciais gerenciadas por variáveis de ambiente ou gerenciador de segredos.

### Publicador de execuções

- Busca no PostgreSQL as intenções pendentes que já foram gravadas, na inicialização e periodicamente. A retomada é possível a partir do commit, mesmo que a API caia antes de entregar o `202 Accepted`.
- Repete o envio de intenções pendentes com espera progressiva, usando o mesmo `workflow_id` e sem depender de outra chamada do cliente.
- Marca a publicação como concluída somente após uma confirmação positiva do RabbitMQ e quando o envio tiver sido encaminhado à fila prevista. Uma rejeição ou devolução por falta de roteamento mantém a intenção pendente. Se a confirmação se perder ou o publicador cair antes de registrar o sucesso, a intenção pode ser reenviada. [Confirmações de publicação no RabbitMQ](https://www.rabbitmq.com/docs/confirms)

### Celery + RabbitMQ

- Execução assíncrona dos workflows.
- Distribuição de tarefas entre workers.
- Processamento independente do ciclo de requisição HTTP.
- Retentativas de processamento e tratamento de falhas.
- O worker usa o `workflow_id` para tratar mensagens duplicadas por republicação ou reentrega sem gravar outra despesa. A confirmação de publicação pelo RabbitMQ e o reconhecimento do consumo pelo worker são etapas distintas.

### PostgreSQL

- Persistência dos dados.
- Isolamento multi-tenant com `tenant_id` e RLS.
- Registro transacional do `WorkflowExecution` e da intenção de publicação, para permitir novo envio ao RabbitMQ em caso de falha.

### Object Storage

- Armazenamento de imagens e áudios.
- Serviço centralizado de armazenamento de mídias.
- Objetos privados, com isolamento lógico por tenant e suporte a URLs temporárias com permissão de upload limitada ao objeto autorizado.
- Serviço configurável por ambiente, com os detalhes do fornecedor concentrados na integração de armazenamento.

## 📡 Contratos de API e Workers

Contratos iniciais da v1.0:

| Método | Endpoint | Responsabilidade |
| --- | --- | --- |
| POST | `/auth/register` | Cadastro |
| POST | `/auth/login` | Autenticação |
| POST | `/media/upload-url` | Solicitar autorização de upload |
| POST | `/media/{media_id}/complete` | Confirmar upload e aceitar o processamento assíncrono |
| GET | `/media/{media_id}` | Consultar mídia |
| GET | `/workflows/{workflow_id}` | Consultar estado e resultado da execução |
| GET | `/expenses` | Consultar despesas |
| GET | `/expenses/{expense_id}` | Consultar despesa |
| GET | `/reports/summary` | Consultar resumo financeiro |

O fluxo de upload deverá seguir estas etapas:

1. Cliente solicita autorização de upload à API.
2. API autentica o usuário e identifica seu tenant.
3. API cria o registro de mídia e solicita ao Object Storage uma autorização temporária de upload.
4. API entrega a autorização ao cliente.
5. Cliente envia o arquivo diretamente ao Object Storage.
6. Cliente confirma a conclusão do upload com `POST /media/{media_id}/complete`.
7. API verifica se a mídia pertence ao tenant autorizado e valida a existência e a integridade básica do objeto. Uma mídia inválida não gera execução.
8. Após a verificação, a API registra o `WorkflowExecution` e a intenção de publicá-lo no RabbitMQ na mesma transação do PostgreSQL. Após o commit, a API responde à primeira confirmação com `202 Accepted`, o `workflow_id` e a rota `GET /workflows/{workflow_id}` para acompanhar o estado.
9. A partir do commit, o publicador busca a intenção pendente e a envia ao RabbitMQ, independentemente de o cliente receber a resposta. A intenção permanece pendente se a publicação falhar, ficar sem confirmação ou for devolvida por falta de roteamento.
10. Um worker Celery executa o processamento usando o agente LangChain. O agente interpreta a mídia e retorna informações estruturadas.
11. A aplicação valida a saída e aplica as regras de negócio. Persiste a despesa quando cabível e registra o resultado da execução, inclusive quando nenhuma despesa é criada.
12. O cliente consulta o estado e o resultado em `GET /workflows/{workflow_id}`. Quando houver uma despesa, os endpoints de consulta e relatórios a disponibilizam no contexto do tenant autorizado.

Chamadas repetidas ou concorrentes a `/complete` para a mesma mídia do mesmo tenant retornam o mesmo `workflow_id` sem criar outra execução. O worker preserva o contexto do tenant durante todo o processamento, inclusive no acesso à mídia privada. O agente interpreta a mídia e produz a saída estruturada. A aplicação define o contexto autorizado e aplica as regras de persistência.

## 🛡️ Segurança e Restrições

- Autenticação baseada em JWT.
- Isolamento de dados por `tenant_id`.
- PostgreSQL RLS na leitura e na escrita, com os papéis reais usados pela API e pelo worker sujeitos às políticas. Esses papéis operam sem privilégios que permitam ignorar RLS.
- Contexto do tenant definido de maneira segura em cada transação.
- Autorizações temporárias de upload com validade limitada e permissões específicas, conforme os recursos do provider.
- Validação de formato, tamanho e conteúdo dos arquivos.
- Objetos privados, sem acesso público.
- Identificadores de objetos não deverão permitir acesso cruzado entre tenants.
- A autorização na API e o controle de acesso aos objetos privados complementam as políticas de isolamento do PostgreSQL.
- Credenciais de providers de armazenamento e modelos de IA armazenadas em variáveis de ambiente ou gerenciador de segredos.
- Proteção contra processamento duplicado e solicitações repetidas.
- Registro de eventos relevantes para auditoria.
- Consideração dos requisitos aplicáveis da LGPD.

## 🧪 Observabilidade, Testes e DoD

### Testes

- Cadastro e autenticação.
- Isolamento entre tenants.
- Matriz de RLS com dois tenants e os papéis efetivos da API e do worker no PostgreSQL, com as permissões usadas em operação. Aplicar a matriz abaixo a cada papel.
- Emissão e expiração de autorizações temporárias de upload.
- Upload e confirmação de mídias válidas; mídias inválidas ou de outro tenant não criam execução.
- Confirmações repetidas ou concorrentes para a mesma mídia retornam a mesma execução.
- Integração com o Object Storage escolhido.
- Execução e falhas dos workflows, incluindo processamento concluído sem criação de despesa.
- Recuperação da publicação nos cenários da tabela abaixo.
- Execução dos agentes LangChain.
- Integração com diferentes providers de LLM.
- Processamento de imagens e áudios.
- Persistência e consulta de despesas.
- Idempotência: reentrega de mensagem não duplica a despesa.

Para validar RLS, exercer as operações no PostgreSQL sob cada papel real, com o contexto do tenant definido na transação. Os resultados abaixo se aplicam às operações concedidas ao papel. Registrar à parte os casos em que a falta de permissão para a operação impede o acesso a registros de qualquer tenant.

| Operação | No próprio tenant | Tentativa no outro tenant |
| --- | --- | --- |
| Leitura (`SELECT`) | Retorna os registros próprios esperados. | Retorna zero registros alheios. |
| Inserção (`INSERT`) | Cria um registro com o `tenant_id` próprio. | Rejeita inserir com o `tenant_id` alheio. |
| Atualização (`UPDATE`) | Altera um registro próprio mantendo seu `tenant_id`. | Afeta zero linhas ao atingir um registro alheio e rejeita mudar o `tenant_id` de um registro próprio para o alheio. |
| Exclusão (`DELETE`) | Exclui o registro próprio selecionado. | Afeta zero linhas alheias. |

| Cenário de publicação | Resultado esperado |
| --- | --- |
| A API cai após o commit e antes de entregar o `202 Accepted`. | O publicador retoma a intenção persistida. Se o cliente repetir `/complete`, recebe o mesmo `workflow_id`. |
| O RabbitMQ está indisponível. | A intenção permanece pendente e o publicador volta a tentar, sem exigir outra chamada do cliente. A conclusão só é registrada após a confirmação do RabbitMQ. |
| O RabbitMQ recebe a mensagem, mas a confirmação se perde. | O publicador pode reenviar o mesmo `workflow_id`. O worker trata a entrega duplicada sem gravar outra despesa. |
| O RabbitMQ devolve a publicação por falta de roteamento. | O publicador mantém a intenção pendente, mesmo que receba uma confirmação positiva do broker para a tentativa devolvida. |

### Observabilidade

- Logs estruturados.
- Identificação de requisições e execuções.
- Rastreamento das etapas dos workflows.
- Métricas de processamento e falhas.
- Monitoramento de filas, workers, publicações pendentes e falhas no envio.
- Acompanhamento de consumo e erros dos providers de LLM.
- Monitoramento das operações de armazenamento de mídias.

### Definition of Done da implementação v1.0

- APIs documentadas.
- Workflows executáveis de forma assíncrona.
- Agentes implementados com LangChain e `create_agent`.
- Provider de LLM configurável.
- Object Storage integrado.
- Isolamento multi-tenant validado.
- Upload direto para Object Storage funcional, com `/complete` como único disparo do processamento e consulta da execução pela API.
- Testes automatizados aprovados.
- Documentação técnica atualizada.
- Ambiente de desenvolvimento e testes reproduzível com Docker Compose.

## Desdobramentos

O aceite da [ADR #135](https://github.com/campos-labs/project-hub/issues/135) exige revisão deste desenho e vínculo com as tarefas de implementação e validação. A escolha dos fornecedores, a entrega dos serviços e a execução dos testes pertencem à implementação da v1.0.

- [Selecionar armazenamento e modelo inicial e validar a extração multimodal](https://github.com/campos-labs/project-hub/issues/138). Validar áudio e imagem com `create_agent`. A hospedagem será escolhida separadamente na implementação.
- [Validar recuperação da publicação e idempotência do worker](https://github.com/campos-labs/project-hub/issues/139). Cobrir confirmações concorrentes, retomada após falha ou reinício, reentrega e conclusão sem despesa.
- [Validar isolamento entre tenants de ponta a ponta](https://github.com/campos-labs/project-hub/issues/140). Executar a matriz de RLS com os papéis reais, testar a proteção dos objetos privados e verificar a expiração das URLs.
- [Definir retenção, exclusão de mídias e conteúdo dos logs](https://github.com/campos-labs/project-hub/issues/141). Registrar prazos, gatilhos de exclusão e quais dados podem entrar nos logs.

## 📎 Evidências e alternativas

| Escolha | Evidência ou justificativa | Limites e validações pendentes |
| --- | --- | --- |
| Extração multimodal direta com saída estruturada | A [POC de áudio #76](https://github.com/campos-labs/project-hub/pull/76) extraiu transações de áudios curtos, incluindo valores, itens e datas, sem uma etapa separada de transcrição. A [POC de cupom #82](https://github.com/campos-labs/project-hub/pull/82) extraiu estabelecimento, itens e total diretamente da imagem avaliada, sem OCR tradicional separado. Ambas usaram Gemini e Pydantic. | A POC de áudio registrou uma divergência em um nome próprio. A legibilidade da imagem afeta a extração do cupom. A precisão em produção, a equivalência entre provedores e a integração com `create_agent` ainda precisam de validação. |
| `create_agent` e modelo configurável | O [desenho inicial](https://github.com/campos-labs/project-hub/blob/cff82a13f7d7df9b33ce30fa944cb95ec0948ef6/docs/rfcs/005-lite_wallet/DESIGN.md) previa um grafo LangGraph customizado e Gemini fixo. A v1.0 usa `create_agent` para concentrar a extração e mantém a autorização e as regras financeiras na aplicação. O modelo é configurável para permitir a escolha de um provedor que atenda às modalidades e ao contrato de saída. | As POCs chamaram diretamente a interface de saída estruturada do modelo. A escolha do provedor e do modelo inicial e a validação integrada ficam para a implementação. |
| Celery + RabbitMQ | A [spike #86](https://github.com/campos-labs/project-hub/pull/86) observou que `BackgroundTasks` executa no processo da API e que a falha testada ficou sem retentativa. Celery consumiu mensagens em um worker independente e recuperou uma tarefa instável com retentativas e espera progressiva, ao custo de operar o broker e o worker. | As tarefas eram sintéticas. O reinício do mesmo contêiner e a reentrega observada após interrupção do worker foram cenários pontuais. A retomada de execuções aceitas e a ausência de despesas duplicadas precisam ser validadas no fluxo integrado. |
| `/complete` como gatilho único | Pela [regra da v1.0](https://github.com/campos-labs/project-hub/issues/135), toda mídia válida e confirmada segue para extração. Um `POST /workflows` separado permitiria confirmar o upload e adiar o processamento. O gatilho único dispensa essa segunda chamada. | A aplicação valida a saída e decide se cabe persistir uma despesa. Uma execução válida pode terminar sem criar despesa. |
| Upload direto e isolamento em camadas | O upload direto evita que a mídia passe pela API, que emite uma autorização temporária e verifica o objeto antes do processamento. O `tenant_id` e a RLS protegem os registros no PostgreSQL. A API e o worker aplicam a autorização e o contexto do tenant ao acessar o armazenamento. | Ainda é preciso validar o fluxo com o Object Storage selecionado, incluindo objetos privados, URLs expiradas e isolamento entre tenants. |
