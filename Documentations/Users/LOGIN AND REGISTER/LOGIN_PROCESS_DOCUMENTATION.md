# Login Process - Complete Technical Documentation

## **Overview**
The login system supports **two authentication methods**:
1. **Password Login**: Traditional email/phone + password authentication
2. **OTP Login**: Passwordless authentication using One-Time Password

Both methods require **Turnstile CAPTCHA verification** for security. The system supports login with either email or phone number as the identifier.

---

## **Login Methods**

### **Method 1: Password Login**
- User enters email/phone and password
- Turnstile verification required
- Instant authentication if credentials are valid

### **Method 2: OTP Login (Passwordless)**
- **Step 1**: User enters email/phone, receives OTP
- **Step 2**: User enters OTP to authenticate
- Turnstile verification required for OTP request
- No password needed

---

## **METHOD 1: Password Login**

### **Frontend Flow**

#### **Component**: `Login.jsx` → Password form
#### **Function**: `onSubmit(data)`
#### **User Actions**:
1. Toggle to "Password" mode
2. Complete Turnstile CAPTCHA
3. Enter email OR phone number
4. Enter password
5. Click "Sign in"

#### **Client-Side Validation**:
- **Identifier**: Must be valid email OR 10-digit phone number
  - Email regex: `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`
  - Phone regex: `/^[0-9]{10}$/`
- **Password**: Minimum 6 characters (client-side, backend may enforce 8)
- **Turnstile**: Must be completed before submission

---

### **API Request**

```http
POST /api/users/login
Content-Type: application/json
```

#### **Request Payload (Email Login)**:
```json
{
  "email": "user@example.com",
  "password": "mypassword123",
  "turnstileToken": "0.AQAAAAAAAAABC..."
}
```

#### **Request Payload (Phone Login)**:
```json
{
  "phone": "9812345678",
  "password": "mypassword123",
  "turnstileToken": "0.AQAAAAAAAAABC..."
}
```

---

### **Backend Route**

```javascript
router.post('/login', 
    strictAuthLimiter,       // Strict rate limiting
    turnstileMiddleware,     // Security verification required
    loginUser                // Controller function
);
```

#### **Middleware Stack**:
1. **strictAuthLimiter**: Rate limits login attempts to prevent brute force
2. **turnstileMiddleware**: Validates Turnstile token from request body

---

### **Backend Processing**

#### **Controller**: `userController.loginUser`

**1. Validation:**
```javascript
// Checks:
- Email OR phone provided (at least one required)
- Password provided
- Email/phone format validation
```

**2. User Lookup:**
```javascript
const query = email ? { email } : { phone };
const user = await User.findOne(query).select('+password');

if (!user) {
  return 401: "Invalid email or password"
}
```

**3. Ban Check:**
```javascript
if (user.isBanned) {
  return 403: {
    "success": false,
    "isBanned": true,
    "message": "Account Access Suspended",
    "banDetails": {
      "reason": "...",
      "bannedAt": "...",
      "notice": "..."
    }
  }
}
```

**4. Password Verification:**
```javascript
const isPasswordCorrect = await user.comparePassword(password);

if (!isPasswordCorrect) {
  return 401: "Invalid email or password"
}
```

**5. Token Generation:**
```javascript
const token = jwt.sign({ id: user._id }, JWT_SECRET, { expiresIn: '2h' });
```

**6. Profile Picture URL Processing:**
```javascript
// Checks if profilePicture exists
// Generates presigned URL if needed
// Returns full URL for client consumption
```

---

### **Response (Success)**

