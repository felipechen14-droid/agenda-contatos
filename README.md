# Agenda de Contatos
**Versão desta entrega: v10.0.0 — Integração JDBC e MySQL**

Aplicação desenvolvida em **Java** para gerenciamento de contatos, construída de forma incremental como parte das atividades da disciplina de **Programação Orientada a Objetos (POO)**.

O projeto acompanha a evolução dos conceitos de programação, desde variáveis e estruturas de dados até orientação a objetos, padrões DAO e MVC, persistência em banco de dados e interfaces gráficas.


## Objetivo

Desenvolver uma aplicação que permita cadastrar, listar, pesquisar, atualizar e excluir contatos, aplicando progressivamente os conceitos estudados na disciplina.

## Funcionalidades

- Adicionar contatos ao banco de dados.
- Listar contatos cadastrados.
- Pesquisar contatos por **ID** ou **nome**, incluindo correspondências parciais.
- Atualizar contatos localizados por ID ou nome, identificando o registro pelo ID.
- Excluir contatos localizados por ID ou nome, com confirmação e identificação pelo ID.
- Manter os contatos armazenados no MySQL após o encerramento da aplicação.
- Verificar a existência do banco `dbAgenda` e da tabela `tbContato` e solicitar autorização para criá-los quando necessário.
- Apresentar informações sobre o sistema.

Cada contato possui os atributos **ID**, **nome**, **celular** e **e-mail**. O ID é gerado automaticamente pelo banco de dados.

## Tecnologias utilizadas

- **Java** e Programação Orientada a Objetos.
- **Collections Framework** (`List` e `ArrayList`).
- **JDBC (Java Database Connectivity)** e **MySQL Connector/J**.
- **MySQL** e comandos SQL (`CREATE`, `INSERT`, `SELECT`, `UPDATE` e `DELETE`).
- **Padrão DAO** (Data Access Object).
- **Padrão MVC** (Model-View-Controller).
- **Tratamento de exceções** e gerenciamento de recursos com `try-with-resources`.
- **Eclipse IDE**, **Git** e **GitHub**.

A aplicação continua utilizando uma **interface textual no terminal**. A interface gráfica com Swing está planejada para a V11.0.0.

## Estrutura do projeto

```text
AgendaContatos/
├── src/
│   └── br/
│       └── edu/
│           ├── principal/
│           │   └── Principal.java
│           ├── modelo/
│           │   └── Contato.java
│           ├── visao/
│           │   └── AgendaView.java
│           ├── controle/
│           │   └── AgendaController.java
│           ├── dao/
│           │   └── ContatoDAO.java
│           └── conexao/
│               ├── Conexao.java
│               └── InicializadorBanco.java
└── README.md
```

Durante o desenvolvimento, também podem existir classes auxiliares de teste no pacote `br.edu.principal`. Elas não fazem parte do fluxo principal da aplicação.

O arquivo `contatos.txt`, utilizado nas versões anteriores, deixa de ser o mecanismo de persistência. Os dados passam a ser armazenados no MySQL.

## Organização das classes

| Classe | Responsabilidade |
| --- | --- |
| `Principal` | Inicializar a aplicação, preparar as dependências e iniciar a View. |
| `Contato` | Representar os dados de um contato (Model). |
| `AgendaView` | Apresentar o menu, receber informações e exibir resultados (View). |
| `AgendaController` | Coordenar as operações de cadastro, consulta, atualização e exclusão (Controller). |
| `ContatoDAO` | Executar as operações SQL e converter registros em objetos `Contato` (DAO). |
| `Conexao` | Disponibilizar conexões JDBC com o servidor e com `dbAgenda`. |
| `InicializadorBanco` | Verificar a existência do banco e da tabela e realizar sua criação quando autorizada. |

### Fluxo de execução

```text
Principal
   ├── Conexao + InicializadorBanco
   │      └── MySQL: verificação de dbAgenda e tbContato
   └── AgendaView (menu)
          ↕
      AgendaController
          ↕
       ContatoDAO
          ↕
     MySQL / dbAgenda / tbContato
```

