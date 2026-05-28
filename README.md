# Azure Data Processor API - Project Guide

A .NET Web API that integrates with Azure Storage services (Blob, Queue, Table) to fetch and process data.

---

## Project Structure

```
AzureDataProcessor/
├── Controllers/           <-- API endpoints (handle HTTP requests)
│   ├── BlobController.cs
│   ├── QueueController.cs
│   ├── TableController.cs
│   └── DataProcessingController.cs
├── Services/              <-- Business logic (talk to Azure)
│   ├── IBlobStorageService.cs    (interface)
│   ├── BlobStorageService.cs     (implementation)
│   ├── IQueueService.cs          (interface)
│   ├── QueueService.cs           (implementation)
│   ├── ITableStorageService.cs   (interface)
│   ├── TableStorageService.cs    (implementation)
│   └── DataProcessingService.cs  (ties everything together)
├── Models/                <-- Data shapes used internally
│   ├── BlobFileInfo.cs
│   ├── QueueMessageInfo.cs
│   ├── DataRecord.cs
│   ├── ProcessingResult.cs
│   └── AzureStorageSettings.cs
├── DTOs/                  <-- Data shapes for API requests
│   └── CreateRecordDto.cs
├── Middleware/             <-- Code that runs on every request
│   └── ErrorHandlingMiddleware.cs
├── Program.cs             <-- App entry point and configuration
└── appsettings.json       <-- Configuration values
```

---

## C# Concepts Used (Masterclass Reference)

### 1. Dependency Injection (DI)
**Where:** `Program.cs` lines registering services, every Controller constructor

DI means the framework creates objects for you and passes them where needed. Instead of doing `new BlobStorageService()` yourself, you just ask for it in the constructor and .NET provides it.

```csharp
// Program.cs - Register: "when someone asks for IBlobStorageService, give them BlobStorageService"
builder.Services.AddScoped<IBlobStorageService, BlobStorageService>();

// Controller - Just ask for it in the constructor
public BlobController(IBlobStorageService blobService)
{
    _blobService = blobService; // .NET created this for you
}
```

### 2. Interfaces
**Where:** `Services/IBlobStorageService.cs`, `IQueueService.cs`, `ITableStorageService.cs`

An interface is a contract -- it says WHAT a class must do, not HOW. This lets you swap implementations (e.g., a fake one for testing) without changing the controllers.

### 3. Async/Await
**Where:** Every service method and controller action

Any time we talk to Azure (network call), we use `async/await` so the thread isn't blocked waiting. This keeps the API responsive under heavy load.

```csharp
// "await" pauses this method until Azure responds, but doesn't block the thread
var files = await _blobService.ListFilesAsync();
```

### 4. Generics
**Where:** `Models/ProcessingResult.cs`

`ProcessingResult<T>` works with any type. `T` is a placeholder that gets replaced when you use the class:
- `ProcessingResult<string>` = result carrying a string
- `ProcessingResult<Dictionary<string, object>>` = result carrying a dictionary

### 5. LINQ (Language Integrated Query)
**Where:** `Services/DataProcessingService.cs`

LINQ lets you query collections like you'd query a database:
```csharp
var pending = records.Where(r => !r.IsProcessed).ToList();  // filter
var avg = records.Average(r => r.Value);                      // average
var total = records.Sum(r => r.Value);                        // sum
```

### 6. Options Pattern
**Where:** `Models/AzureStorageSettings.cs`, `Program.cs`

Maps config from `appsettings.json` to a strongly-typed class. Services receive `IOptions<AzureStorageSettings>` and access values via `.Value`.

### 7. Middleware
**Where:** `Middleware/ErrorHandlingMiddleware.cs`

Code that runs on every HTTP request. Our `ErrorHandlingMiddleware` wraps everything in a try/catch so unhandled exceptions return clean JSON errors.

### 8. DTOs (Data Transfer Objects)
**Where:** `DTOs/CreateRecordDto.cs`

Separate classes for API input. Keeps internal models (`DataRecord`) hidden from external consumers. Only expose what the client needs.

