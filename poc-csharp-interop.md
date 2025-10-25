# Proof of Concept: C# + Node.js Socket.IO Interop

## Quick Test (30 minutes)

### 1. Create minimal C# API
```bash
dotnet new web -n TestInterop
cd TestInterop
dotnet add package StackExchange.Redis
```

### 2. C# publishes to Redis
```csharp
// Program.cs
var redis = ConnectionMultiplexer.Connect("localhost:6379");

app.MapPost("/test/publish", async (string message) => {
    await redis.GetSubscriber().PublishAsync("test-channel", message);
    return Results.Ok();
});
```

### 3. Node.js Socket.IO subscribes and broadcasts
```typescript
// test-socket.ts
import { Server } from 'socket.io';
import Redis from 'ioredis';

const io = new Server(3006);
const subscriber = new Redis();

subscriber.subscribe('test-channel');
subscriber.on('message', (channel, message) => {
    io.emit('update', { message });
});

io.listen(3006);
```

### 4. Test client connects to Socket.IO
```bash
# Terminal 1: Run Node.js Socket.IO
node test-socket.ts

# Terminal 2: Run C# API
dotnet run

# Terminal 3: Send message via C#
curl -X POST http://localhost:5000/test/publish?message=Hello

# Socket.IO clients receive "Hello" instantly
```

✅ **If this works, the entire architecture is proven viable.**

## Estimated Cost

- **Node.js Socket.IO service**: ~50MB RAM, 1% CPU (idle)
- **C# API service**: ~200MB RAM, varies by load
- **Redis overhead**: Negligible (you already use it)

Total added infrastructure cost: **~$5/month** for small Socket.IO instance.
