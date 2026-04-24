# Development Setup Guide

## 🖥️ Local Development Environment Setup

### Prerequisites

1. **Visual Studio 2022** or **Visual Studio Code**
2. **.NET 8 SDK** - Download from [dotnet.microsoft.com](https://dotnet.microsoft.com/download/dotnet/8.0)
3. **SQL Server 2019/2022** or **SQL Server Express**
4. **SQL Server Management Studio (SSMS)**
5. **Git** - For version control
6. **Node.js 18+** - For Angular frontend
7. **Angular CLI** - `npm install -g @angular/cli`

---

## 🛠️ Backend Setup

### 1. Clone Repository

```bash
git clone https://github.com/lillykrish93-web/SMSoftware.git
cd SMSoftware
```

### 2. Restore NuGet Packages

```bash
dotnet restore
```

### 3. Setup Local Database

**Option A: Using SQL Server Management Studio**

```sql
-- 1. Open SSMS
-- 2. Connect to local SQL Server (Server: localhost or .\SQLEXPRESS)
-- 3. Open database/schema.sql
-- 4. Execute the entire script
-- 5. Verify database 'SMSoftware' is created
```

**Option B: Using PowerShell**

```powershell
# Connect to SQL Server and create database
$sqlConnection = New-Object System.Data.SqlClient.SqlConnection
$sqlConnection.ConnectionString = "Server=localhost;Initial Catalog=master;Integrated Security=true;"
$sqlConnection.Open()

$sqlCommand = $sqlConnection.CreateCommand()
$sqlCommand.CommandText = Get-Content .\database\schema.sql
$sqlCommand.ExecuteNonQuery()

$sqlConnection.Close()
```

### 4. Configure Application Settings

Edit `src/SMSoftware.API/appsettings.Development.json`:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "Microsoft": "Information"
    }
  },
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=SMSoftware;Integrated Security=true;TrustServerCertificate=true;"
  },
  "JwtSettings": {
    "SecretKey": "development-secret-key-change-in-production-min-64-chars-here",
    "Issuer": "SMEnterprises",
    "Audience": "SMSoftwareUsers",
    "ExpirationMinutes": 60
  },
  "SmtpSettings": {
    "Host": "smtp.gmail.com",
    "Port": 587,
    "Username": "your-email@gmail.com",
    "Password": "your-app-password",
    "FromEmail": "noreply@smenterprise.com",
    "FromName": "SM Enterprises"
  }
}
```

### 5. Run Database Migrations (if using EF Core migrations)

```bash
cd src/SMSoftware.API

# Add migration (if schema changed)
dotnet ef migrations add InitialCreate --project ../SMSoftware.Infrastructure --startup-project .

# Apply migrations
dotnet ef database update
```

### 6. Start Backend API

```bash
cd src/SMSoftware.API
dotnet run
```

API will be available at: `https://localhost:5001`

---

## 🎨 Frontend Setup

### 1. Navigate to Frontend Directory

```bash
cd frontend/smsoftware-ui
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment

Edit `src/environments/environment.ts`:

```typescript
export const environment = {
  production: false,
  apiUrl: 'https://localhost:5001/api',
  tokenKey: 'auth_token'
};
```

### 4. Start Angular Development Server

```bash
ng serve
```

Frontend will be available at: `http://localhost:4200`

### 5. Build for Production

```bash
ng build --configuration production
```

Output will be in `dist/smsoftware-ui/`

---

## 📦 Project Structure

```
SMSoftware/
├── src/
│   ├── SMSoftware.API/
│   │   ├── Controllers/
│   │   ├── Middleware/
│   │   ├── appsettings.json
│   │   ├── Program.cs
│   │   └── ...
│   │
│   ├── SMSoftware.Application/
│   │   ├── Dtos/
│   │   ├── Services/
│   │   ├── Validators/
│   │   ├── Exceptions/
│   │   └── ...
│   │
│   ├── SMSoftware.Domain/
│   │   ├── Entities/
│   │   ├── Common/
│   │   └── ...
│   │
│   ├── SMSoftware.Infrastructure/
│   │   ├── Persistence/
│   │   ├── Security/
│   │   ├── Email/
│   │   └── ...
│   │
│   └── SMSoftware.BackgroundWorker/
│       ├── Workers/
│       ├── Program.cs
│       └── ...
│
├── frontend/
│   └── smsoftware-ui/
│       ├── src/
│       ├── angular.json
│       ├── package.json
│       └── ...
│
├── database/
│   └── schema.sql
│
├── docs/
│   ├── API_DOCUMENTATION.md
│   ├── DEPLOYMENT_GUIDE.md
│   └── DATABASE_DESIGN.md
│
└── README.md
```

---

## 🧪 Running Tests

### Backend Tests

```bash
# Run all tests
dotnet test

# Run with coverage
dotnet test /p:CollectCoverage=true

# Run specific test project
dotnet test SMSoftware.API.Tests
```

### Frontend Tests

```bash
# Run all tests
ng test

# Run with coverage
ng test --code-coverage

# Run in headless mode (CI/CD)
ng test --watch=false --browsers=ChromeHeadless
```

---

## 📝 Code Style & Conventions

### C# Naming Conventions

