# 🍺 Beer Stock Management API

[![Java](https://img.shields.io/badge/Java-21-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.1-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Maven](https://img.shields.io/badge/Maven-3.6.3+-blue.svg)](https://maven.apache.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **API REST para gerenciamento de estoques de cerveja com foco em testes unitários e práticas de TDD**

Este projeto foi desenvolvido como parte do curso **Digital Innovation Expert Class**, demonstrando as melhores práticas para desenvolvimento de testes unitários em APIs REST usando Spring Boot, JUnit 5 e Mockito.

## 📋 Índice

- [Sobre o Projeto](#-sobre-o-projeto)
- [Tecnologias](#-tecnologias)
- [Pré-requisitos](#-pré-requisitos)
- [Instalação](#-instalação)
- [Uso](#-uso)
- [API Endpoints](#-api-endpoints)
- [Testes](#-testes)
- [Documentação](#-documentação)
- [Arquitetura](#-arquitetura)
- [Contribuição](#-contribuição)
- [Changelog](#-changelog)

## 🎯 Sobre o Projeto

A **Beer Stock Management API** é uma aplicação REST desenvolvida para demonstrar:

- ✅ **Desenvolvimento orientado por testes (TDD)**
- ✅ **Testes unitários com JUnit 5 e Mockito**
- ✅ **Arquitetura em camadas (Controller, Service, Repository)**
- ✅ **Validação de dados com Bean Validation**
- ✅ **Documentação automática com OpenAPI 3**
- ✅ **Mapeamento de objetos com MapStruct**

### Funcionalidades

- 📦 **CRUD completo** de cervejas
- 📊 **Controle de estoque** com validações
- 🔍 **Busca por nome**
- ➕ **Incremento/Decremento** de quantidades
- 📚 **Documentação interativa** da API
- 🧪 **Cobertura completa de testes**

## 🚀 Tecnologias

### Core
- **Java 21** - Linguagem de programação
- **Spring Boot 3.2.1** - Framework principal
- **Spring Data JPA** - Persistência de dados
- **H2 Database** - Banco de dados em memória

### Testes
- **JUnit 5** - Framework de testes
- **Mockito** - Mock objects
- **Hamcrest** - Matchers para assertions
- **Spring Boot Test** - Testes de integração

### Documentação
- **SpringDoc OpenAPI 3** - Documentação da API
- **Swagger UI** - Interface interativa

### Utilitários
- **MapStruct 1.5.5** - Mapeamento de objetos
- **Lombok** - Redução de boilerplate
- **Bean Validation** - Validação de dados

## 📋 Pré-requisitos

Antes de executar o projeto, certifique-se de ter instalado:

- ☕ **Java 21** ou superior
- 📦 **Maven 3.6.3** ou superior
- 🔧 **IDE** (IntelliJ IDEA, Eclipse, VS Code)
- 🌐 **Git** para controle de versão

### Verificação da Instalação

```bash
# Verificar versão do Java
java -version

# Verificar versão do Maven
mvn -version
```

## 🛠️ Instalação

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/beerstock-dio.git
cd beerstock-dio
```

### 2. Compile o projeto

```bash
mvn clean compile
```

### 3. Execute os testes

```bash
mvn test
```

### 4. Execute a aplicação

```bash
mvn spring-boot:run
```

A aplicação estará disponível em: `http://localhost:8080`

## 💻 Uso

### Executar a Aplicação

```bash
# Desenvolvimento
mvn spring-boot:run

# Produção (JAR)
mvn clean package
java -jar target/beerstock-0.0.1-SNAPSHOT.jar
```

### Executar Testes

```bash
# Todos os testes
mvn clean test

# Testes específicos
mvn test -Dtest=BeerServiceTest

# Com relatório de cobertura
mvn clean test jacoco:report
```

## 🔗 API Endpoints

### Base URL
```
http://localhost:8080/api/v1/beers
```

### Endpoints Disponíveis

| Método | Endpoint | Descrição |
|--------|----------|----------|
| `GET` | `/` | Lista todas as cervejas |
| `GET` | `/{name}` | Busca cerveja por nome |
| `POST` | `/` | Cria nova cerveja |
| `DELETE` | `/{id}` | Remove cerveja por ID |
| `PATCH` | `/{id}/increment` | Incrementa estoque |

### Exemplos de Uso

#### Criar Cerveja
```bash
curl -X POST http://localhost:8080/api/v1/beers \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Brahma",
    "brand": "AmBev",
    "max": 50,
    "quantity": 10,
    "type": "LAGER"
  }'
```

#### Listar Cervejas
```bash
curl -X GET http://localhost:8080/api/v1/beers
```

#### Incrementar Estoque
```bash
curl -X PATCH http://localhost:8080/api/v1/beers/1/increment \
  -H "Content-Type: application/json" \
  -d '{"quantity": 5}'
```

## 🧪 Testes

### Estrutura de Testes

```
src/test/java/
├── controller/
│   └── BeerControllerTest.java     # Testes do controller
├── service/
│   └── BeerServiceTest.java        # Testes do service
├── builder/
│   └── BeerDTOBuilder.java         # Builder para testes
└── utils/
    └── JsonConvertionUtils.java    # Utilitários
```

### Cobertura de Testes

- ✅ **Controller Layer** - Testes de integração
- ✅ **Service Layer** - Testes unitários
- ✅ **Exception Handling** - Cenários de erro
- ✅ **Validation** - Validação de dados
- ✅ **Business Rules** - Regras de negócio

### Executar Testes por Categoria

```bash
# Testes unitários
mvn test -Dtest="*Test"

# Testes de integração
mvn test -Dtest="*IT"

# Testes com perfil específico
mvn test -Dspring.profiles.active=test
```

## 📚 Documentação

### Swagger UI
Acesse a documentação interativa da API:
```
http://localhost:8080/swagger-ui.html
```

### OpenAPI Specification
Especificação em formato JSON:
```
http://localhost:8080/v3/api-docs
```

### H2 Console
Console do banco de dados (desenvolvimento):
```
http://localhost:8080/h2-console
```
- **JDBC URL**: `jdbc:h2:mem:beerstock`
- **Username**: `sa`
- **Password**: *(vazio)*

## 🏗️ Arquitetura

### Estrutura do Projeto

```
src/main/java/
├── config/          # Configurações
├── controller/      # Camada de apresentação
├── dto/            # Objetos de transferência
├── entity/         # Entidades JPA
├── enums/          # Enumerações
├── exception/      # Exceções customizadas
├── mapper/         # Mapeadores MapStruct
├── repository/     # Camada de dados
└── service/        # Camada de negócio
```

### Padrões Utilizados

- **MVC** - Model-View-Controller
- **DTO** - Data Transfer Object
- **Repository** - Padrão de acesso a dados
- **Builder** - Construção de objetos
- **Exception Handler** - Tratamento global de exceções

## 🤝 Contribuição

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

### Padrões de Commit

- `feat:` Nova funcionalidade
- `fix:` Correção de bug
- `docs:` Documentação
- `test:` Testes
- `refactor:` Refatoração

## 📝 Changelog

### Versão 2.0.0 (2024-10-24)

#### ✨ Adicionado
- Migração para Java 21
- Atualização para Spring Boot 3.2.1
- Implementação do SpringDoc OpenAPI 3
- Suporte completo ao Jakarta EE
- MapStruct 1.5.5 com compatibilidade Java 21

#### 🔄 Alterado
- Migração de `javax.*` para `jakarta.*`
- Substituição do Springfox pelo SpringDoc
- Atualização de todas as dependências
- Melhoria na documentação da API

#### 🗑️ Removido
- Dependências do Springfox Swagger 2
- Suporte ao Java 14
- Dependências javax obsoletas

---

## 📚 Recursos Adicionais

### Ferramentas de Desenvolvimento
- [SDKMan!](https://sdkman.io/) - Gerenciamento de versões Java e Maven
- [IntelliJ IDEA](https://www.jetbrains.com/idea/download) - IDE recomendada
- [Postman Collection](./postman/Beer%20API.postman_collection.json) - Coleção de testes da API

### Documentação Técnica
- [Spring Boot](https://spring.io/projects/spring-boot) - Framework principal
- [JUnit 5](https://junit.org/junit5/docs/current/user-guide/) - Framework de testes
- [Mockito](https://site.mockito.org/) - Biblioteca de mocks
- [MapStruct](https://mapstruct.org/) - Mapeamento de objetos
- [SpringDoc](https://springdoc.org/) - Documentação OpenAPI

### Boas Práticas
- [Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) - Pirâmide de testes
- [REST API Design](https://restfulapi.net/) - Padrões REST
- [Spring Boot Testing](https://www.baeldung.com/spring-boot-testing) - Testes com Spring Boot
- [Clean Code](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882) - Código limpo

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 👨‍💻 Autor

**Digital Innovation One**
- Website: [dio.me](https://dio.me)
- LinkedIn: [@digitalinnovationone](https://linkedin.com/company/digitalinnovationone)

---

<div align="center">
  <p>⭐ Se este projeto te ajudou, considere dar uma estrela!</p>
  <p>🍺 Desenvolvido com ❤️ e muito ☕</p>
</div>