```json
{
  "success": true,
  "user": {
    "_id": "60d5f484f1b2c72e8c8e4a1a",
    "name": "John Doe",
    "email": "user@example.com",
    "phone": "9812345678",
    "role": "user",
    "profilePicture": "users/profile-pictures/abc123.jpg",
    "profilePictureUrl": "https://cdn.example.com/users/profile-pictures/abc123.jpg"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

---

### **Response (Error Scenarios)**

#### **Missing Identifier (400)**:
```json
{
  "success": false,
  "message": "Email or phone number is required"
}
```

#### **Missing Password (400)**:
```json
{
  "success": false,
  "message": "Password is required"
}
```

#### **Invalid Credentials (401)**:
```json
{
  "success": false,
  "message": "Invalid email or password"
}
```

#### **Account Banned (403)**:
```json
{
  "success": false,
  "isBanned": true,
  "message": "Account Access Suspended",
  "banDetails": {
    "reason": "Terms of service violation",
    "bannedAt": "2026-01-01T00:00:00.000Z",
    "notice": "Your account has been flagged and reported..."
  }
}
```

#### **Rate Limited (429)**:
```json
{
  "success": false,
  "message": "Too many requests. Please try again later."
}
```

#### **Server Error (500)**:
```json
{
  "success": false,
  "message": "Error logging in",
  "error": "Internal server error"
}
```

---

### **Frontend Post-Success**

```javascript
// 1. Store authentication data
localStorage.setItem('token', result.token);
localStorage.setItem('user', JSON.stringify(result.user));

// 2. Show success message
toast({ title: "Login successful", description: "Welcome back!" });

// 3. Redirect to dashboard
setLocation('/dashboard');
```

---

## **METHOD 2: OTP Login (Passwordless)**

### **STEP 1: Send OTP**

#### **Frontend Flow**
- **Component**: `Login.jsx` → OTP form (Step 1)
- **Function**: `onOtpIdentifierSubmit(data)`
- **User Actions**:
  1. Toggle to "OTP" mode
  2. Complete Turnstile CAPTCHA
  3. Enter email OR phone number
  4. Click "Send OTP"

---

#### **API Request #1: Send Login OTP**

```http
POST /api/users/send-login-otp
Content-Type: application/json
```

**Request Payload (Email)**:
```json
{
  "email": "user@example.com",
  "turnstileToken": "0.AQAAAAAAAAABC..."
}
```

**Request Payload (Phone)**:
```json
{
  "phone": "9812345678",
  "turnstileToken": "0.AQAAAAAAAAABC..."
}
```

---

#### **Backend Route**

```javascript
router.post('/send-login-otp', 
    checkBlockedIP,              // Check if IP is blocked
    dailyEmailLimiter,           // 20 emails/day per IP
    emailLimiter,                // 4 emails/hour per IP
    otpLimiter,                  // 4 OTPs/hour per IP
    perEmailLimiter,             // 3 OTPs/hour per email
    honeypotProtection,          // Bot detection
    emailDomainProtection,       // Block disposable emails
    suspiciousPatternDetection,  // Detect abuse patterns
    emailFrequencyProtection,    // 60s interval between same email
    turnstileMiddleware,         // Security verification required
    sendLoginOtp                 // Controller function
);
```

#### **Middleware Stack** (10 layers):
1. **checkBlockedIP**: Blocks known malicious IPs
2. **dailyEmailLimiter**: 20 OTPs per day per IP
3. **emailLimiter**: 4 emails per hour per IP
4. **otpLimiter**: 4 OTPs per hour per IP
5. **perEmailLimiter**: 3 OTPs per hour per email address
6. **honeypotProtection**: Detects automated bots
7. **emailDomainProtection**: Blocks disposable email services
8. **suspiciousPatternDetection**: Identifies abuse patterns
9. **emailFrequencyProtection**: 60-second cooldown per email
10. **turnstileMiddleware**: Validates CAPTCHA token

---

#### **Backend Processing**

**Controller**: `userController.sendLoginOtp`

**1. Validation:**
```javascript
// Checks:
- Email OR phone provided
- Identifier type determination
```

**2. User Verification:**
```javascript
const query = email ? { email } : { phone };
const user = await User.findOne(query);

if (!user) {
  return 404: "User not found with this email/phone"
}
```

**3. OTP Generation:**
```javascript
const otp = crypto.randomInt(100000, 999999).toString();
```

**4. Redis Storage:**
```javascript
const otpData = {
  otp: "123456",
  identifier: "user@example.com",
  identifierType: "email",
  timestamp: 1704326400000,
  attempts: 0,
  type: "login"
};

