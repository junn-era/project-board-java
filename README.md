# 📋 Board - Sistema de Gerenciamento de Tarefas

Um sistema robusto e completo de gerenciamento de tarefas desenvolvido em **Spring Boot** com arquitetura em camadas, persistência em **MySQL** e interface CLI intuitiva.

## 🎯 Visão Geral

O **Board** é uma aplicação que permite criar e gerenciar workflows personalizados através de boards customizáveis. Cada board é composto por colunas que representam diferentes estágios de um processo de trabalho, e cards que representam tarefas a serem executadas.

## ✨ Funcionalidades Principais

### 1. **Gerenciamento de Boards**
- ✅ Criar novos boards com estrutura pré-configurada
- ✅ Selecionar boards existentes
- ✅ Excluir boards
- ✅ Visualizar estrutura e cards do board

### 2. **Gerenciamento de Cards (Tarefas)**
- ✅ Criar cards com título e descrição
- ✅ Mover cards entre colunas seguindo a ordem do workflow
- ✅ Cancelar cards (movê-los direto para coluna de cancelamento)
- ✅ Bloquear/Desbloquear cards com justificativas
- ✅ Rastrear histórico de movimento entre colunas

### 3. **System de Bloqueios**
- ✅ Bloquear cards com motivo
- ✅ Desbloquear cards com justificativa
- ✅ Cards bloqueados não podem ser movidos
- ✅ Rastreamento completo de tempo bloqueado

### 4. **Relatórios e Estatísticas**
- ✅ Relatório de tarefas com histórico de movimento
- ✅ Relatório de bloqueios com duração
- ✅ Estatísticas do board (distribuição, tempo médio por coluna)

## 📐 Arquitetura da Solução

### Estrutura de Colunas

Todo board contém exatamente as seguintes colunas (obrigatórias):

| Posição | Coluna | Tipo | Descrição |
|---------|--------|------|-----------|
| 1ª | A Fazer | INITIAL | Coluna inicial onde novos cards são criados |
| 2ª | Em Andamento | PENDING | Coluna intermediária de processamento |
| 3ª | Em Revisão | PENDING | Segunda coluna intermediária |
| 4ª | Concluído | FINAL | Coluna de conclusão (penúltima) |
| 5ª | Cancelado | CANCELED | Coluna de cancelamento (última) |

**Observações importantes:**
- Um board deve ter obrigatoriamente **1 coluna INITIAL** (primeira)
- Um board deve ter obrigatoriamente **1 coluna FINAL** (penúltima)
- Um board deve ter obrigatoriamente **1 coluna CANCELED** (última)
- Colunas PENDING podem ser múltiplas e intermediárias

### Fluxo de Movimento de Cards

```
A Fazer → Em Andamento → Em Revisão → Concluído (final)
                ↓                         ↓
                └─────→ Cancelado ←──────┘
```

**Regras de Movimento:**
1. Cards se movem sequencialmente através das colunas
2. Não é permitido pular colunas
3. Cards podem ser cancelados de qualquer coluna (exceto a final)
4. Cards bloqueados não podem ser movidos
5. Ao atingir a coluna final, o card não pode ser movido

### Modelo de Dados

```
Board
├── Column (múltiplas)
│   └── Card (múltiplos)
│       ├── CardBlockage (histórico de bloqueios)
│       └── CardColumnHistory (histórico de movimento)
```

## 🚀 Como Iniciar

### Pré-requisitos

- **Java 17** ou superior
- **MySQL 8.0** ou superior
- **Gradle 8.0** ou superior (ou use `./gradlew`)

### 1. Configurar o Banco de Dados

```bash
# Criar banco de dados MySQL
mysql -u root -p
CREATE DATABASE board_db;
CREATE USER 'root'@'localhost' IDENTIFIED BY 'root';
GRANT ALL PRIVILEGES ON board_db.* TO 'root'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### 2. Configurar a Aplicação

Edite o arquivo `src/main/resources/application.properties`:

```properties
# MySQL Database Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/board_db
spring.datasource.username=root
spring.datasource.password=root
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# JPA/Hibernate Configuration
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
```

### 3. Compilar o Projeto

```bash
# Windows
gradlew build

