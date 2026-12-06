# KT_BACKEND.md

# KT — Backend AnalisaAI

## 1. Visão geral

O backend do AnalisaAI é responsável pelo gerenciamento de usuários, propriedades rurais, análises de plantas, histórico de consultas, revisões técnicas e cadastro de espécies da flora.

A aplicação foi desenvolvida em **Python**, utilizando **Django** e **Django REST Framework**, disponibilizando uma API REST para comunicação com o frontend.

A análise de imagens utiliza serviços de inteligência artificial, com integração ao Gemini e possibilidade de utilização do OpenAI.

### Tecnologias principais

- Python
- Django
- Django REST Framework
- PostgreSQL
- SQLite para execução dos testes
- PyJWT para autenticação
- Google Gemini e OpenAI para análise de imagens
- drf-spectacular para documentação da API
- Supabase para serviços de banco de dados e armazenamento

---

## 2. Arquitetura do backend

O backend está organizado em aplicações, cada uma responsável por uma parte do sistema.

| Aplicação | Responsabilidade |
|---|---|
| `users` | Cadastro, autenticação, gerenciamento de usuários e propriedades |
| `analysis` | Solicitação de análises, resultados, histórico e revisões técnicas |
| `flora` | Cadastro, consulta e aprovação de espécies da flora |
| `core` | Funcionalidades compartilhadas, autenticação e integração com IA |
| `config` | Configurações gerais e inicialização do projeto Django |

### Fluxo de uma requisição

De maneira geral, uma requisição segue este fluxo:

1. O cliente envia uma requisição HTTP para a API.
2. A URL direciona a requisição para a View correspondente.
3. O Serializer valida e organiza os dados recebidos.
4. Quando necessário, os dados são convertidos para um DTO.
5. A camada Service executa as regras de negócio.
6. Os Models são utilizados para consultar ou persistir informações no banco de dados.
7. A View retorna a resposta HTTP ao cliente.

**Responsabilidades das camadas:**

- **URLs:** definem os caminhos de acesso aos recursos.
- **Views:** recebem as requisições e coordenam o fluxo.
- **Serializers:** validam e serializam os dados.
- **DTOs:** transportam os dados entre as camadas.
- **Services:** concentram as regras de negócio.
- **Models:** representam as entidades e estruturas persistidas no banco.

Nem todas as operações precisam utilizar todas essas camadas. A estrutura depende da complexidade da funcionalidade.

---

## 3. Estrutura de pastas

A estrutura principal do backend está organizada da seguinte forma:

```text
api/
├── analysis/
│   ├── migrations/
│   ├── models/
│   ├── serializers/
│   ├── services/
│   ├── tests/
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
│
├── config/
│   ├── asgi.py
│   ├── settings.py
│   ├── settings_test.py
│   ├── test_settings.py
│   ├── urls.py
│   └── wsgi.py
│
├── core/
│   ├── ai/
│   │   ├── responses/
│   │   ├── gemini_service.py
│   │   ├── openia_service.py
│   │   └── prompt.py
│   ├── authentication/
│   │   └── jwt_authentication.py
│   ├── database/
│   │   └── base_repository.py
│   └── middlewares/
│       └── api_logger.py
│
├── flora/
│   ├── migrations/
│   ├── serializers/
│   ├── services/
│   ├── tests/
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
│
├── users/
│   ├── dtos/
│   ├── migrations/
│   ├── models/
│   ├── serializers/
│   ├── services/
│   ├── tests/
│   ├── admin.py
│   ├── apps.py
│   ├── schema.py
│   ├── urls.py
│   └── views.py
│
├── .dockerignore
├── .env.exemple
├── docker-compose.yml
├── Dockerfile
├── manage.py
├── README.md
├── requirements.txt
├── schema.yml
└── seed.sql
```

### Principais diretórios

- `models/`: contém os modelos responsáveis pela representação dos dados.
- `serializers/`: contém as validações e serializações das requisições e respostas.
- `services/`: contém a lógica de negócio.
- `dtos/`: contém objetos utilizados para transportar dados entre as camadas.
- `tests/`: contém os testes automatizados.
- `migrations/`: contém as migrações responsáveis por alterações na estrutura do banco de dados.
- `core/ai/`: contém os serviços e recursos utilizados na integração com inteligência artificial.
- `core/authentication/`: contém a implementação da autenticação JWT.