### 9. Result Pattern
**Where:** `Models/ProcessingResult.cs`

Instead of throwing exceptions for expected failures, return a result object that says "success + data" or "failure + errors". Uses static factory methods for clean creation.

---

## Azure Services Explained

### Azure Blob Storage (BlobController)
Cloud file storage. Upload, download, list, and delete any file type. Like a network drive in the cloud.

| Endpoint | Method | What it does |
|---|---|---|
| `/api/blob/upload` | POST | Upload a file (use form-data) |
| `/api/blob/download/{fileName}` | GET | Download a file |
| `/api/blob` | GET | List all files |
| `/api/blob/{fileName}` | DELETE | Delete a file |

### Azure Queue Storage (QueueController)
Message queue for async communication. One part of your app sends a message, another part picks it up later.

| Endpoint | Method | What it does |
|---|---|---|
| `/api/queue/send` | POST | Send a message (JSON string in body) |
| `/api/queue/peek?count=5` | GET | View messages without removing |
| `/api/queue/receive?count=5` | GET | Read and remove messages |
| `/api/queue/length` | GET | Count messages in queue |
| `/api/queue/clear` | DELETE | Delete all messages |

### Azure Table Storage (TableController)
NoSQL key-value database. Each record has a PartitionKey (category) + RowKey (unique ID).

| Endpoint | Method | What it does |
|---|---|---|
| `/api/table` | POST | Create a record |
| `/api/table` | GET | Get all records |
| `/api/table/{partitionKey}/{rowKey}` | GET | Get one record |
| `/api/table/partition/{partitionKey}` | GET | Get records by category |
| `/api/table/{partitionKey}/{rowKey}` | PUT | Update a record |
| `/api/table/{partitionKey}/{rowKey}` | DELETE | Delete a record |

### Data Processing (DataProcessingController)
Ties Blob, Queue, and Table together. Processes unprocessed records and sends summaries to the queue.

| Endpoint | Method | What it does |
|---|---|---|
| `/api/dataprocessing/process` | POST | Process all pending records |
| `/api/dataprocessing/summary` | GET | Get stats (counts, averages) |

---

## How to Run

### Prerequisites
1. .NET 10 SDK (already installed)
2. Azurite (Azure Storage Emulator for local development)

### Install and Start Azurite
```bash
npm install -g azurite
azurite --silent
```

### Run the API
```bash
cd AzureDataProcessor
dotnet run
```

Then open the URL shown in the terminal (usually `https://localhost:5001` or `http://localhost:5000`). Swagger UI will load at the root, letting you test all endpoints from your browser.

---

## How the Request Flow Works

```
HTTP Request
    |
    v
ErrorHandlingMiddleware  (catches any crashes)
    |
    v
Controller               (picks the right action based on URL)
    |
    v
Service                  (talks to Azure via SDK)
    |
    v
Azure Storage            (cloud storage)
    |
    v
Response back to client
```

---

## Example Workflow

1. **Create some records** -- POST to `/api/table` with JSON:
   ```json
   { "partitionKey": "Sales", "category": "Revenue", "description": "Q1 Sales", "value": 50000 }
   ```

2. **View all records** -- GET `/api/table`

3. **Process pending records** -- POST `/api/dataprocessing/process`
   (marks all records as processed, sends summary to queue)

4. **Check the summary** -- GET `/api/dataprocessing/summary`

5. **Read queue messages** -- GET `/api/queue/receive`
   (see the processing summary message)

6. **Upload a file** -- POST `/api/blob/upload` with a file in form-data

---

## Key Takeaways

- **Separation of Concerns**: Controllers handle HTTP, Services handle business logic, Models hold data
- **Interface + DI**: Makes code testable and swappable
- **Async everywhere**: Network calls should never block threads
- **Options Pattern**: Type-safe configuration
- **Result Pattern**: Clean error handling without exceptions
- **Middleware**: Cross-cutting concerns (logging, error handling) in one place
# azure-data-processor