# Linux/Mac
./gradlew build
```

### 4. Executar a Aplicação

```bash
# Windows
gradlew bootRun

# Linux/Mac
./gradlew bootRun
```

## 📖 Guia de Uso

### Menu Principal

Ao iniciar a aplicação, você verá:

```
========================================
   GERENCIADOR DE BOARDS DE TAREFAS
========================================
1. Criar novo board
2. Selecionar board
3. Excluir board
4. Sair
========================================
```

### Criar um Novo Board

1. Selecione a opção **1** no menu principal
2. Digite um nome único para o board
3. O board será criado com as 5 colunas padrão
4. Você será levado automaticamente para o menu do board

### Selecionar um Board

1. Selecione a opção **2** no menu principal
2. A aplicação listará todos os boards disponíveis
3. Escolha o número correspondente ao board desejado
4. Você terá acesso ao menu de gerenciamento do board

### Menu do Board

```
========================================
   MENU DO BOARD
========================================
1. Criar novo card
2. Mover card para próxima coluna
3. Cancelar card
4. Bloquear card
5. Desbloquear card
6. Visualizar board
7. Gerar relatório de tarefas
8. Gerar relatório de bloqueios
9. Gerar estatísticas
10. Sair do board
========================================
```

### Operações Disponíveis

#### 1. Criar Novo Card
- Digite um título para o card
- Digite uma descrição (opcional)
- O card será criado na coluna "A Fazer"

#### 2. Mover Card para Próxima Coluna
- Selecione o card a ser movido
- O card será movido para a próxima coluna sequencial
- Se o card estiver bloqueado, a operação será recusada

#### 3. Cancelar Card
- Selecione o card a ser cancelado
- Confirme a operação
- O card será movido para a coluna "Cancelado"
- Pode ser feito de qualquer coluna (exceto a final)

#### 4. Bloquear Card
- Selecione o card a ser bloqueado
- Digite o motivo do bloqueio
- O card será bloqueado e não poderá ser movido

#### 5. Desbloquear Card
- Selecione o card a ser desbloqueado
- Digite o motivo do desbloqueio
- O card será liberado para movimento

#### 6. Visualizar Board
- Veja todos os cards organizados por coluna
- Interface visual em formato de colunas

#### 7. Gerar Relatório de Tarefas
- Relatório completo de todos os cards
- Inclui tempo em cada coluna
- Histórico de movimento

#### 8. Gerar Relatório de Bloqueios
- Listar todos os cards com bloqueios
- Mostrar razões de bloqueio/desbloqueio
- Exibir duração do bloqueio

#### 9. Gerar Estatísticas
- Distribuição de cards por coluna
- Contagem de cards bloqueados
- Tempo médio por coluna

## 🗄️ Estrutura do Banco de Dados

### Tabelas Principais

#### `boards`
```sql
- id (PK)
- name (UNIQUE)
- created_at
```

#### `columns`
```sql
- id (PK)
- name
- type (INITIAL, PENDING, FINAL, CANCELED)
- position
- board_id (FK)
```

#### `cards`
```sql
- id (PK)
- title
- description
- created_at
- blocked
- column_id (FK)
```

#### `card_blockages`
```sql
- id (PK)
- card_id (FK)
- blockage_reason
- blocked_at
- unlocked_at
- unlock_reason
```

#### `card_column_history`
```sql
- id (PK)
- card_id (FK)
- column_id (FK)
- entered_at
- left_at
```

## 📁 Estrutura do Projeto

```
src/main/java/br/com/dio/
├── model/
│   ├── Board.java          # Entidade de Board
│   ├── Column.java         # Entidade de Coluna
│   ├── Card.java           # Entidade de Card
│   ├── CardBlockage.java   # Histórico de bloqueios
│   ├── CardColumnHistory.java # Histórico de movimento
│   └── ColumnType.java     # Enum de tipos de coluna
├── repository/
│   ├── BoardRepository.java
│   ├── CardRepository.java
│   ├── CardBlockageRepository.java
│   └── CardColumnHistoryRepository.java
├── service/
│   ├── BoardService.java   # Lógica de boards
│   ├── CardService.java    # Lógica de cards
│   ├── ColumnService.java  # Lógica de colunas
│   └── ReportService.java  # Geração de relatórios
├── ui/
│   ├── MenuDisplay.java    # Componente de menu CLI
│   ├── BoardFormatter.java # Formatação visual do board
│   └── CliRunner.java      # Orquestrador da aplicação
└── BoardApplication.java   # Classe principal
```

## 🔒 Regras de Negócio Implementadas

### Requisitos Obrigatórios
✅ Menu com opções: Criar board, Selecionar board, Excluir board, Sair  
✅ Persistência em MySQL  
✅ Estrutura obrigatória de colunas (INITIAL, PENDING, FINAL, CANCELED)  
✅ Movimento sequencial de cards  
✅ Sistema de bloqueio/desbloqueio  
✅ Menu de manipulação completo  

### Requisitos Opcionais
✅ Rastreamento de data/hora de entrada e saída de colunas  
✅ Relatório de tempo em cada coluna  
✅ Relatório de bloqueios com duração e justificativas  
✅ Estatísticas do board  

## 🚨 Tratamento de Erros

A aplicação valida todos os cenários:

- ❌ Tentar mover um card bloqueado
- ❌ Tentar mover um card que já está na coluna final
- ❌ Tentar cancelar um card na coluna final
- ❌ Tentar desbloquear um card que não está bloqueado
- ❌ Tentar criar um board com nome duplicado
- ❌ Excluir board inexistente

## 💡 Exemplos de Uso

### Exemplo 1: Workflow Simples

```
1. Criar board "Projeto XYZ"
2. Criar card "Implementar login"
3. Selecionar board
4. Mover card progressivamente através das colunas
5. Visualizar board para acompanhar progresso
```

### Exemplo 2: Gerenciamento com Bloqueios

```
1. Selecionar board
2. Criar card "Implementar API"
3. Bloquear card com motivo "Aguardando especificações"
4. Desbloquear com motivo "Especificações recebidas"
5. Mover card normalmente
```

### Exemplo 3: Geração de Relatórios

```
1. Selecionar board
2. Criar vários cards e movê-los
3. Opção 7 - Gerar relatório de tarefas
4. Opção 9 - Gerar estatísticas
5. Opção 8 - Gerar relatório de bloqueios
```

## 🛠️ Tecnologias Utilizadas

- **Spring Boot 4.1.0** - Framework principal
- **Spring Data JPA** - ORM e persistência
- **MySQL 8.0.33** - Banco de dados
- **Lombok 1.18.34** - Redução de boilerplate
- **Liquibase 4.29.1** - Versionamento de schema
- **Java 17** - Linguagem de programação

## 📝 Notas de Desenvolvimento

### Boas Práticas Implementadas

1. **Camadas bem definidas**: Model, Repository, Service, UI
2. **Transações ACID**: Uso de @Transactional para operações críticas
3. **Validações de negócio**: Regras aplicadas na camada de serviço
4. **Separação de responsabilidades**: Cada classe tem um propósito
5. **Exception handling**: Tratamento adequado de erros
6. **Nomenclatura clara**: Nomes descritivos em português e inglês

### Extensibilidade

O projeto foi desenvolvido com foco em extensibilidade:
- Fácil adicionar novos tipos de coluna
- Simples implementar novas funcionalidades de cards
- Relatórios podem ser customizados

## 🐛 Possibilidades de Melhorias Futuras

- [ ] API REST para acesso remoto
- [ ] Interface web (Spring Boot + Thymeleaf/Vue.js)
- [ ] Exportação de relatórios em PDF/Excel
- [ ] Sistema de permissões e usuários
- [ ] Notificações em tempo real
- [ ] Integração com calendário
- [ ] Dashboard com gráficos
- [ ] Mobile app (Flutter/React Native)

## 📞 Suporte

Para dúvidas ou sugestões sobre o projeto, consulte a documentação do Spring Boot e Hibernate.

---

**Desenvolvido como projeto educacional para Bootcamp AlmaViva**

**Versão**: 1.0.0  
**Última atualização**: 2026-07-18

