# LogApi - .NET 8 Minimal API

API de Log com MySQL, pronta para deploy no Render.com.

## Endpoints

| Método | Rota | Descrição |
|--------|------|-----------|
| `GET` | `/` | Health check |
| `POST` | `/api/log` | Cadastrar novo log |
| `GET` | `/api/log` | Listar todos (paginado) |
| `GET` | `/api/log/{id}` | Buscar por ID |
| `GET` | `/api/log/filtro` | Buscar com filtros |
| `DELETE` | `/api/log/{id}` | Deletar log |

## Exemplos

### POST /api/log
```json
{
  "dataOcorrido": "15/05/2026 23:00:00",
  "idGenus": "12345",
  "logDescricao": "Erro ao processar",
  "messagem": "Detalhe da mensagem",
  "metodo": "ProcessarDados",
  "exception": "NullReferenceException..."
}
```

### GET /api/log?page=1&pageSize=20

### GET /api/log/filtro?idGenus=12345&metodo=Processar&page=1&pageSize=50

## Deploy no Render.com

1. Suba o código para um repositório Git (GitHub/GitLab)
2. No Render.com, crie um **New Web Service**
3. Conecte ao repositório
4. Selecione **Docker** como runtime
5. Em **Environment Variables**, adicione:
   - `CONNECTION_STRING` = `Server=mysql.superapp.kinghost.net;Database=superapp;User=superapp;Password=SUA_SENHA;Port=3306;CharSet=utf8mb4;`
6. Clique em **Create Web Service**

## Rodar Localmente

```bash
# Edite appsettings.json com a senha correta
dotnet run
```

A API rodará em `http://localhost:5000` (ou a porta configurada).