### Arquivos principais da raiz

- `manage.py`: executa comandos administrativos do Django.
- `requirements.txt`: lista as dependências do projeto.
- `Dockerfile`: define a construção da imagem da aplicação.
- `docker-compose.yml`: configura a execução dos serviços com Docker Compose.
- `.env.exemple`: exemplo das variáveis de ambiente necessárias.
- `schema.yml`: arquivo de schema da API.
- `seed.sql`: contém comandos SQL utilizados para inicialização de dados.

---

## 4. Principais regras de negócio

Esta seção apresenta as principais regras do sistema e os arquivos onde estão implementadas.

### 4.1 Usuários e autenticação

**Arquivos principais:**

- `users/services/user_service.py`
- `users/models/user_model.py`
- `users/models/farm_model.py`
- `users/views.py`
- `users/serializers/`
- `core/authentication/jwt_authentication.py`

**Regras principais:**

- O sistema possui usuários com os papéis de administrador, produtor e técnico.
- O cadastro de usuários permite produtores e técnicos.
- Técnicos cadastrados ficam pendentes de aprovação.
- A senha é armazenada utilizando hash.
- O login verifica as credenciais e a situação do usuário.
- Usuários inativos ou bloqueados não podem realizar login.
- Administradores podem gerenciar usuários e alterar seus status.
- Técnicos aprovados com autorização podem aprovar outros técnicos.
- Produtores podem cadastrar informações de suas propriedades.

A autenticação utiliza tokens JWT enviados no cabeçalho `Authorization`, no formato Bearer.

### 4.2 Análise de plantas

**Arquivos principais:**

- `analysis/services/plant_analisys_service.py`
- `analysis/models/search_request_model.py`
- `analysis/models/plant_analysis_result_model.py`
- `analysis/models/search_error_log_model.py`
- `analysis/serializers/analysis_serializer.py`
- `analysis/views.py`

**Regras principais:**

- O usuário precisa estar autenticado para solicitar uma análise.
- A imagem enviada passa por validações de formato, tamanho e dimensões.
- São aceitas imagens JPEG e PNG.
- O limite de tamanho da imagem é de 10 MB.
- A imagem é enviada para o serviço de inteligência artificial configurado.
- O resultado pode ser completo, parcial, não identificado ou apresentar erro.
- Os resultados são armazenados e associados à solicitação.
- Quando ocorre uma falha, o sistema registra informações do erro.
- O histórico de análises é disponibilizado conforme as regras implementadas no serviço.

### 4.3 Revisão técnica

**Arquivos principais:**

- `analysis/models/technical_review_model.py`
- `analysis/serializers/technical_review_serializer.py`
- `analysis/views.py`
- `analysis/services/plant_analisys_service.py`

**Regras principais:**

- Somente técnicos ativos e aprovados podem realizar revisões.
- A revisão é permitida para análises concluídas com resultado completo ou parcial.
- Uma solicitação não pode receber mais de uma revisão técnica.
- A revisão pode registrar a espécie identificada pelo técnico e sua opinião técnica.
- O histórico da revisão fica associado à solicitação analisada.

### 4.4 Cadastro e aprovação de espécies da flora

**Arquivos principais:**

- `flora/services/flora_service.py`
- `flora/views.py`
- `flora/models.py`
- `flora/serializers/flora_species_serializer.py`

**Regras principais:**

- Somente técnicos ativos e aprovados podem enviar espécies para cadastro.
- Uma espécie enviada fica pendente de aprovação.
- Apenas administradores ativos ou técnicos aprovados com permissão de aprovação podem revisar os cadastros.
- O responsável pelo envio não pode aprovar a própria submissão.
- Somente espécies aprovadas são disponibilizadas na listagem pública autenticada.

---

## 5. Como executar os testes

O projeto possui testes automatizados organizados dentro das aplicações.

### 5.1 Preparar o ambiente

Na pasta `api`, crie e ative o ambiente virtual:

```bash
python -m venv .venv
```

No Windows:

```cmd
.venv\Scripts\activate
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

### 5.2 Executar os testes

Na pasta `api`, execute:

```bash
python manage.py test
```

O Django irá localizar e executar os testes automatizados das aplicações.

### 5.3 Interpretar o resultado

Ao final da execução, o terminal apresenta a quantidade de testes executados e o resultado.

- `OK`: todos os testes executados passaram.
- `FAIL`: um ou mais testes apresentaram falhas nas verificações.
- `ERROR`: ocorreu um erro durante a execução de algum teste.

**Resultado verificado no projeto:** 114 testes executados com sucesso.

```text
Ran 114 tests in 20.105s

OK
```

---

## 6. Como adicionar uma nova rota

Para adicionar uma nova funcionalidade à API, é necessário implementar as camadas correspondentes e disponibilizar o caminho de acesso.

O exemplo abaixo utiliza como referência a organização da funcionalidade de cadastro de usuários.

### Passo 1 — Criar ou identificar a URL

A aplicação deve possuir um arquivo `urls.py`, responsável por registrar suas rotas.

Exemplo: `users/urls.py`.

O projeto utiliza o sistema de roteamento do Django REST Framework para registrar ViewSets.

### Passo 2 — Implementar a View

No arquivo `views.py`, implemente a ação responsável por receber a requisição.

A View deve:

- Receber os dados enviados pelo cliente.
- Verificar as permissões de acesso.
- Acionar o Serializer para validação.
- Encaminhar os dados para a camada Service.
- Retornar a resposta HTTP adequada.

### Passo 3 — Criar o Serializer

Na pasta `serializers/`, crie ou atualize o Serializer responsável pela validação dos dados.

Ele deve verificar se os campos obrigatórios foram enviados e se os valores recebidos estão no formato esperado.

### Passo 4 — Criar o DTO, quando necessário

Se a funcionalidade utilizar DTOs, crie o objeto correspondente na pasta `dtos/`.

O DTO organiza os dados que serão encaminhados para a camada de serviço.

### Passo 5 — Implementar a regra de negócio

Na pasta `services/`, implemente a lógica da funcionalidade.

A camada Service deve concentrar as regras de negócio, evitando que a View acumule responsabilidades.

### Passo 6 — Atualizar os Models, se necessário

Se a nova funcionalidade precisar armazenar informações que ainda não existem no banco, atualize ou crie os Models correspondentes.

Depois, gere e aplique as migrações:

```bash
python manage.py makemigrations
python manage.py migrate
```

### Passo 7 — Registrar a rota

Registre a ViewSet no arquivo `urls.py` da aplicação, utilizando o router do Django REST Framework.

Dessa forma, o endpoint ficará disponível para receber as requisições.

### Passo 8 — Criar os testes

Na pasta `tests/`, crie testes para verificar:

- Funcionamento da rota.
- Validação dos dados.
- Permissões de acesso.
- Respostas de sucesso.
- Tratamento de erros.

Execute os testes:

```bash
python manage.py test
```

### Passo 9 — Conferir a documentação da API

O projeto utiliza o `drf-spectacular` para gerar a documentação da API.

Os principais endereços são:

| Recurso | Caminho |
|---|---|
| Schema OpenAPI | `/api/schema/` |
| Swagger UI | `/api/docs/` |
| ReDoc | `/api/redoc/` |

Após adicionar a rota, confira se ela aparece corretamente na documentação e se os parâmetros, métodos e respostas estão descritos adequadamente.

---

## 7. Configuração e execução do backend

As configurações gerais estão localizadas em `config/settings.py`.

As variáveis de ambiente são utilizadas para configurar informações como banco de dados, autenticação, serviços externos e armazenamento.

O arquivo `.env.exemple` serve como referência para a configuração do ambiente local. Os valores reais devem ser definidos em um arquivo `.env`, sem serem enviados ao repositório.

Para iniciar o servidor de desenvolvimento:

```bash
python manage.py runserver
```

O backend ficará disponível, por padrão, em:

```text
http://127.0.0.1:8000/
```

As configurações de banco de dados e demais integrações devem estar corretamente definidas antes da execução da aplicação.

---

## 8. Considerações finais

A organização do backend do AnalisaAI separa as responsabilidades entre aplicações e camadas, facilitando a manutenção, os testes e a evolução das funcionalidades.

Ao desenvolver novas funcionalidades, deve-se respeitar a estrutura existente, manter as regras de negócio na camada Service, validar os dados recebidos e criar testes para garantir o funcionamento da API.
