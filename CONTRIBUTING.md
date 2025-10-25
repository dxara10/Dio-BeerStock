# 🤝 Guia de Contribuição

Obrigado por considerar contribuir para o Beer Stock Management API! Este documento fornece diretrizes para contribuições.

## 📋 Código de Conduta

Este projeto adere ao código de conduta da comunidade. Ao participar, você deve manter um ambiente respeitoso e inclusivo.

## 🚀 Como Contribuir

### 1. Fork e Clone

```bash
# Fork o repositório no GitHub
# Clone seu fork
git clone https://github.com/seu-usuario/beerstock-dio.git
cd beerstock-dio

# Adicione o repositório original como upstream
git remote add upstream https://github.com/original-repo/beerstock-dio.git
```

### 2. Configuração do Ambiente

```bash
# Instale as dependências
mvn clean install

# Execute os testes
mvn test

# Execute a aplicação
mvn spring-boot:run
```

### 3. Criação de Branch

```bash
# Crie uma branch para sua feature/fix
git checkout -b feature/nome-da-feature
# ou
git checkout -b fix/nome-do-bug
```

### 4. Desenvolvimento

- Siga os padrões de código existentes
- Escreva testes para novas funcionalidades
- Mantenha a cobertura de testes alta
- Documente mudanças significativas

### 5. Commit

Use mensagens de commit claras e descritivas:

```bash
# Padrão de commit
git commit -m "tipo: descrição breve

Descrição mais detalhada se necessário

Closes #123"
```

#### Tipos de Commit

- `feat:` Nova funcionalidade
- `fix:` Correção de bug
- `docs:` Documentação
- `style:` Formatação, ponto e vírgula, etc
- `refactor:` Refatoração de código
- `test:` Adição ou correção de testes
- `chore:` Tarefas de build, configuração, etc

### 6. Pull Request

```bash
# Push da branch
git push origin feature/nome-da-feature

# Crie um Pull Request no GitHub
```

## 🧪 Padrões de Teste

### Estrutura de Testes

```java
@DisplayName("Descrição do que está sendo testado")
class BeerServiceTest {

    @Test
    @DisplayName("Deve criar cerveja quando dados válidos são fornecidos")
    void shouldCreateBeerWhenValidDataIsGiven() {
        // Given
        BeerDTO beerDTO = BeerDTOBuilder.builder().build().toBeerDTO();
        
        // When
        BeerDTO createdBeer = beerService.createBeer(beerDTO);
        
        // Then
        assertThat(createdBeer.getName()).isEqualTo(beerDTO.getName());
    }
}
```

### Cobertura de Testes

- Mantenha cobertura mínima de 80%
- Teste cenários de sucesso e falha
- Use mocks apropriadamente
- Teste validações e regras de negócio

## 📝 Padrões de Código

### Java

- Use Java 21+ features quando apropriado
- Siga convenções de nomenclatura Java
- Use Lombok para reduzir boilerplate
- Implemente validações com Bean Validation

### Spring Boot

- Use anotações apropriadas (@Service, @Repository, etc)
- Implemente tratamento de exceções
- Use injeção de dependência por construtor
- Configure profiles adequadamente

### API REST

- Siga padrões RESTful
- Use códigos de status HTTP apropriados
- Implemente paginação quando necessário
- Documente endpoints com OpenAPI

## 🔍 Revisão de Código

### Checklist do Revisor

- [ ] Código segue padrões estabelecidos
- [ ] Testes cobrem funcionalidade
- [ ] Documentação está atualizada
- [ ] Performance não foi degradada
- [ ] Segurança foi considerada
- [ ] Compatibilidade mantida

### Checklist do Autor

- [ ] Código foi testado localmente
- [ ] Testes passam
- [ ] Documentação atualizada
- [ ] Commits são claros
- [ ] Branch está atualizada

## 🐛 Reportando Bugs

### Template de Bug Report

```markdown
**Descrição do Bug**
Descrição clara e concisa do bug.

**Passos para Reproduzir**
1. Vá para '...'
2. Clique em '....'
3. Role para baixo até '....'
4. Veja o erro

**Comportamento Esperado**
Descrição do que deveria acontecer.

**Screenshots**
Se aplicável, adicione screenshots.

**Ambiente:**
- OS: [e.g. Ubuntu 20.04]
- Java: [e.g. 21]
- Spring Boot: [e.g. 3.2.1]
```

## 💡 Sugerindo Melhorias

### Template de Feature Request

```markdown
**Sua sugestão está relacionada a um problema?**
Descrição clara do problema.

**Descreva a solução que você gostaria**
Descrição clara da solução desejada.

**Descreva alternativas consideradas**
Outras soluções ou features consideradas.

**Contexto adicional**
Qualquer outro contexto sobre a feature.
```

## 📚 Recursos Úteis

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/)
- [Mockito Documentation](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html)
- [MapStruct Reference](https://mapstruct.org/documentation/stable/reference/html/)

## 🎯 Roadmap

### Próximas Features

- [ ] Autenticação e autorização
- [ ] Cache com Redis
- [ ] Métricas com Micrometer
- [ ] Deploy com Docker
- [ ] CI/CD com GitHub Actions

### Melhorias Técnicas

- [ ] Implementar arquitetura hexagonal
- [ ] Adicionar testes de contrato
- [ ] Implementar circuit breaker
- [ ] Adicionar observabilidade

---

**Obrigado por contribuir! 🍺**