A View concentra a interação com o usuário, o Controller coordena as operações e o DAO concentra o acesso aos dados. Essa separação permite alterar a tecnologia de persistência sem transferir comandos SQL para a interface.

## V10.0.0 — JDBC e MySQL

Nesta versão, substituímos a persistência em arquivos TXT pelo banco de dados relacional **MySQL**, utilizando **JDBC**. Mantivemos a arquitetura MVC consolidada na V5.1.0 e adaptamos a camada DAO para executar operações SQL.

### Principais alterações

- Configuração do driver **MySQL Connector/J** no projeto Java.
- Criação da classe `Conexao` para centralizar o acesso ao MySQL.
- Criação da classe `InicializadorBanco` para verificar o banco e a tabela.
- Solicitação de autorização ao usuário antes de criar estruturas ausentes.
- Criação do banco `dbAgenda` e da tabela `tbContato` quando necessário e autorizado.
- Substituição dos métodos de persistência em arquivos por operações JDBC no `ContatoDAO`.
- Implementação do CRUD com `PreparedStatement`, `ResultSet` e `try-with-resources`.
- Integração do DAO com `AgendaController`, `AgendaView` e `Principal`.
- Inclusão do identificador `id` na classe `Contato`.
- Pesquisa por **ID** e por **nome**, com suporte a correspondências parciais usando `LIKE`.
- Seleção do contato pelo ID nas operações de atualização e exclusão, inclusive após uma busca por nome.
- Remoção da necessidade de salvar os contatos ao sair: cada operação passa a persistir os dados diretamente no MySQL.

### Estrutura do banco de dados

**Banco:** `dbAgenda`  
**Tabela:** `tbContato`

| Coluna | Tipo | Descrição |
| --- | --- | --- |
| `id` | `INT AUTO_INCREMENT PRIMARY KEY` | Identificador único do contato. |
| `nome` | `VARCHAR(100) NOT NULL` | Nome do contato. |
| `cel` | `VARCHAR(20)` | Número de celular. |
| `email` | `VARCHAR(100)` | Endereço de e-mail. |

Exemplo da definição da tabela:

```sql
CREATE TABLE tbContato (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    cel VARCHAR(20),
    email VARCHAR(100)
);
```

O atributo Java `celular` corresponde à coluna `cel` no banco de dados.

### Pesquisa por ID e nome

A aplicação oferece duas formas de localizar contatos:

1. **Por ID:** retorna o contato correspondente à chave primária.
2. **Por nome:** permite localizar vários contatos utilizando uma pesquisa parcial.

Exemplos:

```sql
SELECT id, nome, cel, email
FROM tbContato
WHERE id = ?;
```

```sql
SELECT id, nome, cel, email
FROM tbContato
WHERE nome LIKE ?
ORDER BY nome, id;
```

Na busca por nome, o parâmetro pode ser informado como `%Maria%`, permitindo encontrar nomes que contenham `Maria`. A correspondência entre maiúsculas e minúsculas depende da configuração do MySQL.

Como nomes podem se repetir, **a atualização e a exclusão são executadas pelo ID do registro selecionado**. Assim, evitamos modificar ou remover o contato errado.

### Persistência dos dados

Nas versões anteriores, os contatos eram mantidos em memória e gravados no arquivo `contatos.txt` ao encerrar a aplicação.

Na V10.0.0, cada operação de inclusão, atualização ou exclusão é executada diretamente no MySQL. A listagem e a pesquisa consultam os registros armazenados no banco. Por isso, **não é necessário salvar os contatos novamente ao sair**.

## Reorganização do cronograma didático

Após a V5.1.0, revisamos a sequência de ensino para **antecipar os conceitos de herança, polimorfismo, classes abstratas e interfaces**, antes da introdução de JDBC e MySQL.

Esses conteúdos foram estudados em atividades e implementações didáticas específicas, associadas às versões **V6.0.0, V7.0.0, V8.0.0 e V9.0.0**. Como o objetivo dessas etapas era compreender os conceitos de orientação a objetos, **suas implementações não foram incorporadas ao código principal da Agenda de Contatos**.

