# KT_BACKEND.md
# Knowledge Transfer — Backend AnalisaAI

## 1. Visão geral do projeto

O AnalisaAI é uma aplicação voltada à identificação e ao monitoramento de plantas potencialmente tóxicas para animais.

O sistema permite que produtores enviem imagens de plantas para análise por inteligência artificial. A partir da imagem, o backend processa a solicitação e retorna informações como:

- Nome popular da planta.
- Nome científico.
- Espécies de animais suscetíveis.
- Riscos para seres humanos.
- Sintomas comuns.
- Ações recomendadas.
- Nível de confiança da identificação.

O sistema também possui funcionalidades de gerenciamento de usuários, cadastro de espécies na flora, acompanhamento das análises e revisão técnica dos resultados produzidos pela IA.

## 2. Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| Python | Linguagem principal |
| Django 5.2.13 | Framework backend |
| Django REST Framework 3.17.1 | Construção da API REST |
| PostgreSQL | Banco de dados da aplicação |
| Supabase | Hospedagem do banco PostgreSQL |
| SQLite | Banco utilizado nos testes automatizados |
| PyJWT | Autenticação baseada em JWT |
| Google GenAI | Integração com Google Gemini |
| OpenAI | Provedor alternativo de inteligência artificial |
| Pillow | Validação e processamento de imagens |
| drf-spectacular | Documentação OpenAPI |
| Gunicorn | Servidor de aplicação |
| python-decouple | Leitura de variáveis de ambiente |
| django-cors-headers | Configuração de CORS |

## 3. Organização do backend

O backend está organizado em aplicações Django e módulos compartilhados.

Estrutura principal:

```text
api/
├── config/
│   ├── settings.py
│   ├── urls.py
│   └── ...
│
├── users/
│   ├── models/
│   ├── serializers/
│   ├── services/
│   ├── tests/
│   ├── views.py
│   └── urls.py
│
├── analysis/
│   ├── models/
│   ├── serializers/
│   ├── services/
│   ├── tests/
│   ├── views.py
│   └── urls.py
│
├── flora/
│   ├── models/
│   ├── serializers/
│   ├── services/
│   ├── views.py
│   └── urls.py
│
├── core/
│   ├── authentication/
│   ├── ai/
│   └── ...
│
├── requirements.txt
└── manage.py
```

### 3.1. Responsabilidade das aplicações

**users**

Responsável pelo cadastro, autenticação e gerenciamento de usuários, produtores, técnicos e administradores.

**analysis**

Responsável pelo recebimento de imagens, processamento das análises, armazenamento dos resultados, histórico, tratamento de erros e revisão técnica.

**flora**

Responsável pelo cadastro de espécies da flora, consulta do catálogo aprovado e análise das submissões realizadas pelos técnicos.

**core**

Contém funcionalidades compartilhadas, como autenticação personalizada e integração com provedores de inteligência artificial.

### 3.2. Organização das responsabilidades

O projeto utiliza diferentes camadas para separar as responsabilidades:

- **Views:** recebem as requisições HTTP, verificam permissões e retornam respostas.
- **Serializers:** validam e organizam os dados recebidos pela API.
- **DTOs:** transportam dados estruturados entre as camadas.
- **Services:** concentram regras de negócio e operações da aplicação.
- **Models:** representam as entidades e os relacionamentos do banco de dados.
- **Core:** reúne funcionalidades compartilhadas.

Não se deve presumir que todos os módulos utilizam exatamente a mesma divisão interna de responsabilidades.

## 4. Configuração do ambiente

### 4.1. Pré-requisitos

- Python 3.11 ou superior.
- Git.
- Pip.
- Acesso ao banco PostgreSQL utilizado pela aplicação.
- Chaves de acesso dos provedores de IA, conforme a configuração utilizada.

### 4.2. Instalação

Acessar a pasta `api` do projeto:

```bash
cd api
```

Criar o ambiente virtual:

```bash
python -m venv .venv
```

Ativar no Windows:

```bash
.venv\Scripts\activate
```

Instalar as dependências:

```bash
pip install -r requirements.txt
```

### 4.3. Variáveis de ambiente

O projeto utiliza `python-decouple` para carregar configurações externas.

As principais variáveis utilizadas incluem:

| Variável | Finalidade |
|---|---|
| `DB_NAME` | Nome do banco |
| `DB_USER` | Usuário do banco |
| `DB_PASSWORD` | Senha do banco |
| `DB_HOST` | Endereço do banco |
| `DB_PORT` | Porta do banco |
| `DB_SSL` | Configuração SSL da conexão |
| `JWT_SECRET_KEY` | Chave utilizada para assinar os tokens JWT |
| `GEMINI_API_KEY` | Chave de acesso ao Google Gemini |
| `GEMINI_MODEL` | Modelo Gemini utilizado |
| `OPENAI_API_KEY` | Chave de acesso à OpenAI |
| `USE_OPENAI` | Define se o provedor OpenAI será utilizado |
| `MEDIA_URL` | Caminho público dos arquivos de mídia |
| `MEDIA_ROOT` | Diretório de armazenamento das mídias |
| `MEDIA_BASE_URL` | URL base para acesso às mídias |

