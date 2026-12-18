# Integration Services Project1: configuração inicial de um projeto ETL com SSIS

Exercício dos meus estudos na **faculdade Infnet**: a preparação de um projeto **SQL Server Integration Services (SSIS)** para processos de ETL sobre o banco de exemplo **AdventureWorks**, da Microsoft.

## Para que serve

Antes de extrair, transformar e carregar dados, um projeto SSIS precisa saber onde estão os dados e como se conectar a eles. Este repositório registra essa primeira etapa:

- criação da solução e do projeto SSIS no Visual Studio;
- configuração das conexões com o banco AdventureWorks;
- versionamento do projeto com Git.

> **Escopo atual:** o pacote `Package.dtsx` contém somente os gerenciadores de conexão. Ele ainda não tem tarefas de *Control Flow* nem de *Data Flow*, portanto executá-lo não move nem altera dados.
>
> **Quer ver um ETL completo?** Conheça o [Data Warehouse e BI de vendas Adventure Works](https://github.com/moraescodecase/ETL_AdventureWorks_DW), com pacotes SSIS, cubo SSAS e dashboard SSRS.

```mermaid
flowchart LR
    P[Package.dtsx] -->|OLE DB| A[(AdventureWorks<br/>localhost)]
    P -->|ADO.NET| A
```

## Conexões configuradas

| Gerenciador de conexão | Provedor | Servidor / banco | Autenticação |
|---|---|---|---|
| `localhost.AdventureWorks` | OLE DB (SQL Server Native Client 11) | `localhost` / `AdventureWorks` | Windows integrada |
| `localhost.AdventureWorks1` | ADO.NET (SqlClient) | `localhost` / `AdventureWorks` | Windows integrada |

Com a autenticação integrada do Windows, nenhum usuário ou senha do banco fica nas conexões.

## Estrutura do repositório

| Arquivo | Conteúdo |
|---|---|
| `Integration Services Project1.sln` | Solução do Visual Studio |
| `Integration Services Project1.dtproj` | Definição do projeto SSIS |
| `Package.dtsx` | Pacote SSIS com as conexões |
| `Project.params` | Parâmetros do projeto (nenhum definido) |
| `Integration Services Project1.database` | Arquivo de metadados do projeto |

## Como abrir

**Pré-requisitos**

- Visual Studio com a extensão *SQL Server Integration Services Projects*
- SQL Server local com o banco de exemplo [AdventureWorks](https://learn.microsoft.com/sql/samples/adventureworks-install-configure)
- SQL Server Native Client 11, usado pela conexão OLE DB

**Passos**

1. Clone o repositório.
2. Abra `Integration Services Project1.sln` no Visual Studio.
3. Abra `Package.dtsx` e ajuste as conexões se o seu servidor não for `localhost`.

O projeto usa o nível de proteção `EncryptSensitiveWithUserKey`. Em outra máquina, o Visual Studio pode avisar que não conseguiu descriptografar dados sensíveis.

## Tecnologias

SQL Server Integration Services (SSIS), SQL Server, Visual Studio e Git.

## Autor

João Paulo Moraes, [@moraescodecase](https://github.com/moraescodecase)