Por esse motivo, **o projeto principal evoluiu diretamente da V5.1.0 para a V10.0.0**. Não se trata de ausência desses conteúdos na disciplina: eles foram trabalhados separadamente, sem necessidade de alterar a implementação final da Agenda nem criar versões intermediárias integradas ao repositório principal.

Essa organização preserva a continuidade do projeto e permite retomar a evolução prática com JDBC e MySQL após o estudo dos principais conceitos de POO.

## Cronograma geral revisado — Agenda de Contatos

| Versão | Objetivo | Principais características |
| --- | --- | --- |
| V0.0.0 | Variáveis simples | Cadastro de um único contato utilizando variáveis. |
| V0.1.0 | Arrays | Armazenamento de múltiplos contatos em arrays de tamanho fixo. |
| V0.2.0 | ArrayList | Introdução às listas dinâmicas com `List` e `ArrayList`. |
| V0.3.0 | Melhorias nas listas | Aprimoramento da manipulação, busca e remoção de contatos. |
| V1.0.0 | Modularização | Organização do programa em funções e métodos. |
| V1.1.0 | Organização das funções | Separação das funcionalidades em arquivos/classes auxiliares. |
| V2.0.0 | Persistência em arquivos | Introdução à leitura e escrita de dados em arquivos. |
| V2.1.0 | CRUD com persistência | Integração das operações da agenda com arquivos. |
| V3.0.0 | Classes e objetos | Criação da classe `Contato` e instanciação de objetos. |
| V3.1.0 | Coleções de objetos | Utilização de `ArrayList<Contato>`. |
| V3.2.0 | CRUD OO | Adaptação das operações para trabalhar com objetos. |
| V3.3.0 | Persistência de objetos | Integração dos objetos com a persistência em arquivos. |
| V3.4.0 | Encapsulamento | Construtores, modificadores de acesso, getters, setters e `toString()`. |
| V4.0.0 | Introdução ao DAO | Separação da lógica de persistência das regras da aplicação. |
| V4.1.0 | DAO orientado a objetos | Aprimoramento da organização e das responsabilidades das classes. |
| V5.0.0 | Introdução ao MVC | Separação da aplicação em Model, View e Controller. |
| V5.1.0 | MVC completo | Refinamento da comunicação entre as camadas. |
| V6.0.0 | Herança | Introdução à reutilização e especialização de classes com `extends` e `super`. |
| V7.0.0 | Polimorfismo | Sobrescrita de métodos e implementação de comportamentos polimórficos. |
| V8.0.0 | Classes abstratas | Introdução à abstração com classes e métodos abstratos. |
| V9.0.0 | Interfaces | Definição de contratos utilizando `interface` e `implements`. |
| V10.0.0 | JDBC e MySQL | Substituição da persistência em arquivos pelo banco de dados relacional, incluindo verificação e criação autorizada do banco e da tabela. |
| V11.0.0 | Interface gráfica Swing | Criação da interface gráfica da Agenda de Contatos. |
| V12.0.0 | Swing + MySQL | Integração da interface gráfica com o banco de dados. |
| V13.0.0 | Refinamento | Revisão da arquitetura, organização e qualidade do código. |
| V14.0.0 | Empacotamento | Geração e distribuição da aplicação final. |

> **Observação:** o cronograma apresenta a sequência didática completa. As versões V6.0.0 a V9.0.0 correspondem a estudos de conceitos realizados separadamente, não a atualizações integradas ao código principal da Agenda.

## Histórico de evolução do projeto principal

| Versão | Descrição |
| --- | --- |
| V0.0.0 | Introdução às variáveis e cadastro de um contato. |
| V0.1.0 | Utilização de arrays para armazenar contatos. |
| V0.2.0 | Introdução a `List` e `ArrayList`. |
| V0.3.0 | Melhorias na manipulação, busca e remoção de contatos. |
| V1.0.0 | Modularização das funcionalidades em métodos. |
| V1.1.0 | Organização dos métodos em classes auxiliares. |
| V1.1.1 | Correção do funcionamento da opção de saída. |
| V2.0.0 | Introdução à manipulação de arquivos. |
| V2.1.0 | Integração do CRUD à persistência em arquivo TXT. |
| V3.0.0 | Introdução aos conceitos de classe e objeto. |
| V3.1.0 | Utilização de `ArrayList<Contato>`. |
| V3.2.0 | CRUD utilizando objetos. |
| V3.3.0 | Persistência de objetos em arquivos. |
| V3.4.0 | Encapsulamento e aprimoramento da classe `Contato`. |
| V4.0.0 | Introdução ao padrão DAO e organização em pacotes. |
| V4.1.0 | DAO orientado a objetos, com construtor e métodos de instância. |
| V5.0.0 | Introdução ao padrão MVC e separação entre Model, View e Controller. |
| V5.1.0 | Consolidação do MVC, centralização das interações na View e simplificação da classe `Principal`. |
| **V10.0.0** | **Integração JDBC/MySQL, substituição da persistência em arquivos e localização por ID ou nome.** |