As variáveis devem ser configuradas no ambiente de execução, sem inserir credenciais diretamente no código-fonte.

### 4.4. Banco de dados

O ambiente normal da aplicação utiliza PostgreSQL, hospedado no Supabase.

Para executar as migrações:

```bash
python manage.py makemigrations
python manage.py migrate
```

Para criar um administrador Django:

```bash
python manage.py createsuperuser
```

Para iniciar o servidor local:

```bash
python manage.py runserver
```

### 4.5. Banco de dados nos testes

Como o projeto utiliza um banco PostgreSQL hospedado no Supabase e não depende de uma instalação local do PostgreSQL para executar os testes, foi implementada uma configuração específica para testes.

Quando o Django é executado com o comando de testes, a configuração identifica essa execução e utiliza SQLite (`test.sqlite3`).

Assim:

- Execução normal: PostgreSQL/Supabase.
- Execução dos testes: SQLite.

Essa separação permite executar os testes sem tentar criar um banco de testes diretamente no Supabase.

## 5. Autenticação e autorização

### 5.1. JWT

A autenticação da API é realizada por meio de tokens JWT.

A implementação personalizada está localizada em:

```text
core/authentication/jwt_authentication.py
```

A classe `JwtAuthentication` estende `BaseAuthentication` do Django REST Framework.

O processo de autenticação funciona da seguinte maneira:

1. A requisição envia o token no cabeçalho `Authorization`.
2. O backend verifica se o cabeçalho utiliza o formato `Bearer`.
3. O token é decodificado utilizando o algoritmo HS256.
4. A assinatura é validada com `JWT_SECRET_KEY`.
5. O identificador do usuário é obtido a partir da informação `sub`.
6. O backend consulta o usuário no banco.
7. Verifica se o usuário existe e está ativo.
8. Caso seja válido, retorna o usuário e o token autenticado.

Formato esperado:

```http
Authorization: Bearer SEU_TOKEN
```

Tokens expirados ou inválidos são rejeitados.

### 5.2. Papéis de usuário

O modelo `UserRole` define três papéis:

| Valor | Descrição |
|---|---|
| `admin` | Administrador |
| `produtor` | Agricultor/produtor |
| `tecnico` | Técnico |

### 5.3. Status da conta

O modelo `UserStatus` utiliza:

| Código | Status |
|---|---|
| 0 | Inativo |
| 1 | Ativo |
| 2 | Bloqueado |

### 5.4. Aprovação de técnicos

O modelo `TechnicianApprovalStatus` define:

| Valor | Descrição |
|---|---|
| `nao_exigida` | Aprovação não exigida |
| `pendente` | Aguardando aprovação |
| `aprovado` | Técnico aprovado |
| `rejeitado` | Cadastro rejeitado |

Técnicos precisam passar pelo processo de aprovação para utilizar funcionalidades que exigem essa condição.

Existe também o campo `can_approve_technicians`, que permite conceder a técnicos aprovados a autoridade para aprovar outros técnicos.

### 5.5. Regras de autorização

- O cadastro e o login são públicos.
- As demais operações de usuários exigem autenticação, conforme as permissões da view.
- A criação e a listagem de administradores são restritas.
- A alteração de status de usuários exige administrador ativo.
- A aprovação de técnicos pode ser realizada por administrador ativo ou técnico ativo, aprovado e autorizado.
- O acesso à fila de análises pendentes exige técnico ativo e aprovado.
- A revisão de análises também exige técnico ativo e aprovado.
- A revisão de espécies da flora utiliza a autorização de aprovação definida pelo `UserService`.

**Observação:** a regra de revisão de análises não é idêntica à regra de aprovação de técnicos e espécies da flora. No `PlantAnalysisViewSet`, a verificação específica exige papel técnico, aprovação e conta ativa, sem verificar diretamente `can_approve_technicians`.

## 6. Modelos do banco de dados

### 6.1. User

Arquivo:

```text
users/models/user_model.py
```

Representa os usuários do sistema.

Principais campos:

| Campo | Tipo / característica |
|---|---|
| `id` | BigAutoField, chave primária |
| `name` | CharField, máximo 150 |
| `phone` | CharField, máximo 20, opcional |
| `login_identifier` | CharField, máximo 50, único e opcional |
| `password_hash` | CharField, máximo 255 |
| `terms_accepted` | BooleanField |
| `terms_accepted_at` | DateTimeField, opcional |
| `is_admin` | BooleanField |
| `role` | CharField com escolhas de papel |
| `professional_register` | CharField, opcional |
| `specialty` | CharField, opcional |
| `status` | PositiveSmallIntegerField |
| `approval_status` | CharField |
| `can_approve_technicians` | BooleanField |
| `created_at` | Data de criação automática |
| `updated_at` | Data de atualização automática |

Tabela no banco:

```text
Users
```

O modelo também implementa as propriedades `is_authenticated` e `is_anonymous`, utilizadas pelo mecanismo de autenticação do Django REST Framework.

### 6.2. Farm

Arquivo:

```text
users/models/farm_model.py
```

Representa uma fazenda associada a um usuário.

| Campo | Descrição |
|---|---|
| `user` | ForeignKey para User |
| `name` | Nome da fazenda |
| `state` | Estado, opcional |
| `location` | Localização |
| `municipality` | Município |
| `created_at` | Data de criação |

Relacionamento:

- Um usuário pode possuir registros de fazenda.
- A relação utiliza `ForeignKey`.
- O `on_delete=models.CASCADE` faz com que a exclusão do usuário exclua suas fazendas.

Tabela:

```text
Farms
```

### 6.3. SearchRequest

Arquivo:

```text
analysis/models/search_request_model.py
```

Representa uma solicitação de análise de imagem.

| Campo | Descrição |
|---|---|
| `user` | Usuário responsável pela solicitação |
| `image` | Imagem enviada |
| `result_type` | Tipo do resultado da IA |
| `status` | Situação do processamento |
| `api_status_code` | Código HTTP associado |
| `request_date` | Data de criação |
| `finished_at` | Data de finalização |

A imagem é armazenada utilizando:

```python
upload_to="analysis/"
```

Tipos de resultado:

| Código | Constante |
|---|---|
| 0 | `RESULT_COMPLETE` |
| 1 | `RESULT_PARTIAL` |
| 3 | `RESULT_NOT_FOUND` |
| 4 | `RESULT_ERROR` |

Status:

| Código | Constante |
|---|---|
| 0 | `STATUS_PENDING` |
| 1 | `STATUS_PROCESSING` |
| 3 | `STATUS_COMPLETED` |
| 4 | `STATUS_FAILED` |

Tabela:

```text
SearchRequests
```

### 6.4. PlantAnalysisResult

Arquivo:

```text
analysis/models/plant_analysis_result_model.py
```

Armazena os resultados produzidos pela inteligência artificial.

| Campo | Descrição |
|---|---|
| `search_request` | Solicitação de análise associada |
| `common_name` | Nome popular |
| `scientific_name` | Nome científico |
| `susceptible_animal_species` | Animais suscetíveis |
| `description` | Descrição da planta |
| `human_risks` | Riscos para seres humanos |
| `common_symptoms` | Sintomas comuns |
| `recommended_actions` | Ações recomendadas |
| `confidence_score` | Confiança da identificação |
| `created_at` | Data de criação |

O relacionamento com `SearchRequest` é `ForeignKey`, permitindo vários resultados para uma mesma solicitação.

Tabela:

```text
PlantAnalysisResults
```

### 6.5. SearchErrorLog

Arquivo:

```text
analysis/models/search_error_log_model.py
```

Armazena informações sobre falhas ocorridas durante o processamento.

| Campo | Descrição |
|---|---|
| `search_request` | Solicitação associada |
| `request_date` | Data da ocorrência |
| `status_code` | Código HTTP |
| `error_type` | Classificação do erro |
| `error_description` | Descrição do erro |
| `error_response` | Conteúdo da resposta |

Tipos de erro:

| Código | Constante |
|---|---|
| 0 | `ERROR_API_UNAVAILABLE` |
| 1 | `ERROR_TIMEOUT` |
| 2 | `ERROR_INVALID_RESPONSE` |
| 3 | `ERROR_NOT_IDENTIFIED` |
| 4 | `ERROR_INTERNAL_ERROR` |

O relacionamento com `SearchRequest` utiliza `OneToOneField`, impedindo mais de um registro de erro para a mesma solicitação.

Tabela:

```text
SearchErrorLogs
```

### 6.6. TechnicalReview

Arquivo:

```text
analysis/models/technical_review_model.py
```

Armazena a revisão humana de uma análise realizada pela IA.

| Campo | Descrição |
|---|---|
| `search_request` | Solicitação revisada |
| `technician` | Técnico responsável |
| `final_species` | Espécie confirmada ou corrigida |
| `technical_opinion` | Parecer técnico |
| `was_corrected` | Indica se houve correção |
| `reviewed_at` | Data da revisão |

Relacionamentos:

- `search_request`: OneToOneField para SearchRequest.
- `technician`: ForeignKey para User.

O técnico utiliza `on_delete=models.PROTECT`, impedindo que sua exclusão remova ou invalide as revisões existentes.

A ordenação padrão é pela revisão mais recente.

Tabela:

```text
TechnicalReviews
```

## 7. Integração com inteligência artificial

A integração com os provedores está localizada em:

```text
core/ai/
```

O projeto possui integração com Google Gemini e OpenAI.

### 7.1. Google Gemini

Arquivo:

```text
core/ai/gemini_service.py
```

Classe:

```python
GeminiService
```

Método principal:

```python
analyse_image(image_data, mime_type)
```

Responsabilidades:

1. Receber a imagem codificada em Base64.
2. Decodificar os dados da imagem.
3. Criar o cliente do Google GenAI.
4. Utilizar a chave `GEMINI_API_KEY`.
5. Selecionar o modelo configurado em `GEMINI_MODEL`.
6. Enviar o prompt e a imagem ao modelo.
7. Solicitar resposta no formato JSON.
8. Converter o JSON em um objeto `PlantAnalysisResponse`.
9. Tratar exceções e registrar erros no logger.

Configuração identificada:

- Timeout: 30 segundos.
- Tentativas de repetição: 3.
- Backoff exponencial.
- Tratamento de respostas HTTP como 408, 429, 500, 502, 503 e 504.
- Modelo padrão: `gemini-3.1-flash-lite`.

Quando ocorre uma exceção, o serviço registra o erro e retorna uma resposta de erro estruturada.

### 7.2. OpenAI

Arquivo:

```text
core/ai/openia_service.py
```

Classe:

```python
GPTService
```

O serviço utiliza:

- Variável `OPENAI_API_KEY`.
- Modelo `gpt-4.1-mini`.
- Imagem enviada em formato Data URL Base64.
- Prompt compartilhado.
- Resposta solicitada em JSON.
- Conversão da resposta para `PlantAnalysisResponse`.

Em caso de exceção, retorna uma resposta de erro.

### 7.3. Seleção do provedor

O serviço de análise utiliza a variável:

```text
USE_OPENAI
```

O comportamento é:

- `True`: utiliza OpenAI.
- `False`: utiliza Google Gemini.

O padrão configurado é `False`, portanto o Gemini é utilizado quando a variável não está definida.

### 7.4. Estrutura da resposta da IA

A resposta esperada contém os seguintes campos:

```json
{
  "ResultType": 0,
  "ErrorMessage": null,
  "AnalysisResults": [
    {
      "CommonName": "Nome popular",
      "ScientificName": "Nome científico",
      "SusceptibleAnimalSpecies": [],
      "HumanRisks": "Descrição dos riscos",
      "Description": "Descrição da planta",
      "CommonSymptoms": [],
      "RecommendedActions": [],
      "ConfidenceScore": 95
    }
  ]
}
```

A estrutura é convertida para o objeto `PlantAnalysisResponse`.

Os testes desse componente verificam:

- Resposta completa.
- Resposta parcial.
- Planta não identificada.
- JSON inválido.
- Resposta vazia.
- Tipo de resultado inválido.
- Resultado completo sem espécies.
- Confiança abaixo do limite esperado.
- Resultado parcial com quantidade insuficiente de identificações.
- Planta não identificada com resultados indevidos.
- Campos obrigatórios ausentes.
- Campo de animais suscetíveis nulo.

**Observação:** os testes recebidos demonstram essas regras de validação. Os detalhes internos da implementação devem ser consultados no arquivo da classe caso seja necessário alterar o parser.

## 8. Fluxo de análise de imagem

Arquivo principal:

```text
analysis/services/plant_analisys_service.py
```

Classe:

```python
PlantAnalysisService
```

Método principal:

```python
analisys(dto)
```

O método utiliza transação atômica.

### 8.1. Etapas do processamento

1. Recebe os dados estruturados em um DTO.
2. Busca o usuário responsável.
3. Gera um nome de arquivo com UUID.
4. Decodifica a imagem Base64.
5. Cria uma solicitação de análise com status em processamento.
6. Salva a imagem.
7. Seleciona o provedor de IA conforme `USE_OPENAI`.
8. Envia a imagem para análise.
9. Interpreta o resultado recebido.
10. Armazena os resultados ou registra a falha.
11. Retorna os dados da análise.

### 8.2. Resultado completo ou parcial

Quando a IA retorna resultado completo ou parcial:

- A solicitação é marcada como concluída.
- `api_status_code` recebe 200.
- `result_type` recebe o tipo retornado pela IA.
- `finished_at` recebe a data de finalização.
- Cada identificação retornada é armazenada em `PlantAnalysisResult`.

