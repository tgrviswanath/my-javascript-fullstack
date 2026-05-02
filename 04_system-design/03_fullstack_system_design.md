# Fullstack System Design — JavaScript/Node.js

## Designing a Fullstack Application Architecture

```
Client (React/Angular)
        ↓ HTTPS
CDN (CloudFront/Cloudflare)
        ↓
Load Balancer (nginx/ALB)
        ↓
API Gateway / BFF (Backend for Frontend)
        ↓
Microservices (Node.js)
  ├── Auth Service
  ├── User Service
  ├── Product Service
  └── Order Service
        ↓
Data Layer
  ├── PostgreSQL (relational data)
  ├── Redis (cache + sessions)
  ├── Elasticsearch (search)
  └── S3 (file storage)
```

---

## Backend for Frontend (BFF) Pattern

```javascript
// BFF aggregates multiple microservice calls into one response
// Reduces round trips from client

// Without BFF: client makes 4 separate API calls
// GET /users/123
// GET /orders?userId=123
// GET /recommendations?userId=123
// GET /notifications?userId=123

// With BFF: single call returns everything needed for dashboard
app.get('/api/dashboard/:userId', async (req, res) => {
  const { userId } = req.params;

  // Parallel calls to microservices
  const [user, orders, recommendations, notifications] = await Promise.all([
    userService.getUser(userId),
    orderService.getRecentOrders(userId, { limit: 5 }),
    recommendationService.getRecommendations(userId, { limit: 10 }),
    notificationService.getUnread(userId),
  ]);

  // Shape response for this specific frontend view
  res.json({
    user: { id: user.id, name: user.name, avatar: user.avatar },
    recentOrders: orders.map(o => ({ id: o.id, total: o.total, status: o.status })),
    recommendations: recommendations.slice(0, 6),
    unreadCount: notifications.length,
  });
});
```

---

## Real-Time Features with WebSockets

```javascript
// Node.js WebSocket server with Socket.IO
const { Server } = require('socket.io');
const redis = require('ioredis');

const io = new Server(httpServer, {
  cors: { origin: process.env.CLIENT_URL },
  adapter: require('socket.io-redis')({
    // Redis adapter for horizontal scaling
    // Multiple Node.js instances share socket state
    pubClient: new redis(process.env.REDIS_URL),
    subClient: new redis(process.env.REDIS_URL),
  }),
});

// Namespace for chat
const chat = io.of('/chat');

chat.use(authMiddleware);  // Authenticate WebSocket connections

chat.on('connection', (socket) => {
  const userId = socket.user.id;

  // Join user's personal room
  socket.join(`user:${userId}`);

  socket.on('join_room', (roomId) => {
    socket.join(`room:${roomId}`);
    socket.to(`room:${roomId}`).emit('user_joined', { userId });
  });

  socket.on('send_message', async ({ roomId, text }) => {
    const message = await saveMessage({ userId, roomId, text });

    // Broadcast to all in room
    chat.to(`room:${roomId}`).emit('new_message', message);
  });

  socket.on('disconnect', () => {
    chat.to(`user:${userId}`).emit('user_offline', { userId });
  });
});

// Send notification to specific user from anywhere in the app
function notifyUser(userId, event, data) {
  io.of('/chat').to(`user:${userId}`).emit(event, data);
}
```

---

## API Design Best Practices

```javascript
// RESTful API with proper versioning, pagination, error handling

// Versioning
app.use('/api/v1', v1Router);
app.use('/api/v2', v2Router);

// Pagination
app.get('/api/v1/products', async (req, res) => {
  const page = parseInt(req.query.page) || 1;
  const limit = Math.min(parseInt(req.query.limit) || 20, 100);
  const offset = (page - 1) * limit;

  const [products, total] = await Promise.all([
    Product.findAll({ limit, offset, order: [['createdAt', 'DESC']] }),
    Product.count(),
  ]);

  res.json({
    data: products,
    pagination: {
      page,
      limit,
      total,
      pages: Math.ceil(total / limit),
      hasNext: page * limit < total,
      hasPrev: page > 1,
    },
  });
});

// Consistent error responses
class AppError extends Error {
  constructor(message, statusCode, code) {
    super(message);
    this.statusCode = statusCode;
    this.code = code;
  }
}

app.use((err, req, res, next) => {
  const statusCode = err.statusCode || 500;
  res.status(statusCode).json({
    error: {
      code: err.code || 'INTERNAL_ERROR',
      message: err.message,
      requestId: req.id,
      ...(process.env.NODE_ENV === 'development' && { stack: err.stack }),
    },
  });
});
```

