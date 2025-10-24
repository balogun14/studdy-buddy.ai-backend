# Swagger API Documentation Guide

## 📚 Overview

Your StudyBuddy backend now includes **interactive Swagger/OpenAPI documentation** accessible at:

```
http://localhost:5000/api-docs
```

---

## 🎯 Features

### What You Get

✅ **Interactive API Testing** - Try endpoints directly in browser  
✅ **Auto-Generated Documentation** - Always in sync with code  
✅ **Request/Response Examples** - See exactly what to send/receive  
✅ **Authentication Support** - Test protected endpoints with JWT  
✅ **Schema Validation** - View all data models and types  
✅ **No Postman Needed** - Test everything in the browser  

---

## 🚀 Quick Start

### 1. Start the Server

```bash
pnpm dev
```

### 2. Open Swagger UI

Visit: **http://localhost:5000/api-docs**

You'll see a beautiful interactive API documentation interface!

---

## 🔐 Testing Protected Endpoints

Most endpoints require authentication. Here's how to test them:

### Step 1: Sign Up or Login

1. Expand **Authentication** section
2. Click on **POST /api/auth/signup** or **POST /api/auth/login**
3. Click **"Try it out"**
4. Fill in the request body:
   ```json
   {
     "email": "test@example.com",
     "password": "password123"
   }
   ```
5. Click **"Execute"**
6. Copy the `accessToken` from the response

### Step 2: Authorize

1. Click the **"Authorize"** button at the top (🔒 icon)
2. Enter: `Bearer YOUR_ACCESS_TOKEN`
3. Click **"Authorize"**
4. Click **"Close"**

### Step 3: Test Protected Endpoints

Now you can test any protected endpoint! They'll automatically include your token.

---

## 📖 Using the Documentation

### Testing an Endpoint

1. **Expand the endpoint** you want to test
2. Click **"Try it out"**
3. **Fill in parameters** (path, query, body)
4. Click **"Execute"**
5. **View the response** below

### Example: Create Study Plan

1. Authorize first (see above)
2. Go to **Study Plans** → **POST /api/study-plan**
3. Click **"Try it out"**
4. Fill in:
   - `topic`: "Python Programming"
   - `difficulty`: "beginner"
   - `duration`: 7
   - `materials`: Upload a PDF file
5. Click **"Execute"**
6. See the response with your new study plan ID!

---

## 🎨 Swagger UI Features

### Request Body

- **Schema Tab**: Shows the expected data structure
- **Example Value**: Click to auto-fill with example data
- **Edit**: Modify the JSON directly

### Responses

- **200/201**: Success responses with examples
- **400**: Validation errors
- **401**: Authentication errors
- **404**: Not found errors
- **500**: Server errors

### Models/Schemas

Scroll down to see all data models:
- `User`
- `StudyPlan`
- `Resource`
- `ChatMessage`
- `QuizQuestion`
- `Error`

---

## 🔧 Configuration

### Swagger is configured in:

**`src/config/swagger.ts`**
- OpenAPI 3.0 specification
- Server URLs
- Security schemes
- Component schemas
- Tags and descriptions

**`src/config/swagger.annotations.ts`**
- All endpoint documentation
- Request/response examples
- Parameter descriptions

**`src/app.ts`**
- Swagger UI middleware
- Custom styling
- Route mounting at `/api-docs`

---

## 📝 Adding Documentation for New Endpoints

When you add a new endpoint, document it in `swagger.annotations.ts`:

```typescript
/**
 * @swagger
 * /api/your-endpoint:
 *   post:
 *     tags: [YourTag]
 *     summary: Brief description
 *     description: Detailed description
 *     security:
 *       - bearerAuth: []
 *     requestBody:
 *       required: true
 *       content:
 *         application/json:
 *           schema:
 *             type: object
 *             properties:
 *               field:
 *                 type: string
 *     responses:
 *       200:
 *         description: Success
 */
```

---

## 🎯 Common Use Cases

### 1. Test Complete User Flow

```
1. POST /api/auth/signup → Get token
2. Authorize with token
3. GET /api/auth/google → Get OAuth URL
4. POST /api/study-plan → Create plan
5. GET /api/study-plan → View plans
6. POST /api/agent/chat → Chat with tutor
```

### 2. Debug API Issues

- See exact request format
- View response structure
- Check error messages
- Validate data types

### 3. Share with Frontend Team

- Send them the Swagger URL
- They can see all endpoints
- Auto-generate API clients
- No need for separate documentation

---

## 🌐 Production Deployment

### Update Server URLs

In `src/config/swagger.ts`:

```typescript
servers: [
  {
    url: 'http://localhost:5000',
    description: 'Development server',
  },
  {
    url: 'https://api.studybuddy.com',  // Update this
    description: 'Production server',
  },
],
```

### Security Considerations

- Consider adding authentication to `/api-docs` in production
- Or disable it entirely if not needed
- Keep sensitive information out of examples

---

## 📚 Resources

- **Swagger UI**: https://swagger.io/tools/swagger-ui/
- **OpenAPI Spec**: https://swagger.io/specification/
- **swagger-jsdoc**: https://github.com/Surnet/swagger-jsdoc

---

## 🎉 Benefits

### For Developers
- ✅ Test APIs without Postman
- ✅ See all endpoints in one place
- ✅ Understand request/response formats
- ✅ Debug issues faster

### For Teams
- ✅ Living documentation
- ✅ Always up-to-date
- ✅ Easy onboarding
- ✅ Clear API contracts

### For Frontend
- ✅ Generate TypeScript types
- ✅ Auto-generate API clients
- ✅ Understand data models
- ✅ Test integration

---

## 🚀 Next Steps

1. **Explore the docs**: Visit http://localhost:5000/api-docs
2. **Test endpoints**: Try the complete user flow
3. **Share with team**: Send them the Swagger URL
4. **Generate clients**: Use OpenAPI generators for frontend

---

**Happy API Testing! 🎊**