Campos como animais suscetíveis, sintomas e ações recomendadas são armazenados como textos separados por ponto e vírgula.

### 8.3. Resultado sem identificação ou erro

Quando a IA não consegue identificar a planta ou retorna erro:

- A solicitação é marcada como falha.
- O tipo do resultado é armazenado.
- A data de finalização é registrada.
- Um `SearchErrorLog` é criado com a descrição e a resposta recebida.

### 8.4. Exceções inesperadas

O serviço também possui tratamento geral de exceções.

Quando ocorre uma falha inesperada:

- A solicitação recebe status de falha.
- O código HTTP armazenado passa a ser 500.
- O resultado é marcado como erro.
- O log de erro é criado ou atualizado.
- A API retorna uma mensagem genérica para o usuário.

Mensagem utilizada:

```text
Houve um erro no processamento da imagem.
Por favor, tente novamente mais tarde.
```

### 8.5. Histórico e detalhes

O `PlantAnalysisService` também implementa:

**get_history(user_id, request)**

- Verifica a existência do usuário.
- Busca somente análises com resultado completo.
- Ordena as solicitações da mais recente para a mais antiga.
- Retorna informações resumidas.
- Inclui o primeiro resultado encontrado e dados de eventual revisão técnica.

**get_details(search_request_id, user_id, request)**

- Verifica a existência do usuário.
- Busca a solicitação pertencente ao usuário informado.
- Retorna resultados detalhados.
- Inclui URL da imagem.
- Converte campos separados por ponto e vírgula em listas.
- Retorna informações de erro quando existentes.
- Inclui dados da revisão técnica, caso exista.

**get_all_analysis(requested_by)**

- Verifica a existência do solicitante.
- Exige que seja administrador.
- Busca todas as análises.
- Retorna informações resumidas, incluindo resultado ou descrição do erro.

## 9. Validação de imagens

Arquivo:

```text
analysis/serializers/analysis_serializer.py
```

Serializer:

```python
AnalysisSerializer
```

A imagem é recebida como Base64 Data URI.

### 9.1. Regras de validação

| Regra | Valor |
|---|---|
| Formatos permitidos | JPEG e PNG |
| Tamanho máximo | 10 MB |
| Largura mínima | 300 pixels |
| Altura mínima | 300 pixels |

O serializer:

1. Verifica se o conteúdo começa com `data:image/`.
2. Verifica a presença de `;base64,`.
3. Extrai o MIME type.
4. Aceita somente JPEG e PNG.
5. Decodifica o Base64 em modo estrito.
6. Verifica o tamanho da imagem.
7. Utiliza Pillow para abrir e verificar o arquivo.
8. Confere o formato real da imagem.
9. Verifica as dimensões mínimas.
10. Converte os dados para `AnalysisDto`.

A validação evita que dados inválidos ou formatos não permitidos sejam encaminhados ao processamento da IA.

## 10. API — Endpoints

A API utiliza Django REST Framework e os roteadores `DefaultRouter`.

Os caminhos abaixo consideram o prefixo geral `/api/`.

### 10.1. Usuários

| Método | Endpoint | Finalidade |
|---|---|---|
| POST | `/api/users/` | Cadastro de usuário |
| POST | `/api/users/login/` | Login |
| POST | `/api/users/admins/` | Cadastro de administrador |
| GET | `/api/users/admins/list/` | Listagem de administradores |
| GET | `/api/users/` | Listagem de usuários |
| PATCH | `/api/users/status/` | Alteração do status de usuário |
| PATCH | `/api/users/profile/` | Atualização de perfil |
| GET | `/api/users/technicians/pending/` | Listagem de técnicos pendentes |
| PATCH | `/api/users/{id}/approval/` | Aprovação ou rejeição de técnico |
| PATCH | `/api/users/{id}/approval-authority/` | Alteração da autoridade de aprovação |

As rotas são implementadas pelo `UserViewSet`.

Cadastro e login permitem acesso sem autenticação. As demais ações exigem autenticação e verificações específicas de autorização.

### 10.2. Análises

| Método | Endpoint | Finalidade |
|---|---|---|
| POST | `/api/analysis/` | Envio de imagem para análise |
| GET | `/api/analysis/?userId={id}` | Histórico do usuário |
| GET | `/api/analysis/{id}/?userId={id}` | Detalhes de uma análise |
| GET | `/api/analysis/all-analysis/?requested_by={id}` | Monitoramento administrativo |
| GET | `/api/analysis/pending/` | Fila de análises pendentes de revisão |
| PATCH | `/api/analysis/{id}/review/` | Revisão técnica |

O endpoint de análise recebe a imagem como Base64 Data URI.

As rotas de histórico e detalhes exigem o parâmetro `userId`, que deve corresponder ao usuário autenticado.

