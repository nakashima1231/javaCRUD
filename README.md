# Loja API

API REST para gerenciamento de uma loja, desenvolvida com Java e Spring Boot. O projeto contempla o gerenciamento de clientes, produtos, vendedores e vendas, com controle de estoque, autenticação JWT e autorização baseada em perfis de acesso.

O objetivo é aplicar conceitos de desenvolvimento backend, organização em camadas, regras de negócio, persistência de dados e segurança em uma aplicação próxima de um cenário real.

## Tecnologias

- **Java 25:** linguagem de programação.
- **Spring Boot 4.1.2:** estrutura principal da aplicação.
- **Spring Web MVC:** criação dos endpoints REST.
- **Spring Data JPA / Hibernate:** persistência e mapeamento das entidades.
- **Spring Security:** autenticação e controle de acesso.
- **JWT (JJWT):** geração e validação de tokens.
- **PostgreSQL 18:** banco de dados relacional.
- **Bean Validation:** validação de dados de entrada.
- **Springdoc OpenAPI / Swagger UI:** documentação interativa da API.
- **Lombok:** redução de código repetitivo.
- **Docker / Docker Compose:** conteinerização e execução do ambiente.
- **JUnit 5, Mockito e AssertJ:** testes automatizados.

## Funcionalidades

- **Clientes:** cadastro, consulta, atualização e desativação.
- **Produtos:** cadastro, consulta, atualização, desativação e controle de estoque.
- **Vendedores:** cadastro, consulta, atualização e desativação.
- **Vendas:** registro de vendas com múltiplos produtos, cálculo automático do valor total e atualização do estoque.
- **Cancelamento:** cancelamento de vendas com reposição automática dos produtos ao estoque.
- **Autenticação:** login com e-mail e senha, retornando um token JWT.
- **Autorização:** controle de acesso por perfil (ADMIN e VENDEDOR).
- **Validação:** validação dos dados recebidos e das regras de negócio.
- **Tratamento de erros:** respostas padronizadas em formato JSON.

## Como executar

### Pré-requisitos

- Docker e Docker Compose.

Não é necessário instalar o Java nem o PostgreSQL para executar a aplicação: os dois rodam dentro dos containers. O Java 25 só é necessário para executar os testes ou rodar a aplicação fora do Docker.

### 1. Clone o repositório

```bash
git clone https://github.com/nakashima1231/javaCRUD.git
cd javaCRUD
```

### 2. Configure as variáveis de ambiente

Copie o arquivo de exemplo:

```bash
cp .env.example .env
```

No Windows (PowerShell):

```powershell
Copy-Item .env.example .env
```

Preencha o arquivo `.env`:

```env
DB_PASSWORD=sua_senha_do_banco
ADMIN_EMAIL=admin@loja.com
ADMIN_SENHA=sua_senha_administrativa
JWT_SECRET=sua_chave_secreta_com_pelo_menos_32_bytes
```

A chave JWT deve ter pelo menos 32 bytes para o algoritmo de assinatura utilizado (HS256). O arquivo `.env` não é versionado.

### 3. Inicie a aplicação

Na raiz do projeto, execute:

```bash
docker compose up --build
```

O Docker Compose irá:

1. Criar o container do PostgreSQL.
2. Aguardar o banco ficar disponível por meio do healthcheck.
3. Construir a aplicação utilizando Java 25.
4. Iniciar a API na porta `8080`.

Na primeira inicialização, um usuário ADMIN é criado automaticamente com as credenciais configuradas no `.env`, caso ainda não exista um administrador cadastrado.

### 4. Acesse a API

- API: `http://localhost:8080`
- PostgreSQL: `localhost:5433`

O banco de dados é persistido em um volume Docker chamado `loja-dados`.

Para encerrar os containers:

```bash
docker compose down
```

Para encerrar e remover também os dados persistidos:

```bash
docker compose down -v
```

## Documentação da API

A API possui documentação interativa gerada com Springdoc OpenAPI. Com a aplicação em execução, acesse:

- **Swagger UI:** `http://localhost:8080/swagger-ui/index.html`
- **OpenAPI JSON:** `http://localhost:8080/v3/api-docs`