As versões V6.0.0 a V9.0.0 aparecem no **cronograma didático**, mas não no histórico de atualizações integradas ao projeto principal, pelos motivos apresentados anteriormente.

## Conceitos trabalhados na V10.0.0

- Banco de dados relacional, tabelas e chave primária.
- SQL e operações CRUD.
- JDBC e driver MySQL Connector/J.
- `Connection`, `DriverManager`, `PreparedStatement` e `ResultSet`.
- Consultas parametrizadas e pesquisa com `LIKE`.
- Gerenciamento de conexões e recursos com `try-with-resources`.
- Tratamento de `SQLException`.
- Separação de responsabilidades e arquitetura MVC.
- Padrão DAO aplicado à persistência relacional.
- Associação entre objetos e injeção de dependências.
- Identificação de registros por chave primária.
- Refatoração e substituição de tecnologia de persistência.
- Testes funcionais e de persistência.

## Requisitos e configuração

Para executar a aplicação, precisamos de:

1. **Java JDK** compatível com a versão configurada no projeto (utilizamos Java 21).
2. **Eclipse IDE** com suporte a projetos Java.
3. **MySQL Server** instalado e em execução.
4. **MySQL Connector/J** adicionado manualmente ao *Build Path* do projeto.
5. Credenciais de acesso ao MySQL configuradas na classe `Conexao`.

O projeto utiliza Java tradicional, **sem Maven**. Portanto, o arquivo JAR do Connector/J deve estar disponível nas bibliotecas do projeto.

As credenciais e configurações locais de conexão devem ser ajustadas no ambiente de execução. Não devemos publicar senhas reais no repositório.

## Execução

1. Iniciar o servidor MySQL.
2. Abrir o projeto no Eclipse.
3. Conferir a configuração do MySQL Connector/J no *Build Path*.
4. Verificar as configurações de conexão na classe `Conexao`.
5. Localizar a classe `Principal`, no pacote `br.edu.principal`.
6. Executar o método `main()`.
7. Autorizar, se necessário, a criação do banco `dbAgenda` e da tabela `tbContato`.
8. Utilizar o menu apresentado no terminal.

Para conferir os registros no MySQL Workbench:

```sql
USE dbAgenda;

SELECT id, nome, cel, email
FROM tbContato
ORDER BY id;
```

## Validação

O roteiro de testes da V10.0.0 contempla:

- Inicialização com banco e tabela existentes ou ausentes.
- Autorização e recusa de criação de estruturas.
- Cadastro e listagem de contatos.
- Pesquisa por ID e por nome, incluindo contatos homônimos.
- Atualização e exclusão do registro selecionado pelo ID.
- Cancelamento de exclusão e tratamento de entradas inválidas.
- Falhas de conexão e tratamento de exceções SQL.
- Persistência dos contatos após encerrar e reiniciar a aplicação.

Os testes devem ser executados no ambiente configurado antes de considerar a versão validada e pronta para publicação.

## Próxima versão

**V11.0.0 — Interface gráfica com Java Swing**

Na próxima versão, vamos substituir a interação textual no terminal por uma **interface gráfica desenvolvida com Java Swing**.

Vamos aproveitar a organização MVC e a camada DAO já implementadas, concentrando as mudanças na apresentação e na interação com o usuário. A integração da interface gráfica com o MySQL será consolidada na **V12.0.0 — Swing + MySQL**.
