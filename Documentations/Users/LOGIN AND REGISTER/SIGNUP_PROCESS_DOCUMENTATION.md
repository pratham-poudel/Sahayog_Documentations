# Signup Process - Complete Technical Documentation

## **Overview**
The signup process is a **4-step wizard** that includes identifier verification (email/phone), user details collection, document upload for KYC, and OTP verification with Turnstile security. The process creates a verified user account with authentication token and optional document upload.

---

## **Step-by-Step Process**

### **STEP 1: Identifier Submission (Email or Phone)**

#### **Frontend Flow:**
- **Component**: `Signup.jsx` → `renderIdentifierForm()`
- **Function**: `onIdentifierSubmit(data)`
- **User Action**: Enter email OR phone number
- **Validation**: 
  - Email regex: `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`
  - Phone regex: `/^[0-9]{10,15}$/` (after stripping spaces/dashes)

#### **API Request:**
```http
POST /api/users/send-otp
Content-Type: application/json
```

**Request Payload (Email):**
```json
{
  "email": "user@example.com"
}
```

**Request Payload (Phone):**
```json
{
  "phone": "9876543210"
}
```

#### **Backend Route:**
```javascript
router.post('/send-otp', 
    checkBlockedIP,              // Check if IP is blocked
    dailyEmailLimiter,           // 20 emails/day per IP
    emailLimiter,                // 4 emails/hour per IP
    otpLimiter,                  // 4 OTPs/hour per IP
    perEmailLimiter,             // 3 OTPs/hour per email
    honeypotProtection,          // Bot detection
    emailDomainProtection,       // Block disposable emails
    suspiciousPatternDetection,  // Detect abuse patterns
    emailFrequencyProtection,    // 60s interval between same email
    sendEmailOtp                 // Controller function
);
```

#### **Backend Processing:**
1. **Validates** email/phone format
2. **Checks** if user already exists (returns error if exists)
3. **Checks** if OTP was recently sent (2-minute cooldown)
4. **Generates** cryptographically secure 6-digit OTP: `crypto.randomInt(100000, 999999)`
5. **Stores** OTP in Redis with metadata:
```javascript
{
  "otp": "123456",
  "timestamp": 1704326400000,
  "attempts": 0,
  "ip": "192.168.1.1",
  "type": "email",  // or "phone"
  "identifier": "user@example.com"
}
```
6. **TTL**: 10 minutes (600 seconds)
7. **Sends** OTP via email (`sendOtpEmail`) or SMS (`sendSmsOtp`)

#### **Response (Success):**
```json
{
  "success": true,
  "message": "OTP sent to email successfully",
  "expiresIn": 600,
  "identifierType": "email"
}
```

#### **Response (Error - User Exists):**
```json
{
  "success": false,
  "message": "User with this email already exists",
  "errorCode": "USER_ALREADY_EXISTS"
}
```

#### **Response (Error - Rate Limited):**
```json
{
  "success": false,
  "message": "OTP already sent. Please wait 2 minutes before requesting another.",
  "retryAfter": 120,
  "errorCode": "OTP_RECENTLY_SENT"
}
```

#### **Frontend State Update:**
```javascript
// Saves identifier to state
setUserData(prev => ({ 
  ...prev, 
  email: "user@example.com",  // or phone: "9876543210"
  phone: '' 
}));
setIdentifierType('email');  // or 'phone'
setStep(2);  // Move to next step
```

---

### **STEP 2: User Details Form**

#### **Frontend Flow:**
- **Component**: `Signup.jsx` → `renderUserDetailsForm()`
- **Function**: `onUserDetailsSubmit(data)`
- **Fields Collected**:
  - `firstName` (required)
  - `lastName` (required)
  - `password` (required, min 8 chars)
  - `confirmPassword` (required, must match)
  - `email` or `phone` (optional - the one NOT verified in step 1)
  - `detailsConfirmed` (checkbox, required)
  - `termsAccepted` (checkbox, required)

#### **Validation:**
- Password minimum 8 characters
- Passwords must match
- Both checkboxes must be checked
- Verified identifier is locked (readonly)
- Optional identifier validated if provided

#### **Frontend Processing:**
```javascript
// Updates state locally (NO API call yet)
setUserData(prev => ({
  ...prev,
  firstName: "John",
  lastName: "Doe",
  email: identifierType === 'email' ? prev.email : data.email || '',
  phone: identifierType === 'phone' ? prev.phone : data.phone || '',
  password: "securepass123",
  detailsConfirmed: true,
  termsAccepted: true
}));
setStep(3);  // Move to document upload
```

**No backend API call in this step** - data stored in frontend state only.

---

### **STEP 3: Document Upload (KYC)**