// Key: login-otp:{identifier}
await redis.set(`login-otp:${identifier}`, JSON.stringify(otpData), 'EX', 600);
```

**5. Send OTP:**
- Email: `sendLoginWithOtp(email, otp)`
- SMS: `sendSmsOtp(phone, otp)`

---

#### **Response (Success)**

```json
{
  "success": true,
  "message": "OTP sent successfully to your email",
  "identifierType": "email"
}
```

---

#### **Response (Error - User Not Found)**

```json
{
  "success": false,
  "message": "User not found with this email"
}
```

#### **Frontend State Update**

```javascript
setOtpIdentifier("user@example.com");  // Save identifier
setOtpIdentifierType("email");         // Save type
setOtpStep(2);                         // Move to OTP verification step
```

---

### **STEP 2: Verify OTP & Login**

#### **Frontend Flow**
- **Component**: `Login.jsx` → OTP form (Step 2)
- **Function**: `onOtpSubmit(data)`
- **User Actions**:
  1. View identifier confirmation message
  2. Enter 6-digit OTP
  3. Click "Verify & Login"

---

#### **API Request #2: Verify OTP**

```http
POST /api/users/login-with-otp
Content-Type: application/json
```

**Request Payload (Email)**:
```json
{
  "email": "user@example.com",
  "otp": "123456"
}
```

**Request Payload (Phone)**:
```json
{
  "phone": "9812345678",
  "otp": "123456"
}
```

---

#### **Backend Route**

```javascript
router.post('/login-with-otp', 
    strictAuthLimiter,       // Strict rate limiting
    checkBlockedIP,          // Check if IP blocked
    otpAttemptProtection,    // Track failed attempts
    loginWithOtp             // Controller function
);
```

---

#### **Backend Processing**

**Controller**: `userController.loginWithOtp`

**1. Validation:**
```javascript
// Checks:
- Email OR phone provided
- OTP provided (6 digits)
```

**2. User Lookup:**
```javascript
const query = email ? { email } : { phone };
const user = await User.findOne(query);

if (!user) {
  return 404: "User not found"
}
```

**3. OTP Retrieval:**
```javascript
const storedOtpData = await redis.get(`login-otp:${identifier}`);

if (!storedOtpData) {
  return 400: "No OTP found or OTP has expired"
}