---

## Caching Strategy for Node.js

```javascript
const redis = require('ioredis');
const cache = new redis(process.env.REDIS_URL);

// Cache decorator
function cached(ttl = 300) {
  return function(target, key, descriptor) {
    const original = descriptor.value;
    descriptor.value = async function(...args) {
      const cacheKey = `${key}:${JSON.stringify(args)}`;
      const cached = await cache.get(cacheKey);
      if (cached) return JSON.parse(cached);

      const result = await original.apply(this, args);
      await cache.setex(cacheKey, ttl, JSON.stringify(result));
      return result;
    };
    return descriptor;
  };
}

// Cache-aside with stale-while-revalidate
async function getProductWithSWR(productId) {
  const cacheKey = `product:${productId}`;
  const cached = await cache.get(cacheKey);

  if (cached) {
    const data = JSON.parse(cached);
    // If data is stale (> 4 min), refresh in background
    if (Date.now() - data.cachedAt > 240_000) {
      refreshProductCache(productId).catch(console.error);
    }
    return data.product;
  }

  const product = await Product.findByPk(productId);
  await cache.setex(cacheKey, 300, JSON.stringify({
    product,
    cachedAt: Date.now(),
  }));
  return product;
}
```

---

## Frontend Architecture Patterns

```javascript
// State management with Redux Toolkit
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';

export const fetchProducts = createAsyncThunk(
  'products/fetchAll',
  async ({ page, filters }, { rejectWithValue }) => {
    try {
      const response = await api.get('/products', { params: { page, ...filters } });
      return response.data;
    } catch (err) {
      return rejectWithValue(err.response.data);
    }
  }
);

const productsSlice = createSlice({
  name: 'products',
  initialState: { items: [], loading: false, error: null, pagination: null },
  reducers: {
    clearProducts: (state) => { state.items = []; },
  },
  extraReducers: (builder) => {
    builder
      .addCase(fetchProducts.pending, (state) => { state.loading = true; })
      .addCase(fetchProducts.fulfilled, (state, action) => {
        state.loading = false;
        state.items = action.payload.data;
        state.pagination = action.payload.pagination;
      })
      .addCase(fetchProducts.rejected, (state, action) => {
        state.loading = false;
        state.error = action.payload;
      });
  },
});

// React Query for server state (simpler alternative)
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

function useProducts(page, filters) {
  return useQuery({
    queryKey: ['products', page, filters],
    queryFn: () => api.get('/products', { params: { page, ...filters } }),
    staleTime: 5 * 60 * 1000,  // 5 minutes
    keepPreviousData: true,     // Smooth pagination
  });
}
```

---

## Interview Q&A

### Q1: How do you handle authentication in a fullstack JS app?
**JWT approach**: Login → server issues JWT (access token 15min + refresh token 7days) → client stores in httpOnly cookie (not localStorage — XSS safe) → send with every request → server validates signature. Refresh token rotation: each use issues a new refresh token and invalidates the old one.

### Q2: How do you prevent N+1 queries in a Node.js/GraphQL API?
Use **DataLoader**: batches and caches DB calls within a single request. Instead of 1 query per user in a list of 100 users, DataLoader collects all user IDs and makes 1 query: `SELECT * FROM users WHERE id IN (1,2,3...100)`. Essential for GraphQL resolvers.

### Q3: How do you scale a Node.js application?
1. **Cluster mode**: `cluster` module or PM2 — use all CPU cores (Node.js is single-threaded)
2. **Horizontal scaling**: Multiple Node.js instances behind nginx/load balancer
3. **Stateless design**: Store sessions in Redis, not in-memory
4. **Async everything**: Never block the event loop with sync operations
5. **Worker threads**: For CPU-intensive tasks (image processing, crypto)
6. **Caching**: Redis for hot data, CDN for static assets