O monitoramento administrativo exige `requested_by` e valida se o solicitante é o próprio usuário autenticado e administrador.

### 10.3. Flora

| Método | Endpoint | Finalidade |
|---|---|---|
| POST | `/api/plants/` | Envio de espécie para cadastro |
| GET | `/api/plants/` | Listagem de espécies aprovadas |
| GET | `/api/plants/pending/` | Listagem de espécies pendentes |
| PATCH | `/api/plants/{id}/review/` | Aprovação ou rejeição de espécie |

Todas as operações do `FloraSpeciesViewSet` exigem autenticação.

### 10.4. Documentação da API

O projeto disponibiliza:

| Endpoint | Finalidade |
|---|---|
| `/api/schema/` | Esquema OpenAPI |
| `/api/docs/` | Swagger UI |
| `/api/redoc/` | ReDoc |
| `/admin/` | Administração Django |

A documentação utiliza `drf-spectacular`.

## 11. Regras de negócio — Usuários

O gerenciamento de usuários está concentrado no `UserService`.

### 11.1. Cadastro

O cadastro verifica:

- Telefone único.
- Papel permitido: produtor ou técnico.
- Registro profissional único quando informado para técnicos.
- Senha armazenada com hash.
- Aprovação inicial de técnicos como pendente.
- Aprovação não exigida para produtores.
- Criação do perfil técnico quando aplicável.
- Criação da fazenda do produtor quando os dados são enviados.

O serviço retorna informações do usuário e token JWT.

### 11.2. Login

O login diferencia os tipos de usuário:

- Administradores utilizam `login_identifier`.
- Produtores e técnicos utilizam telefone.

A senha é verificada com `check_password`.

Usuários inativos ou bloqueados não podem realizar login.

O token JWT possui validade de 24 horas.

### 11.3. Administradores

A criação de administradores:

- Exige solicitante administrador ativo.
- Normaliza o identificador de login para letras minúsculas.
- Verifica a unicidade do identificador.
- Armazena a senha com hash.
- Cria o usuário com papel de administrador.

A listagem de administradores também é restrita a administradores ativos.

### 11.4. Alteração de status

Um administrador ativo pode alterar o status de outros usuários para:

- Ativo.
- Inativo.
- Bloqueado.

O serviço rejeita status inválidos e alterações para o mesmo status já existente.

### 11.5. Atualização de perfil

O usuário pode atualizar seus dados cadastrais, respeitando as validações de telefone e nome.

Quando existe uma fazenda associada, os dados da fazenda também podem ser atualizados.

### 11.6. Aprovação de técnicos

A aprovação pode ser realizada por:

- Administrador ativo.
- Técnico ativo, aprovado e com permissão para aprovar outros técnicos.

Somente técnicos com aprovação pendente podem ser avaliados.

O resultado pode ser aprovado ou rejeitado.

A permissão `can_approve_technicians` pode ser alterada somente por administrador ativo e o usuário-alvo deve ser um técnico aprovado.

## 12. Regras de negócio — Flora

Arquivos principais:

```text
flora/views.py
flora/services/flora_service.py
```

### 12.1. Cadastro de espécie

Para cadastrar uma espécie, o usuário precisa ser:

- Técnico.
- Ativo.
- Aprovado.

As espécies enviadas são registradas inicialmente com status pendente.

### 12.2. Catálogo aprovado

A listagem pública dentro da API autenticada retorna somente espécies aprovadas.

### 12.3. Fila de espécies pendentes

A consulta de submissões pendentes exige autorização para revisão.

A permissão é verificada utilizando a regra de aprovação de técnicos do `UserService`.

### 12.4. Revisão de espécies

A revisão pode aprovar ou rejeitar uma espécie.

O processo:

1. Verifica a permissão do responsável.
2. Valida o status solicitado.
3. Busca a espécie.
4. Bloqueia a atualização concorrente com `select_for_update`.
5. Verifica se a espécie ainda está pendente.
6. Impede que o autor da submissão aprove sua própria espécie.
7. Registra o responsável pela revisão.
8. Armazena o parecer e a data da revisão.

As operações de criação e revisão utilizam transações atômicas.

## 13. Revisão técnica das análises

A revisão técnica permite que um técnico avalie o resultado gerado pela inteligência artificial.

### 13.1. Fila de análises pendentes

O endpoint:

```http
GET /api/analysis/pending/
```

Retorna análises que:

- Foram concluídas.
- Possuem resultado completo ou parcial.
- Possuem resultados armazenados.
- Ainda não possuem revisão técnica.

A fila exige técnico ativo e aprovado.

Os dados apresentados incluem:

- Identificador da análise.
- Nome do produtor.
- Nome da fazenda.
- Data de envio.
- Espécie identificada pela IA.
- Confiança da IA.
- Status da revisão.
- URL da imagem.