```csharp
// Classes and interfaces: PascalCase
public class ClientService { }
public interface IClientService { }

// Methods: PascalCase
public async Task<ClientResponse> GetClientAsync(long id) { }

// Properties: PascalCase
public string ClientName { get; set; }

// Local variables: camelCase
var clientId = 1;

// Constants: UPPER_CASE
private const int MAX_PAGE_SIZE = 100;

// Private fields: _camelCase
private readonly ILogger<ClientService> _logger;
```

### TypeScript Naming Conventions

```typescript
// Classes and interfaces: PascalCase
export class ClientService { }
export interface IClient { }

// Methods: camelCase
public getClient(id: number): Observable<Client> { }

// Properties: camelCase
public clientName: string;

// Constants: UPPER_CASE
private const MAX_PAGE_SIZE = 100;
```

### Folder Organization

```
Services/
├── Auth/
│   ├── AuthenticationService.cs
│   └── JwtTokenService.cs
├── Installation/
│   ├── InstallationService.cs
│   └── AMCContractService.cs
└── ...

Dtos/
├── Auth/
│   ├── LoginRequest.cs
│   └── LoginResponse.cs
├── Client/
│   ├── ClientRequest.cs
│   └── ClientResponse.cs
└── ...
```

---

## 🔍 Debugging

### Backend Debugging

**Visual Studio:**
1. Set breakpoints in your code
2. Press F5 or Debug → Start Debugging
3. Use Debug → Windows → various options for debugging info

**VS Code:**
1. Install C# extension
2. Create `.vscode/launch.json`:
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": ".NET Core Attach",
      "type": "coreclr",
      "request": "attach",
      "processId": "${command:pickProcess}"
    }
  ]
}
```

### Frontend Debugging

**VS Code Debugger for Chrome:**
1. Install "Debugger for Chrome" extension
2. Create `.vscode/launch.json`:
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Chrome",
      "type": "chrome",
      "request": "launch",
      "url": "http://localhost:4200",
      "webRoot": "${workspaceRoot}"
    }
  ]
}
```

**Browser DevTools:**
1. Press F12 in Chrome/Firefox
2. Go to Sources tab
3. Set breakpoints and debug

---

## 📊 Database Queries for Development

```sql
-- Reset database (WARNING: Deletes all data)
-- Back up before running!
USE master;
ALTER DATABASE SMSoftware SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
DROP DATABASE SMSoftware;

-- Then re-run schema.sql

-- Check table records
SELECT 'Clients' as [Table], COUNT(*) as [Count] FROM dbo.Clients
UNION ALL
SELECT 'Locations', COUNT(*) FROM dbo.Locations
UNION ALL
SELECT 'Users', COUNT(*) FROM dbo.Users
UNION ALL
SELECT 'Installations', COUNT(*) FROM dbo.Installations;

-- View recent logs
SELECT TOP 20 * FROM dbo.AuditLogs ORDER BY ChangeDate DESC;

-- Check notification logs
SELECT TOP 20 * FROM dbo.NotificationLogs ORDER BY SentDate DESC;

-- View AMC expiry status
SELECT 
    a.Id,
    i.AssetId,
    a.ExpiryDate,
    DATEDIFF(DAY, GETUTCDATE(), a.ExpiryDate) AS DaysUntilExpiry
FROM dbo.AMCContracts a
INNER JOIN dbo.Installations i ON a.InstallationId = i.Id
WHERE a.IsDeleted = 0
ORDER BY a.ExpiryDate;
```

---

## 🔐 Security Checklist for Development

- [ ] Never commit `appsettings.json` with real credentials
- [ ] Use `.gitignore` to exclude sensitive files
- [ ] Store secrets in `appsettings.Development.json` (local only)
- [ ] Use User Secrets for local development: `dotnet user-secrets set "key" "value"`
- [ ] Rotate JWT secret key
- [ ] Change default passwords before deployment
- [ ] Use HTTPS even in development
- [ ] Enable CORS only for development domains

---

## 🐛 Common Issues & Solutions

### Issue: "Connection string not configured"
**Solution:**
```bash
# Verify appsettings.json exists and has ConnectionStrings
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;Database=SMSoftware;Integrated Security=true;"
```

### Issue: "Database not found"
**Solution:**
```sql
-- Check if database exists
SELECT name FROM sys.databases WHERE name = 'SMSoftware';

-- If not, run schema.sql again
```

### Issue: Angular app not connecting to API
**Solution:**
1. Verify API is running on `https://localhost:5001`
2. Check `environment.ts` has correct API URL
3. Check browser console for CORS errors
4. Verify JWT token is being sent correctly

### Issue: Port 5001 already in use
**Solution:**
```bash
# Find process using port
netstat -ano | findstr :5001

# Kill process (replace PID)
taskkill /PID <PID> /F

# Or use different port
dotnet run --urls https://localhost:5002
```

---

## 📚 Useful Resources

- [.NET 8 Documentation](https://learn.microsoft.com/en-us/dotnet/)
- [Entity Framework Core](https://learn.microsoft.com/en-us/ef/core/)
- [Angular Documentation](https://angular.io/docs)
- [SQL Server Documentation](https://learn.microsoft.com/en-us/sql/sql-server/)
- [Clean Architecture Pattern](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)

---

**Last Updated**: 2026-04-24