As rotas da documentação são públicas. Para testar os endpoints protegidos pelo Swagger:

1. Execute `POST /auth/login` com o e-mail e a senha do administrador definidos no `.env`.
2. Copie o token retornado.
3. Clique em **Authorize**, no topo da página, e cole o token.

A partir daí, as requisições feitas pela página enviam o token automaticamente.

## Controle de acesso

A aplicação utiliza dois perfis de acesso:

- **ADMIN:** possui permissões administrativas sobre os recursos da loja.
- **VENDEDOR:** possui acesso às operações de consulta e vendas, respeitando as regras de negócio.

| Operação | ADMIN | VENDEDOR |
|---|:---:|:---:|
| Consultar clientes | ✓ | ✓ |
| Cadastrar clientes | ✓ | ✓ |
| Atualizar clientes | ✓ | ✓ |
| Desativar clientes | ✓ | ✗ |
| Consultar produtos | ✓ | ✓ |
| Cadastrar produtos | ✓ | ✗ |
| Atualizar produtos | ✓ | ✗ |
| Desativar produtos | ✓ | ✗ |
| Consultar vendedores | ✓ | ✓ |
| Cadastrar vendedores | ✓ | ✗ |
| Atualizar vendedores | ✓ | ✗ |
| Desativar vendedores | ✓ | ✗ |
| Consultar vendas | ✓ | ✓ |
| Registrar vendas | ✓* | ✓ |
| Cancelar vendas | ✓ | Apenas as próprias |

\* O registro de vendas exige que o usuário esteja vinculado a um vendedor ativo.

As permissões por rota são configuradas no Spring Security e complementadas por verificações de regras de negócio na camada de serviços, como a restrição de cancelamento às vendas do próprio vendedor.

## Decisões de projeto

Algumas decisões foram tomadas considerando a consistência dos dados, a segurança e a preservação do histórico das operações.

### Soft delete

Clientes, produtos e vendedores não são removidos fisicamente do banco de dados. Em vez disso, recebem o status de inativo.

Essa abordagem preserva os relacionamentos e o histórico de vendas, evitando que a exclusão de um cadastro comprometa registros anteriores.

### Histórico de preços nas vendas

Cada item de venda armazena uma cópia do preço do produto no momento da operação (`precoUnitario`).

A venda é um registro histórico: alterações futuras no preço de um produto não modificam o valor de vendas já realizadas.

### Vendedor associado ao usuário autenticado

O vendedor responsável por uma venda é identificado a partir do usuário autenticado (o e-mail presente no token JWT) e do vínculo desse usuário com um vendedor no banco de dados.

Quem faz a requisição não pode escolher qual vendedor será associado à operação enviando um identificador no JSON.

### Controle de estoque e cancelamento

O estoque é atualizado durante a criação da venda, respeitando a quantidade disponível.

O cancelamento repõe automaticamente as quantidades dos produtos e altera o status da venda para `CANCELADA`. Uma venda já cancelada não pode ser cancelada novamente, evitando a reposição duplicada do estoque.

### Controle de concorrência no estoque

Duas vendas simultâneas do mesmo produto poderiam ler o mesmo estoque e ser aprovadas, vendendo mais unidades do que existem (problema conhecido como *lost update*).

Para evitar isso, a entidade `Produto` utiliza **lock otimista** com `@Version`. Ao salvar, o Hibernate verifica se a versão do registro ainda é a mesma que foi lida. Se outra operação alterou o produto nesse intervalo, a operação é desfeita e a API retorna `409 Conflict`, indicando que a requisição pode ser repetida.

O mesmo mecanismo impede que duas edições simultâneas de um produto sobrescrevam uma à outra.

### Verificação do estado atual do vendedor

A autorização não depende exclusivamente das informações presentes no token.

Durante as operações de venda, o usuário é recuperado do banco de dados e seu vínculo com um vendedor ativo é verificado. Assim, um vendedor desativado não consegue continuar registrando vendas apenas por possuir um token ainda válido.

### Tratamento de credenciais

As senhas são armazenadas com hash BCrypt.

O login retorna a mesma mensagem de erro para e-mail inexistente e senha incorreta, evitando fornecer informações que poderiam facilitar a enumeração de usuários cadastrados.