### 13.2. Confirmação ou correção

O endpoint:

```http
PATCH /api/analysis/{id}/review/
```

Permite que o técnico:

- Confirme a identificação da IA.
- Corrija a espécie identificada.

A revisão registra:

- Técnico responsável.
- Parecer técnico.
- Espécie final, quando corrigida.
- Indicador `was_corrected`.
- Data da revisão.

### 13.3. Restrições

- A análise precisa existir.
- Precisa estar concluída.
- Precisa possuir resultado completo ou parcial.
- Precisa possuir ao menos um resultado original.
- Não pode ter revisão técnica anterior.
- O técnico não pode revisar uma análise mais de uma vez.

Quando a análise já foi revisada, a API retorna conflito HTTP 409.

A revisão não apaga o resultado original da IA.

## 14. Tratamento de erros

O backend utiliza códigos HTTP e mensagens para comunicar falhas.

Exemplos identificados nos testes:

| Situação | Código HTTP esperado |
|---|---|
| Dados inválidos | 400 |
| Usuário não autenticado | 401 |
| Usuário sem permissão | 403 |
| Registro inexistente | 404 |
| Análise já revisada | 409 |
| Erro interno inesperado | 500 |

### 14.1. Erros de inteligência artificial

O serviço de análise converte erros internos em registros `SearchErrorLog`.

Na consulta de detalhes, os erros são apresentados com códigos mais amigáveis:

| Tipo de erro | Código retornado |
|---|---|
| Serviço de IA indisponível | `AI_SERVICE_UNAVAILABLE` |
| Tempo de espera excedido | `AI_TIMEOUT` |
| Resposta inválida | `AI_INVALID_RESPONSE` |
| Planta não identificada | `PLANT_NOT_IDENTIFIED` |
| Erro interno | `INTERNAL_ERROR` |
| Erro desconhecido | `UNKNOWN_ERROR` |

Caso a análise tenha falhado sem possuir log de erro, o serviço pode retornar:

```text
ANALYSIS_FAILED
```

## 15. Testes automatizados

O projeto possui testes utilizando as ferramentas de teste do Django e do Django REST Framework.

Principais classes e coberturas identificadas nos arquivos enviados:

### 15.1. Usuários

`UserIntegrationRoutesTests`

Verifica:

- Cadastro de usuários.
- Validação de dados obrigatórios.
- Aceite dos termos.
- Senha inválida.
- Confirmação de senha.
- Telefone duplicado.
- Login de produtores.
- Login de administradores.
- Atualização de perfil.
- Listagem de usuários.
- Cadastro de administradores.
- Listagem de administradores.
- Alteração de status.

`UserMockRoutesTests`

Utiliza `unittest.mock.patch` para simular métodos do `UserService` e verificar:

- Cadastro.
- Login.
- Atualização de perfil.

`test_error_handling.py`

Verifica:

- Ausência de parâmetros obrigatórios.
- Usuário sem permissão.
- Tentativa de consultar dados de outro usuário.
- Tentativa de atualizar perfil de outro usuário.

`ForeignKeyTests`

Verifica a integridade do relacionamento entre usuário e fazenda.

### 15.2. Análises

`AnalysisErrorHandlingTests`

Verifica:

- Mensagens amigáveis para erros de IA.
- Parâmetros obrigatórios do histórico.
- Validação de identificadores.
- Acesso administrativo.
- Respostas para registros inexistentes.

`AnalysisHistoryIntegrationTests`

Verifica:

- Histórico com resultados completos.
- Histórico vazio.
- Ausência de parâmetro.
- Identificadores inválidos.
- Exclusão de resultados parciais e erros.
- Ordenação por data.

`AnalysisMockRoutesTests`

Utiliza mocks para testar:

- Monitoramento administrativo.
- Histórico.
- Detalhes de análise.
- Bloqueio de usuários não administradores.

`TechnicalReviewRoutesTests`

Verifica:

- Acesso anônimo negado.
- Acesso de técnicos aprovados.
- Bloqueio de produtores e técnicos pendentes.
- Confirmação de identificação.
- Correção de identificação.
- Obrigatoriedade da espécie final quando há correção.
- Impedimento de revisão duplicada.
- Remoção de análises revisadas da fila.

`UniqueConstraintTests`

Verifica a restrição de unicidade do relacionamento entre `SearchErrorLog` e `SearchRequest`.

### 15.3. Validação da resposta da IA

Os testes do `PlantAnalysisResponse` verificam:

- Respostas completas.
- Respostas parciais.
- Plantas não identificadas.
- JSON inválido.
- Resposta vazia.
- Tipo de resultado inválido.
- Ausência de resultados obrigatórios.
- Confiança abaixo do limite.
- Quantidade insuficiente de resultados parciais.
- Campos obrigatórios ausentes.
- Campo de animais suscetíveis nulo.