#### **Frontend Flow:**
- **Component**: `Signup.jsx` → `renderDocumentUploadForm()`
- **Function**: `handleDocumentChange(e)` and `onDocumentSubmit()`
- **User Action**: Upload citizenship/passport/government ID

#### **File Validation:**
- **Allowed types**: `image/jpeg`, `image/jpg`, `image/png`, `image/gif`, `application/pdf`
- **Max size**: 15MB
- **Preview**: Generated for images using FileReader API

#### **Frontend Processing:**
```javascript
// File stored in state (NO upload yet)
setDocumentFile(file);
setDocumentPreview(previewUrl);  // For images only
setStep(4);  // Move to final OTP verification
```

**No backend API call in this step** - file stored in frontend state only.

---

### **STEP 4: OTP Verification & Account Creation (Final Step)**

#### **Frontend Flow:**
- **Component**: `Signup.jsx` → `renderOtpForm()`
- **Function**: `onOtpSubmit(data)`
- **User Action**: 
  1. Enter 6-digit OTP
  2. Complete Turnstile CAPTCHA
  3. Submit to create account

#### **Turnstile Integration:**
```javascript
<TurnstileWidget
  siteKey={TURNSTILE_CONFIG.siteKey}
  onVerify={handleTurnstileVerify}  // Sets turnstileToken
  onExpire={handleTurnstileExpire}
  onError={handleTurnstileError}
/>
```

#### **API Request #1: Verify OTP & Create Account**
```http
POST /api/users/verify-otp
Content-Type: application/json
```

**Request Payload (Email Verified):**
```json
{
  "email": "user@example.com",
  "phone": "9876543210",
  "name": "John Doe",
  "password": "securepass123",
  "otp": "123456",
  "turnstileToken": "0.AQAAAAAAAAABC..."
}
```

**Request Payload (Phone Verified):**
```json
{
  "phone": "9876543210",
  "email": "user@example.com",
  "name": "John Doe",
  "password": "securepass123",
  "otp": "123456",
  "turnstileToken": "0.AQAAAAAAAAABC..."
}
```

#### **Backend Route:**
```javascript
router.post('/verify-otp', 
    strictAuthLimiter,       // Strict rate limiting
    checkBlockedIP,          // Check if IP blocked
    otpAttemptProtection,    // Track failed attempts
    verifyOtp                // Controller function
);
```

#### **Backend Processing:**

**1. Validation:**
```javascript
// Checks:
- Email/phone provided
- All required fields present
- Email/phone format valid
- OTP is 6-digit number
```

**2. OTP Lookup:**
```javascript
// Tries to find OTP in Redis
storedOtpData = await redis.get(`otp:${identifier}`);

// Parsed structure:
{
  "otp": "123456",
  "timestamp": 1704326400000,
  "attempts": 0,
  "ip": "192.168.1.1",
  "type": "email",
  "identifier": "user@example.com"
}
```

**3. OTP Verification:**
```javascript
if (storedOtp !== receivedOtp) {
  otpData.attempts++;
  
  if (otpData.attempts >= 3) {
    await redis.del(`otp:${identifier}`);
    return error: "Too many failed attempts";
  }
  
  remainingAttempts = 3 - otpData.attempts;
  return error: `Invalid OTP. ${remainingAttempts} attempts remaining.`;
}
```

**4. User Creation:**
```javascript
const user = await User.create({
  name: "John Doe",
  email: "user@example.com",  // If provided
  phone: "9876543210",        // If provided
  password: "securepass123"   // Auto-hashed by model
});
```

**5. Cleanup & Token Generation:**
```javascript
await redis.del(`otp:${identifier}`);
await clearOTPAttempts(identifier);
const token = jwt.sign({ id: user._id }, JWT_SECRET, { expiresIn: '2h' });
```

**6. Welcome Email:**
```javascript
if (email) {
  await sendWelcomeEmail(user.email, user.name);  // Non-blocking
}
```

#### **Response (Success):**
```json
{
  "success": true,
  "message": "Account created successfully",
  "user": {
    "_id": "60d5f484f1b2c72e8c8e4a1a",
    "name": "John Doe",
    "email": "user@example.com",
    "phone": "9876543210",
    "role": "user"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

#### **Response (Error - Invalid OTP):**
```json
{
  "success": false,
  "message": "Invalid OTP. 2 attempts remaining.",
  "errorCode": "INVALID_OTP",
  "attemptsRemaining": 2
}
```

#### **Response (Error - Expired OTP):**
```json
{
  "success": false,
  "message": "OTP has expired or does not exist. Please request a new one.",
  "errorCode": "OTP_EXPIRED"
}
```

#### **Frontend Post-Success Processing:**

**1. Store Token:**
```javascript
localStorage.setItem('token', result.token);
forceUpdate();  // Update auth context
```

**2. Upload Document:**
```http
POST /api/upload  (via uploadService.uploadFile)
Content-Type: multipart/form-data
Authorization: Bearer {token}
```

**Upload Request:**
```
POST /api/upload
Headers:
  Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
  Content-Type: multipart/form-data

