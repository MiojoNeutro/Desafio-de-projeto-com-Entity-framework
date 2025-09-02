# 🚀 Desafio DIO - API de Gerenciamento de Tarefas com .NET e Entity Framework

Projeto desenvolvido como parte do **Desafio de Projeto** da [Digital Innovation One](https://www.dio.me/), no módulo de **.NET + Entity Framework**.  
O objetivo é consolidar os conhecimentos criando uma API completa para gerenciamento de tarefas.

---

## 📌 Objetivo do Desafio
A proposta consiste em implementar uma aplicação **ASP.NET Core Web API** que permita organizar tarefas do dia a dia.  
O sistema deve ser capaz de:

- Cadastrar tarefas
- Listar todas as tarefas
- Buscar tarefas por filtros (Id, Título, Data e Status)
- Atualizar uma tarefa existente
- Remover tarefas

Ou seja, precisamos implementar um **CRUD completo** utilizando **Entity Framework Core** para persistência em banco de dados.

---

## 🛠️ Estrutura da Solução
A solução foi organizada da seguinte forma:

- **Models**
  - `Tarefa.cs` → Representa a entidade de tarefas
  - `EnumStatusTarefa.cs` → Define os possíveis status da tarefa (`Pendente`, `Finalizado`)

- **Context**
  - `OrganizadorContext.cs` → Responsável pela comunicação com o banco de dados via EF Core

- **Controllers**
  - `TarefaController.cs` → Contém todos os endpoints de CRUD e filtros de pesquisa

- **Configuração**
  - `Program.cs` → Setup da aplicação, Swagger e conexão com banco de dados
  - `appsettings.json` → String de conexão e configurações adicionais

---

## 🗄️ Banco de Dados
Para este projeto utilizamos o **SQL Server LocalDB** como exemplo, mas a string de conexão pode ser adaptada conforme necessário.

Exemplo de configuração em `appsettings.json`:

```json
"ConnectionStrings": {
  "ConexaoPadrao": "Server=(localdb)\\MSSQLLocalDB;Database=OrganizadorDB;Trusted_Connection=True;TrustServerCertificate=True;"
}
💡 Dica: Se quiser usar MySQL, basta trocar o provider no Program.cs e instalar o pacote adequado (ex.: Pomelo.EntityFrameworkCore.MySql).

🔗 Endpoints Disponíveis
A API expõe os seguintes endpoints (disponíveis via Swagger):

Verbo	Endpoint	Parâmetro	Body
GET	/Tarefa/{id}	id	N/A
GET	/Tarefa/ObterTodos	N/A	N/A
GET	/Tarefa/ObterPorTitulo	titulo	N/A
GET	/Tarefa/ObterPorData	data	N/A
GET	/Tarefa/ObterPorStatus	status	N/A
POST	/Tarefa	N/A	Schema Tarefa
PUT	/Tarefa/{id}	id	Schema Tarefa
DELETE	/Tarefa/{id}	id	N/A

📄 Modelo de Tarefa (JSON)
Esse é o schema utilizado para cadastrar ou atualizar tarefas:

json
Copiar código
{
  "id": 0,
  "titulo": "Estudar C#",
  "descricao": "Assistir aulas e praticar exercícios",
  "data": "2025-09-02T14:00:00",
  "status": "Pendente"
}
▶️ Como Executar o Projeto
Clone este repositório

bash
Copiar código
git clone https://github.com/seu-repositorio/trilha-net-api-desafio.git
Acesse a pasta do projeto

bash
Copiar código
cd trilha-net-api-desafio
Instale as dependências

bash
Copiar código
dotnet restore
Crie o banco de dados

bash
Copiar código
dotnet ef migrations add CriarTabelaTarefas
dotnet ef database update
Rode a aplicação

bash
Copiar código
dotnet run
Acesse o Swagger para testar a API
👉 https://localhost:5001/swagger

📚 O que foi praticado
Estruturação de projeto Web API no .NET

Uso do Entity Framework Core como ORM

Configuração de DbContext e DbSet

Criação de migrations e atualização de banco

Implementação de CRUD completo

Testes via Swagger

🏆 Conclusão
Este desafio foi uma excelente oportunidade para praticar:

Persistência de dados com Entity Framework

Desenvolvimento de APIs RESTful no .NET

Boas práticas de organização de projeto

Com isso, temos um sistema simples mas funcional de gerenciamento de tarefas, pronto para ser expandido com autenticação, relacionamentos entre entidades e outras features.
