# Sabidos² — Back-end

API REST do **Sabidos²** em **ASP.NET Core** com **SQL Server**, responsável por sincronização e validação de usuários (em conjunto com Firebase Auth), eventos e registros de sessões Pomodoro.

![Status](https://img.shields.io/badge/Status-Desenvolvimento%20Local-FFB020?style=for-the-badge)

## Tech Stack

![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)

## Endpoints de referência

- `POST /api/user/validate-login` — valida o usuário autenticado na base.
- `POST /api/user/sync` — sincroniza/cadastra dados do usuário.
- Rotas de **Eventos** e **Pomodoro** consumidas pelo front-end.

## Como rodar localmente

1. Configure a connection string do **SQL Server** e libere o **CORS** para a origem do front-end (ex.: `http://localhost:5173` e `https://sabidos-front-react.vercel.app`).
2. Restaure os pacotes e execute:

```bash
dotnet restore
dotnet run
```

## Front-end & Demo

- **Repositório:** [Sabidos-Front-React](https://github.com/victorflx7/Sabidos-Front-React)
- **Preview (Modo Demo):** https://sabidos-front-react.vercel.app