### Tratamento centralizado de exceções

A aplicação utiliza `@RestControllerAdvice` para centralizar o tratamento de exceções e padronizar as respostas de erro, com o código HTTP adequado para cada situação (400, 401, 403, 404, 409, 422).

As respostas incluem o código HTTP, a mensagem e o horário da ocorrência. Erros de validação também listam os campos que precisam ser corrigidos. Os erros de autenticação e autorização gerados pelo Spring Security seguem o mesmo formato.

### Transações nas operações de negócio

Operações que envolvem alterações relacionadas, como registrar ou cancelar uma venda, utilizam `@Transactional`.

Isso faz com que as alterações sejam tratadas como uma unidade de trabalho, evitando a persistência parcial de uma operação quando ocorre uma exceção.

## Estrutura do projeto

A aplicação segue uma organização em camadas, separando as responsabilidades:

```text
lojaAPI/
├── config/
│   ├── AdminInicial
│   ├── JwtFilter
│   ├── OpenApiConfig
│   └── SecurityConfig
│
├── controller/
│   ├── AuthController
│   ├── ClienteController
│   ├── ProdutoController
│   ├── VendaController
│   └── VendedorController
│
├── dto/
│   ├── ClienteDTO/
│   ├── ItemVenda/
│   ├── ProdutoDTO/
│   ├── Venda/
│   ├── Vendedor/
│   ├── erro/
│   └── login/
│
├── entities/
├── exceptions/
├── repository/
├── service/
└── util/
```

- **Controller:** recebe as requisições HTTP e encaminha as operações.
- **Service:** concentra as regras de negócio.
- **Repository:** realiza o acesso e a persistência dos dados.
- **Entities:** representam as entidades persistidas no banco.
- **DTOs:** controlam os dados recebidos e retornados pela API.
- **Config:** concentra as configurações de segurança, documentação e inicialização.
- **Exceptions:** reúne as exceções e o tratamento centralizado de erros.

## Testes

O projeto possui testes automatizados utilizando JUnit 5, Mockito e AssertJ. As regras de negócio são testadas de forma isolada, com os repositórios substituídos por mocks, sem necessidade de banco de dados.

Entre os cenários testados estão:

- Baixa e reposição de estoque, incluindo valores de fronteira.
- Validação de quantidade disponível.
- Criação de vendas e cálculo do valor total.
- Impedimento de vendas com estoque insuficiente.
- Bloqueio de operações realizadas por vendedores inativos.
- Restrição do cancelamento de vendas de outros vendedores.
- Prevenção de cancelamento duplicado.

Para executar os testes localmente:

```bash
./mvnw test
```

No Windows:

```powershell
.\mvnw.cmd test
```

## Limitações conhecidas

O projeto possui algumas limitações que podem ser tratadas em evoluções futuras:

- **Revogação de JWT:** tokens emitidos não possuem mecanismo de revogação individual. Um token comprometido continua válido até sua expiração, definida atualmente em uma hora. Esse risco é reduzido pela verificação do estado do vendedor no banco nas operações de venda.
- **Versionamento do banco:** a estrutura do banco é atualizada pelo Hibernate utilizando `ddl-auto=update`. Ainda não existe gerenciamento de migrações versionadas com ferramentas como Flyway.
- **Escalabilidade das consultas:** as listagens ainda não possuem paginação, o que pode se tornar um problema com o crescimento da quantidade de registros.
- **Conflitos de concorrência:** quando o lock otimista detecta um conflito, a API retorna `409` e a nova tentativa fica a cargo de quem consome a API. Ainda não existe repetição automática da operação.

## Objetivo

Projeto desenvolvido para praticar e consolidar conhecimentos em desenvolvimento backend com Java e Spring Boot, explorando autenticação, autorização, persistência relacional, regras de negócio, transações, concorrência e testes automatizados.

## Autor

**Gabriel Makiyama Nakashima**

- LinkedIn: [linkedin.com/in/gabriel-makiyama-nakashima](https://linkedin.com/in/gabriel-makiyama-nakashima)
- GitHub: [github.com/nakashima1231](https://github.com/nakashima1231)