### 15.4. Integridade do banco

Os testes também verificam:

- Restrições UNIQUE.
- Restrições FOREIGN KEY.
- Relacionamento entre usuários e fazendas.
- Relacionamento um para um entre solicitações e logs de erro.

### 15.5. Resultado da execução

Em uma execução registrada durante o desenvolvimento, o backend apresentou:

```text
Ran 114 tests in 20.761s

OK
Destroying test database for alias 'default'...
```

Portanto, naquele momento, os 114 testes executados foram aprovados.

As mensagens de violação de UNIQUE e FOREIGN KEY observadas durante essa execução faziam parte dos testes de integridade do banco e não representaram falhas da suíte.

## 16. Deploy e execução em produção

O backend é implantado no Render.

Informações de configuração identificadas:

| Configuração | Valor |
|---|---|
| Serviço | `analisaai-api` |
| Repositório | `roniealmeida/pi2-2026-2-equipe-9` |
| Diretório raiz | `api` |
| Região | Oregon |
| Runtime | Docker |
| Imagem base do Dockerfile | `python:3.12-slim` |
| Servidor de aplicação | Gunicorn |

O Dockerfile executa as migrações e inicia o Gunicorn.

As variáveis de ambiente precisam ser configuradas no serviço de hospedagem, incluindo banco de dados, autenticação e credenciais de IA.

O frontend é hospedado separadamente e utiliza a variável `VITE_API_URL` para indicar o endereço da API.

## 17. Pontos importantes para manutenção

### 17.1. Banco de dados

- A aplicação normal utiliza PostgreSQL.
- Os testes utilizam SQLite.
- Alterações nos modelos devem ser acompanhadas de migrações.
- Os relacionamentos e restrições de integridade devem ser preservados.

### 17.2. Integração com IA

- O provedor utilizado depende de `USE_OPENAI`.
- O Gemini é o provedor padrão.
- As respostas precisam respeitar o formato esperado pelo parser.
- Alterações no prompt podem afetar o formato e a qualidade das respostas.
- Falhas de provedores devem continuar sendo tratadas sem expor detalhes internos ao usuário.

### 17.3. Autenticação

- A chave JWT deve permanecer em variável de ambiente.
- Os tokens possuem validade de 24 horas.
- As permissões das views e as verificações de regras de negócio devem ser mantidas consistentes.
- A autorização de técnicos para revisão de análises é diferente da autorização para aprovar técnicos e espécies.

### 17.4. Armazenamento de imagens

- As imagens são armazenadas em `MEDIA_ROOT`.
- O caminho de upload das análises é `analysis/`.
- A configuração de mídia precisa estar adequada ao ambiente de implantação.

### 17.5. Documentação

As alterações nas rotas e serializers devem refletir na documentação OpenAPI, Swagger e ReDoc.

Antes de concluir alterações no backend, é importante executar a suíte de testes.

## 18. Comandos úteis

Ativar ambiente virtual no Windows:

```cmd
.venv\Scripts\activate
```

Instalar dependências:

```cmd
pip install -r requirements.txt
```

Criar migrações:

```cmd
python manage.py makemigrations
```

Aplicar migrações:

```cmd
python manage.py migrate
```

Executar testes:

```cmd
python manage.py test
```

Iniciar servidor local:

```cmd
python manage.py runserver
```

Verificar arquivos modificados:

```cmd
git status
```

Adicionar alterações:

```cmd
git add .
```

Criar commit:

```cmd
git commit -m "mensagem do commit"
```

Enviar alterações:

```cmd
git push origin main
```

## 19. Considerações finais

O backend do AnalisaAI possui uma estrutura organizada em aplicações Django, com separação entre autenticação, gerenciamento de usuários, análises de imagens, integração com inteligência artificial e gerenciamento da flora.

O fluxo principal envolve o envio de uma imagem, validação, processamento por um provedor de IA, armazenamento dos resultados e disponibilização das informações ao usuário.

Além disso, o sistema possui mecanismos de revisão técnica, permitindo que profissionais aprovados confirmem ou corrijam as identificações realizadas pela inteligência artificial.

A manutenção deve preservar principalmente:

- A integridade dos relacionamentos do banco.
- As regras de autorização.
- A validação das imagens.
- O tratamento de falhas dos provedores de IA.
- O registro das análises e revisões.
- A compatibilidade entre backend e frontend.
- A execução dos testes automatizados.

Este documento reúne as informações verificadas durante a análise dos arquivos do backend e serve como referência para desenvolvedores que precisem compreender, manter ou dar continuidade ao projeto AnalisaAI.