Form Data:
  file: [binary data]
  fileType: "document-citizenship"
```

**3. Update Profile with Document URL:**
```http
PUT /api/users/profile
Content-Type: application/json
Authorization: Bearer {token}
```

**Request:**
```json
{
  "personalVerificationDocument": "https://cdn.example.com/documents/abc123.jpg"
}
```

**4. Navigate to Dashboard:**
```javascript
setLocation('/dashboard');
```

---

## **Complete Flow Diagram**

```
┌─────────────────────────────────────────────────────────────┐
│ STEP 1: Identifier (Email/Phone)                            │
├─────────────────────────────────────────────────────────────┤
│ Frontend: Enter email OR phone                              │
│ POST /api/users/send-otp { email: "..." }                  │
│ Backend: Validate → Generate OTP → Store Redis → Send Email│
│ Response: { success: true, expiresIn: 600 }                │
│ State: Save identifier, set identifierType                  │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ STEP 2: User Details                                        │
├─────────────────────────────────────────────────────────────┤
│ Frontend: Collect name, password, optional email/phone     │
│ Validation: Min 8 chars, match passwords, check boxes      │
│ NO API CALL - State updated only                           │
│ State: firstName, lastName, password, phone/email          │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ STEP 3: Document Upload                                     │
├─────────────────────────────────────────────────────────────┤
│ Frontend: Select file (Image/PDF, max 15MB)                │
│ Validation: File type, size, preview generation            │
│ NO API CALL - File stored in state                         │
│ State: documentFile, documentPreview                        │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ STEP 4: OTP Verification & Account Creation                 │
├─────────────────────────────────────────────────────────────┤
│ Frontend: Enter OTP, complete Turnstile                    │
│ POST /api/users/verify-otp                                 │
│ {                                                           │
│   email: "...", name: "...", password: "...",             │
│   otp: "123456", turnstileToken: "..."                    │
│ }                                                           │
│ Backend: Verify OTP → Create User → Generate Token         │
│ Response: { success: true, user: {...}, token: "..." }    │
│ Frontend: Save token → Upload document → Update profile    │
│ Navigate to /dashboard                                      │
└─────────────────────────────────────────────────────────────┘
```

---

## **Security Features**

### **Rate Limiting (Step 1 - send-otp):**
- `dailyEmailLimiter`: 20 emails/day per IP
- `emailLimiter`: 4 emails/hour per IP
- `otpLimiter`: 4 OTPs/hour per IP
- `perEmailLimiter`: 3 OTPs/hour per email address
- `emailFrequencyProtection`: 60-second interval between same email
- OTP resend cooldown: 2 minutes minimum

### **Rate Limiting (Step 4 - verify-otp):**
- `strictAuthLimiter`: Strict limits on verification attempts
- `otpAttemptProtection`: 3 failed attempts max, then OTP invalidated
- Per-IP blocking for suspicious activity

### **Abuse Protection:**
- `checkBlockedIP`: Blocks known malicious IPs
- `honeypotProtection`: Detects bots
- `emailDomainProtection`: Blocks disposable email domains
- `suspiciousPatternDetection`: Detects automated abuse patterns
- Failed OTP attempts tracked: Max 3 attempts per OTP

### **Turnstile CAPTCHA:**
- Required on final submission (Step 4)
- Prevents automated bot submissions
- Token expires and must be refreshed

---

## **Error Handling**

### **Common Error Codes:**
| Error Code | Description | HTTP Status |
|------------|-------------|-------------|
| `IDENTIFIER_REQUIRED` | No email/phone provided | 400 |
| `INVALID_EMAIL_FORMAT` | Email format invalid | 400 |
| `INVALID_PHONE_FORMAT` | Phone format invalid | 400 |
| `USER_ALREADY_EXISTS` | Account exists with identifier | 400 |
| `OTP_RECENTLY_SENT` | OTP sent <2 min ago | 429 |
| `OTP_EXPIRED` | OTP not found or expired | 400 |
| `INVALID_OTP` | Wrong OTP entered | 400 |
| `TOO_MANY_FAILED_ATTEMPTS` | 3+ failed OTP attempts | 400 |
| `MISSING_REQUIRED_FIELDS` | Name/password/OTP missing | 400 |
| `CORRUPTED_OTP_DATA` | Redis data corrupted | 400 |
| `DUPLICATE_USER` | MongoDB duplicate key error | 400 |
| `VERIFICATION_FAILED` | Generic verification error | 500 |

---

## **Redis Data Structure**

**Key:** `otp:{identifier}`  
**TTL:** 600 seconds (10 minutes)  
**Value:**
```json
{
  "otp": "123456",
  "timestamp": 1704326400000,
  "attempts": 0,
  "ip": "192.168.1.1",
  "type": "email",
  "identifier": "user@example.com"
}
```

---

## **Database Schema (User Model)**

```javascript
{
  _id: ObjectId,
  name: String (required),
  email: String (unique, sparse),
  phone: String (unique, sparse),
  password: String (hashed, required),
  role: String (default: 'user'),
  personalVerificationDocument: String (optional),
  createdAt: Date,
  updatedAt: Date
}
```

---

## **JWT Token**

**Algorithm:** HS256  
**Expiration:** 2 hours  
**Payload:**
```json
{
  "id": "60d5f484f1b2c72e8c8e4a1a",
  "iat": 1704326400,
  "exp": 1704333600
}
```

---

## **Key Technical Points**

1. **OTP Generation**: Uses `crypto.randomInt()` for cryptographic security
2. **Password Hashing**: Auto-hashed by User model (bcrypt)
3. **Dual Identifier Support**: Can register with email OR phone (one required, other optional)
4. **Progressive Form**: Validates each step before proceeding
5. **Atomic Creation**: User created only after OTP verified
6. **Document Upload**: Happens AFTER account creation (non-blocking)
7. **Token Storage**: Client-side in localStorage
8. **Welcome Email**: Sent asynchronously (non-blocking)
9. **Failed Attempt Tracking**: Per-identifier limit of 3 attempts
10. **IP-based Protection**: Multiple layers of IP-based rate limiting

---

## **Payload Examples (Summary)**

### **Send OTP (Email):**
```http
POST /api/users/send-otp
Body: { "email": "alice@example.com" }
Response: { "success": true, "expiresIn": 600 }
```

### **Verify OTP & Create Account:**
```http
POST /api/users/verify-otp
Body: {
  "email": "alice@example.com",
  "name": "Alice Smith",
  "password": "s3curePass!",
  "otp": "123456",
  "turnstileToken": "<token>"
}
Response: {
  "success": true,
  "user": { "id":"abc123", "email":"alice@example.com" },
  "token": "jwt..."
}
```

---

## **Client-Side Protections & UX Details**

- **Multi-step UI** with 4 steps: identifier → details → document → OTP
- **Client-side validation**:
  - Identifier validated as email or phone before send
  - Password rules: minimum 8 characters and confirm match
  - Required checkboxes: detailsConfirmed and termsAccepted
  - File validations: MIME types and size limit (15MB)
- **Upload progress**: `uploadProgress` state shown as progress bar
- **Turnstile widget**: Renders and provides `turnstileToken`
- **Resend OTP**: Protected by `otpResendLimiter`
- **Navigation**: Back buttons allow step navigation

---

## **Implementation Notes**

- The exact JSON field names depend on `userController` implementations
- Turnstile token field: `turnstileToken` (frontend stores in state)
- Document upload occurs AFTER account creation (non-blocking)
- Rate-limiting heavily enforced on OTP endpoints
- Expect `429` responses when limits exceeded
- User profile can be updated with document URL after signup

---

## **API Endpoints Summary**

| Endpoint | Method | Auth Required | Purpose |
|----------|--------|---------------|---------|
| `/api/users/send-otp` | POST | No | Send OTP for verification |
| `/api/users/verify-otp` | POST | No | Verify OTP and create account |
| `/api/users/resend-otp` | POST | No | Resend OTP with strict limits |
| `/api/upload` | POST | Yes | Upload document after signup |
| `/api/users/profile` | PUT | Yes | Update profile with document URL |

---

## **Best Practices Implemented**

✅ **Progressive disclosure** - 4-step wizard reduces cognitive load  
✅ **Early validation** - Checks user existence before full registration  
✅ **Cryptographic security** - Secure OTP generation  
✅ **Multi-layered rate limiting** - 9 middleware layers for OTP  
✅ **Attempt tracking** - Max 3 failed OTP attempts  
✅ **Short-lived OTPs** - 10-minute expiration  
✅ **Redis cleanup** - Automatic TTL and manual deletion  
✅ **Non-blocking operations** - Welcome email and document upload  
✅ **CAPTCHA protection** - Turnstile on final submission  
✅ **KYC compliance** - Document upload for verification  
✅ **Dual identifier support** - Flexible registration options  
✅ **Terms acceptance** - Legal compliance checkboxes  

---

This documentation provides the complete technical flow for the signup process with exact payloads, responses, and implementation details! 🎯
