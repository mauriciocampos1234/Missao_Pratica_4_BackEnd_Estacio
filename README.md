### `Missao_Pratica_4_BackEnd_Estacio`

```md
# CadastroServer — operações de estoque por TCP

## Visão geral

Aplicação Java cliente-servidor para consulta de produtos e registro de entradas e saídas de estoque. O servidor aceita conexões TCP, autentica usuários, processa comandos por conexão e persiste produtos e movimentações usando JPA/EclipseLink sobre SQL Server. O repositório reúne projetos NetBeans/Ant para servidor e clientes, além de relatório de procedimentos.

## Arquitetura

```text
Cliente (CLI ou cliente V2 com janela de mensagens)
        │ TCP / socket, porta 4321
        ▼
CadastroServer ── cria uma CadastroThreadV2 por conexão
        │ autenticação, comandos e regras de movimentação
        ▼
Controllers JPA ── EntityManager / transações locais
        ▼
Entidades Pessoa, PF/PJ, Produto, Usuário, Compra e Venda
        │
        ▼
SQL Server (unidade CadastroServerPU / EclipseLink)
O domínio distingue pessoa física de pessoa jurídica: a entrada de estoque é modelada como Compra associada a uma pessoa jurídica, enquanto a saída é uma Venda associada a uma pessoa física. Ambas registram produto, quantidade, preço unitário, data e usuário responsável. Produto mantém quantidade disponível e preço de venda; os controllers concentram consultas e operações JPA.

Fluxo de comunicação e negócio
A implementação V2 (CadastroThreadV2) valida login e senha consultando UsuarioJpaController. Depois, aceita os comandos L (listar produtos), E (entrada), S (saída) e X (encerrar). Para entrada/saída, o protocolo transmite identificadores de pessoa e produto, quantidade e preço unitário. O servidor verifica existência dos registros e, para saída, disponibilidade de estoque; atualiza o saldo e cria a movimentação correspondente. Os produtos retornados em listagem são copiados para objetos simples antes da serialização da resposta.

O protocolo V2 usa ObjectInputStream/ObjectOutputStream, combinando strings, valores primitivos e objetos serializados. O projeto também conserva uma implementação anterior (CadastroThread) baseada em linhas de texto, voltada principalmente a autenticação e listagem. Os clientes devem ser pareados com a versão de servidor compatível com seu protocolo.

Tecnologias e organização
Java, ServerSocket/Socket, threads por cliente e streams de objetos.
Swing no cliente V2 para exibição assíncrona de mensagens; os comandos ainda são fornecidos pelo console.
JPA 2.2 com EclipseLink, controllers com EntityManager e unidade RESOURCE_LOCAL.
SQL Server via driver JDBC Microsoft; metadados em src/META-INF/persistence.xml.
Projetos NetBeans/Ant em CadastroServer/CadastroServer, CadastroServer/CadastroClient e CadastroServer/CadastroClientV2.
Relatório PDF na raiz para documentar os procedimentos.
Considerações de escopo
A solução é um protótipo acadêmico de comunicação em rede e persistência, não uma API REST. A configuração de conexão estática no descritor JPA deve ser externalizada em um ambiente real. O fluxo de estoque e a criação do lançamento ocorrem em etapas distintas; portanto, o conjunto da operação não está demonstrado como uma única transação de negócio atômica. O protocolo usa serialização Java diretamente sobre TCP e precisa de controles adicionais de segurança, compatibilidade, concorrência e ciclo de vida dos recursos JPA antes de uma adoção empresarial.
