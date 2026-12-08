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
- Consulta de despesas e execuções de workflows.

### LangChain

- Criação e execução de agentes por meio de `create_agent`.
- Interpretação de imagens de comprovantes.
- Interpretação de áudios.
- Extração estruturada de informações.
- Apoio à categorização. Pydantic valida a saída estruturada; a aplicação aplica as regras de negócio e decide se deve registrar uma despesa.

### Provedor de LLM

- Provedor e modelo configuráveis por ambiente.
- A opção escolhida deverá aceitar imagens e áudios e produzir saída estruturada conforme o contrato validado pelo Pydantic.
- Os detalhes do provedor ficam na integração com o LLM. As regras de negócio permanecem na aplicação.
- Credenciais gerenciadas por variáveis de ambiente ou gerenciador de segredos.

### Celery + RabbitMQ

- Execução assíncrona dos workflows.
- Distribuição de tarefas entre workers.
- Processamento independente do ciclo de requisição HTTP.
- Retentativas de processamento e tratamento de falhas.
- Processamento de mensagens reentregues sem duplicar despesas.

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
| GET | `/workflows/{workflow_id}` | Consultar execução |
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
8. Após a verificação, a API registra o `WorkflowExecution` e a intenção de publicá-lo no RabbitMQ na mesma transação do PostgreSQL. A resposta inicial é `202 Accepted`, com o `workflow_id` e a rota `GET /workflows/{workflow_id}` para acompanhar o estado.
9. O sistema publica a execução no RabbitMQ. Se o envio falhar, a intenção persistida permite tentar novamente sem uma nova solicitação do cliente.
10. Um worker Celery executa o processamento usando o agente LangChain. O agente interpreta a mídia e retorna informações estruturadas.
11. A aplicação valida a saída e aplica as regras de negócio. Persiste a despesa quando cabível e registra o resultado da execução, inclusive quando nenhuma despesa é criada.

Chamadas repetidas a `/complete` para a mesma mídia do mesmo tenant retornam o mesmo `workflow_id` sem criar outra execução. Uma reentrega da mensagem não deve duplicar despesas. Workers devem respeitar o contexto do tenant durante todo o processamento.

## 🛡️ Segurança e Restrições

- Autenticação baseada em JWT.
- Isolamento de dados por `tenant_id`.
- PostgreSQL RLS como camada adicional de proteção.
- Contexto do tenant definido de maneira segura em cada transação.
- Autorizações temporárias de upload com validade limitada e permissões específicas, conforme os recursos do provider.
- Validação de formato, tamanho e conteúdo dos arquivos.
- Objetos privados, sem acesso público.
- Identificadores de objetos não deverão permitir acesso cruzado entre tenants.
- Credenciais de providers de armazenamento e modelos de IA armazenadas em variáveis de ambiente ou gerenciador de segredos.
- Proteção contra processamento duplicado e solicitações repetidas.
- Registro de eventos relevantes para auditoria.
- Consideração dos requisitos aplicáveis da LGPD.

## 🧪 Observabilidade, Testes e DoD

### Testes

- Cadastro e autenticação.
- Isolamento entre tenants.
- Políticas RLS para leitura, inserção, atualização e exclusão.
- Emissão e expiração de autorizações temporárias de upload.
- Upload e confirmação de mídias válidas; mídias inválidas ou de outro tenant não criam execução.
- Confirmações repetidas ou concorrentes para a mesma mídia retornam a mesma execução.
- Integração com o Object Storage escolhido.
- Execução e falhas dos workflows, incluindo processamento concluído sem criação de despesa.
- Recuperação do envio quando o RabbitMQ estiver indisponível após o registro da execução.
- Execução dos agentes LangChain.
- Integração com diferentes providers de LLM.
- Processamento de imagens e áudios.
- Persistência e consulta de despesas.
- Idempotência: reentrega de mensagem não duplica a despesa.

### Observabilidade

- Logs estruturados.
- Identificação de requisições e execuções.
- Rastreamento das etapas dos workflows.
- Métricas de processamento e falhas.
- Monitoramento de filas, workers, publicações pendentes e falhas no envio.
- Acompanhamento de consumo e erros dos providers de LLM.
- Monitoramento das operações de armazenamento de mídias.

### Definition of Done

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

- Escolher a hospedagem, o fornecedor de Object Storage e o provedor e modelo de LLM. Validar o fluxo de imagem e áudio no ambiente escolhido. A [ADR #135](https://github.com/campos-labs/project-hub/issues/135) já prevê a seleção de armazenamento e modelo e exige que os desdobramentos sejam vinculados a issues de implementação ou validação. O vínculo com uma issue de acompanhamento ainda está pendente.

## 📎 Referências (opcional)

- As [POCs de áudio](https://github.com/campos-labs/project-hub/pull/76) e [cupom](https://github.com/campos-labs/project-hub/pull/82) usaram Gemini para demonstrar a extração estruturada nas amostras avaliadas. A escolha do provedor e do modelo para o LiteWallet permanece aberta.
- FastAPI
- LangChain
- Celery
- RabbitMQ
- PostgreSQL Row-Level Security
- Pydantic