const otpData = JSON.parse(storedOtpData);
```

**4. OTP Verification:**
```javascript
if (otpData.otp !== otp) {
  otpData.attempts++;
  
  if (otpData.attempts >= 3) {
    await redis.del(`login-otp:${identifier}`);
    return 400: "Too many failed attempts. Please request a new OTP."
  }
  
  // Update attempts
  await redis.set(`login-otp:${identifier}`, JSON.stringify(otpData), 'EX', 600);
  remainingAttempts = 3 - otpData.attempts;
  return 400: `Invalid OTP. ${remainingAttempts} attempts remaining.`
}
```

**5. Cleanup & Token Generation:**
```javascript
await redis.del(`login-otp:${identifier}`);
const token = generateToken(user._id);
```

**6. Profile Picture Processing:**
```javascript
// Same as password login
// Generates presigned URL if needed
```

---

#### **Response (Success)**

```json
{
  "success": true,
  "user": {
    "_id": "60d5f484f1b2c72e8c8e4a1a",
    "name": "John Doe",
    "email": "user@example.com",
    "phone": "9812345678",
    "role": "user",
    "profilePicture": "users/profile-pictures/abc123.jpg",
    "profilePictureUrl": "https://cdn.example.com/users/profile-pictures/abc123.jpg"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

---

#### **Response (Error - Invalid OTP)**

```json
{
  "success": false,
  "message": "Invalid OTP. 2 attempts remaining."
}
```

#### **Response (Error - Too Many Attempts)**

```json
{
  "success": false,
  "message": "Too many failed attempts. Please request a new OTP."
}
```

#### **Response (Error - Expired OTP)**

```json
{
  "success": false,
  "message": "No OTP found or OTP has expired. Please request a new OTP."
}
```

---

## **Complete Flow Diagrams**

### **Password Login Flow**

```
┌─────────────────────────────────────────────────────────────┐
│ PASSWORD LOGIN                                              │
├─────────────────────────────────────────────────────────────┤
│ Frontend: Complete Turnstile CAPTCHA                        │
│ Frontend: Enter email/phone + password                      │
│ POST /api/users/login                                       │
│ {                                                           │
│   email: "user@example.com",                               │
│   password: "mypassword123",                               │
│   turnstileToken: "0.AQAAAAAAAAABC..."                     │
│ }                                                           │
│                                                             │
│ Backend: Validate Turnstile → Rate limit check             │
│ Backend: Find user → Check ban status → Verify password    │
│ Backend: Generate JWT token                                │
│                                                             │
│ Response: { success: true, user: {...}, token: "..." }    │
│                                                             │
│ Frontend: Store token → Store user → Redirect /dashboard   │
└─────────────────────────────────────────────────────────────┘
```

---

### **OTP Login Flow**

```
┌─────────────────────────────────────────────────────────────┐
│ STEP 1: Send OTP                                            │
├─────────────────────────────────────────────────────────────┤
│ Frontend: Complete Turnstile CAPTCHA                        │
│ Frontend: Enter email/phone                                 │
│ POST /api/users/send-login-otp                             │
│ { email: "user@example.com", turnstileToken: "..." }      │
│                                                             │
│ Backend: 10 middleware layers (rate limit, abuse checks)   │
│ Backend: Find user → Generate OTP → Store Redis → Send     │
│                                                             │
│ Response: { success: true, identifierType: "email" }       │
│ Frontend: Save identifier → Move to Step 2                  │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ STEP 2: Verify OTP & Login                                  │
├─────────────────────────────────────────────────────────────┤
│ Frontend: Display identifier → Enter 6-digit OTP           │
│ POST /api/users/login-with-otp                             │
│ { email: "user@example.com", otp: "123456" }              │
│                                                             │
│ Backend: Find user → Retrieve Redis OTP → Verify           │
│ Backend: Track attempts (max 3) → Generate token           │
│ Backend: Clean up Redis                                     │
│                                                             │
│ Response: { success: true, user: {...}, token: "..." }    │
│ Frontend: Store token → Store user → Redirect /dashboard   │
└─────────────────────────────────────────────────────────────┘
```

---

## **Security Features**

### **Rate Limiting**

#### **Password Login** (`/login`):
- **strictAuthLimiter**: Prevents brute force attacks

#### **OTP Request** (`/send-login-otp`):
- **dailyEmailLimiter**: 20 OTPs/day per IP
- **emailLimiter**: 4 OTPs/hour per IP
- **otpLimiter**: 4 OTPs/hour per IP
- **perEmailLimiter**: 3 OTPs/hour per email
- **emailFrequencyProtection**: 60-second cooldown

#### **OTP Verification** (`/login-with-otp`):
- **strictAuthLimiter**: Strict rate limiting
- **otpAttemptProtection**: Max 3 attempts per OTP

---

### **Abuse Protection**

1. **checkBlockedIP**: Blocks known malicious IP addresses
2. **honeypotProtection**: Detects automated bot submissions
3. **emailDomainProtection**: Blocks disposable/temporary email services
4. **suspiciousPatternDetection**: Identifies unusual patterns indicating abuse
5. **OTP Attempt Tracking**: Max 3 wrong OTP attempts before invalidation
6. **Account Ban System**: Prevents banned users from logging in

---

### **Turnstile CAPTCHA**

- **Required for**: Both password login and OTP requests
- **Validated by**: `turnstileMiddleware` on backend
- **Token expiry**: Must be refreshed if expired
- **Auto-reset**: Resets after 3 seconds on error
- **Prevents**: Automated bot attacks

---

## **Redis Data Structures**

### **Login OTP Storage**

**Key**: `login-otp:{identifier}`  
**TTL**: 600 seconds (10 minutes)  
**Value**:
```json
{
  "otp": "123456",
  "identifier": "user@example.com",
  "identifierType": "email",
  "timestamp": 1704326400000,
  "attempts": 0,
  "type": "login"
}
```

---

## **Database Schema**

### **User Model (Login Fields)**

```javascript
{
  _id: ObjectId,
  name: String,
  email: String (unique, sparse, indexed),
  phone: String (unique, sparse, indexed),
  password: String (hashed, select: false),
  role: String (default: 'user'),
  profilePicture: String,
  isBanned: Boolean (default: false),
  banReason: String,
  bannedAt: Date,
  createdAt: Date,
  updatedAt: Date
}
```

### **Password Hashing**

- **Algorithm**: bcrypt
- **Method**: `user.comparePassword(password)`
- **Auto-hashing**: Password hashed on save via pre-save hook

---

## **JWT Token**

**Algorithm**: HS256  
**Expiration**: 2 hours  
**Payload**:
```json
{
  "id": "60d5f484f1b2c72e8c8e4a1a",
  "iat": 1704326400,
  "exp": 1704333600
}
```

**Storage**: localStorage (`token` key)

---

## **Error Codes Summary**

| Error Code | HTTP Status | Description |
|------------|-------------|-------------|
| `IDENTIFIER_REQUIRED` | 400 | No email/phone provided |
| `PASSWORD_REQUIRED` | 400 | Password not provided |
| `INVALID_CREDENTIALS` | 401 | Wrong email/phone or password |
| `USER_NOT_FOUND` | 404 | User doesn't exist (OTP login) |
| `ACCOUNT_BANNED` | 403 | User account is banned |
| `OTP_EXPIRED` | 400 | OTP not found or expired |
| `INVALID_OTP` | 400 | Wrong OTP entered |
| `TOO_MANY_ATTEMPTS` | 400 | 3+ failed OTP attempts |
| `RATE_LIMITED` | 429 | Too many requests |
| `SERVER_ERROR` | 500 | Internal server error |

---

## **API Endpoints Summary**

| Endpoint | Method | Auth Required | Purpose |
|----------|--------|---------------|---------|
| `/api/users/login` | POST | No | Password-based login |
| `/api/users/send-login-otp` | POST | No | Request OTP for login |
| `/api/users/login-with-otp` | POST | No | Verify OTP and login |

---

## **Frontend State Management**

### **Login Component State**

```javascript
{
  isLoading: false,
  turnstileToken: '',
  loginMode: 'password',  // 'password' or 'otp'
  otpStep: 1,             // 1: identifier, 2: verification
  otpIdentifier: '',
  otpIdentifierType: ''   // 'email' or 'phone'
}
```

### **localStorage After Login**

```javascript
{
  token: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  user: {
    "_id": "60d5f484f1b2c72e8c8e4a1a",
    "name": "John Doe",
    "email": "user@example.com",
    "phone": "9812345678",
    "role": "user",
    "profilePicture": "users/profile-pictures/abc123.jpg",
    "profilePictureUrl": "https://cdn.example.com/..."
  }
}
```

---

## **Key Technical Points**

1. **Dual Authentication**: Supports both password and OTP login methods
2. **Flexible Identifier**: Can login with email OR phone number
3. **OTP Security**: Cryptographically secure random generation using `crypto.randomInt()`
4. **Attempt Tracking**: Max 3 failed OTP attempts before invalidation
5. **Rate Limiting**: Multi-layered protection against abuse (10 middleware layers for OTP)
6. **Turnstile Required**: Both login methods require CAPTCHA completion
7. **Ban System**: Prevents banned users from accessing the system
8. **Token Expiry**: JWT tokens valid for 2 hours
9. **Profile Picture URLs**: Generates presigned URLs for secure access
10. **Redis Cleanup**: OTPs automatically deleted after successful verification
11. **Password Security**: bcrypt hashing with compare method
12. **Mode Switching**: Can switch between password/OTP modes with proper cleanup

---

## **Best Practices Implemented**

✅ **Security-first approach** with multiple validation layers  
✅ **Rate limiting** to prevent brute force attacks  
✅ **CAPTCHA verification** on all authentication attempts  
✅ **Attempt tracking** with automatic lockout after failures  
✅ **Short-lived tokens** (2-hour JWT expiration)  
✅ **Secure OTP generation** using cryptographic methods  
✅ **Redis TTL** for automatic cleanup of expired OTPs  
✅ **Ban system** to prevent malicious users  
✅ **Comprehensive error messages** for debugging  
✅ **Profile picture URL security** with presigned URLs  
✅ **Client-side validation** before API calls  
✅ **Turnstile auto-reset** on errors for better UX  

---

This documentation provides the complete technical flow for the login process with exact payloads, responses, and implementation details! 🔐
