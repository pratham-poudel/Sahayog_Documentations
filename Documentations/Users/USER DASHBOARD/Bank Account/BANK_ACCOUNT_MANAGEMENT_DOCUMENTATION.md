# Bank Account Management - Complete Technical Documentation

## **Overview**
The bank account management system allows users to add, view, edit, and manage their bank accounts for receiving donations. The system includes a **3-step wizard** for adding accounts, document verification, admin approval workflow, and primary account designation. All bank accounts require admin verification before they can be used for receiving funds.

---

## **Key Features**

1. **Add Bank Account**: 3-step wizard with bank details, document upload, and review
2. **View Bank Accounts**: List all accounts with status badges and filtering
3. **Edit Bank Account**: Update rejected accounts to resubmit for verification
4. **Set Primary Account**: Designate one verified account as primary for receiving funds
5. **Admin Verification**: Accounts require admin approval before activation
6. **Document Upload**: KYC compliance with document verification (License/Citizenship/Passport)
7. **Email Notifications**: Automated emails for submission and status changes

---

## **Bank Account Lifecycle**

```
┌──────────────────────────────────────────────────────────────┐
│ BANK ACCOUNT LIFECYCLE                                       │
├──────────────────────────────────────────────────────────────┤
│ 1. User submits account → Status: PENDING                   │
│ 2. Admin reviews → Status: VERIFIED or REJECTED             │
│ 3. If REJECTED → User can edit and resubmit → PENDING       │
│ 4. If VERIFIED → Can be set as PRIMARY                      │
│ 5. User can soft-delete (isActive: false)                   │
└──────────────────────────────────────────────────────────────┘
```

**Verification Statuses**:
- `pending`: Newly submitted, awaiting admin review
- `verified`: Approved by admin, can receive funds
- `rejected`: Rejected by admin with reason, can be edited
- `under_review`: Admin is actively reviewing (optional status)

---

## **FEATURE 1: Add Bank Account**

### **Component Flow**
- **Component**: `AddBankAccount.jsx` (Modal)
- **Parent**: `BankAccountList.jsx`
- **Steps**: 3-step wizard (Bank Details → Document Upload → Review)

---

### **STEP 1: Bank Details**

#### **Frontend Flow**
- **Function**: `renderStepContent()` → case 1
- **Validation**: `validateStep1()`
- **User Actions**:
  1. Enter bank name
  2. Enter account number (8-20 digits)
  3. Enter account holder name
  4. Enter associated phone number
  5. Select document type (License/Citizenship/Passport)
  6. Enter document number
  7. Optional: Check "Set as primary account"

#### **Client-Side Validation**
```javascript
// Required fields
- bankName: Must not be empty
- accountNumber: 8-20 digits, numeric only
- accountName: Must not be empty
- associatedPhoneNumber: 10-15 characters, valid phone format
- documentType: Must select one (license/citizenship/passport)
- documentNumber: Must not be empty

// Format validation
- Account Number: /^\d{8,20}$/
- Phone Number: /^[\+]?[0-9\s\-\(\)]{10,15}$/
```

#### **Form Data Structure**
```javascript
{
  bankName: "Nepal Bank Limited",
  accountNumber: "1234567890123456",
  accountName: "John Doe",
  associatedPhoneNumber: "+977-9812345678",
  documentType: "citizenship",
  documentNumber: "12-34-56-78901",
  isPrimary: false
}
```

---

### **STEP 2: Document Upload**

#### **Frontend Flow**
- **Function**: `handleFileSelect(file)`
- **Upload Service**: `uploadService.uploadFile()`
- **Validation**: `validateStep2()`

#### **File Validation**
```javascript
// Allowed types
validTypes: ['image/jpeg', 'image/png', 'image/gif', 'application/pdf']

// Max size
maxSize: 10 * 1024 * 1024  // 10MB

// Preview generation
- Images: URL.createObjectURL(file)
- PDFs: No preview, show icon
```

#### **Upload Process**

**1. File Selection:**
```javascript
// User selects file
handleFileSelect(file)
  → Validate file type and size
  → Create preview (if image)
  → Start upload immediately
```

**2. Presigned Upload:**
```javascript
// Upload via uploadService
const result = await uploadService.uploadFile(
  file,
  { fileType: `document-${documentType}` },
  (progress) => setProgress(progress)
);

// Returns:
{
  publicUrl: "http://127.0.0.1:9000/mybucket/documents/...",
  key: "documents/citizenship/abc123.jpg"
}
```

**3. Upload State Tracking:**
```javascript
{
  isUploading: true/false,
  progress: 0-100,
  publicUrl: "http://...",
  key: "documents/...",
  error: null
}
```

---

### **STEP 3: Review & Submit**

#### **Frontend Flow**
- **Function**: `handleSubmit()`
- **Display**: Shows all entered data for review
- **Action**: Submit to create bank account

#### **API Request: Create Bank Account**

```http
POST /api/bank/accounts
Content-Type: application/json
Authorization: Bearer {token}
```

**Request Payload:**
```json
{
  "bankName": "Nepal Bank Limited",
  "accountNumber": "1234567890123456",
  "accountName": "John Doe",
  "associatedPhoneNumber": "+977-9812345678",
  "documentType": "citizenship",
  "documentNumber": "12-34-56-78901",
  "documentImageUrl": "http://127.0.0.1:9000/mybucket/documents/citizenship/abc123.jpg",
  "documentImage": "documents/citizenship/abc123.jpg",
  "isPrimary": false
}
```

---

### **Backend Route**

```javascript
router.post('/accounts',
  protect,              // Authentication required
  createBankAccount     // Controller function
);
```

---

### **Backend Processing**

**Controller**: `bankController.createBankAccount`

**1. Validation:**
```javascript
// Required fields check
if (!bankName || !accountNumber || !accountName || 
    !associatedPhoneNumber || !documentType || !documentNumber) {
  return 400: "All required fields must be provided"
}

// Document check
if (!documentImageUrl && !documentImage) {
  return 400: "Document image is required"
}
```

**2. Duplicate Check:**
```javascript
const existingAccount = await BankAccount.findOne({ accountNumber });

if (existingAccount) {
  return 400: "Account number already exists"
}
```

**3. User Verification:**
```javascript
const user = await User.findById(req.user.id);

if (!user) {
  return 404: "User not found"
}
```

**4. Create Bank Account:**
```javascript
const bankAccount = new BankAccount({
  userId: req.user.id,
  bankName,
  accountNumber,
  accountName,
  associatedPhoneNumber,
  documentType,
  documentNumber,
  documentImage: documentImageUrl || documentImage,
  isPrimary,
  notes,
  lastModifiedBy: req.user.id,
  verificationStatus: 'pending',  // Default status
  isActive: true
});

await bankAccount.save();
await bankAccount.populate('userId', 'name email');
```

**5. Send Verification Email:**
```javascript
await sendBankAccountEmail(user.email, {
  accountName,
  bankName,
  accountNumber,
  documentType,
  documentNumber,
  submissionDate: new Date()
});
```

---

### **Response (Success)**

```json
{
  "success": true,
  "message": "Bank account created successfully",
  "data": {
    "_id": "60d5f484f1b2c72e8c8e4a1a",
    "userId": {
      "_id": "60d5f484f1b2c72e8c8e4a1b",
      "name": "John Doe",
      "email": "john@example.com"
    },
    "bankName": "Nepal Bank Limited",
    "accountNumber": "1234567890123456",
    "accountName": "John Doe",
    "associatedPhoneNumber": "+977-9812345678",
    "documentType": "citizenship",
    "documentNumber": "12-34-56-78901",
    "documentImage": "http://127.0.0.1:9000/mybucket/documents/citizenship/abc123.jpg",
    "verificationStatus": "pending",
    "isPrimary": false,
    "isActive": true,
    "createdAt": "2026-01-02T16:30:00.000Z",
    "updatedAt": "2026-01-02T16:30:00.000Z"
  }
}
```

---

### **Response (Error Scenarios)**

#### **Missing Required Fields (400)**
```json
{
  "success": false,
  "message": "All required fields must be provided"
}
```

#### **Duplicate Account Number (400)**
```json
{
  "success": false,
  "message": "Account number already exists"
}
```

#### **Missing Document (400)**
```json
{
  "success": false,
  "message": "Document image is required"
}
```

#### **User Not Found (404)**
```json
{
  "success": false,
  "message": "User not found"
}
```

---

### **Frontend Post-Success**

```javascript
// 1. Show success message
toast({
  title: "Success!",
  description: "Bank account added successfully. It's now pending verification."
});

// 2. Refresh bank accounts list
fetchBankAccounts();

// 3. Close modal
setShowAddModal(false);
```

---

## **FEATURE 2: View Bank Accounts**

### **Component Flow**
- **Component**: `BankAccountList.jsx`
- **Function**: `fetchBankAccounts()`
- **Display**: Grid of bank account cards with status badges

---

### **API Request: Get User Bank Accounts**

```http
GET /api/bank/accounts?status=verified&primary=true&page=1&limit=10
Authorization: Bearer {token}
```

**Query Parameters:**
- `status` (optional): Filter by verification status (pending/verified/rejected/under_review)
- `primary` (optional): Filter primary accounts only (true/false)
- `page` (optional): Page number for pagination (default: 1)
- `limit` (optional): Items per page (default: 10)

---

### **Backend Route**

```javascript
router.get('/accounts',
  protect,                  // Authentication required
  getUserBankAccounts       // Controller function
);
```

---

### **Backend Processing**

**Controller**: `bankController.getUserBankAccounts`

**1. Build Query:**
```javascript
let query = { 
  userId: req.user.id, 
  isActive: true 
};

if (status) {
  query.verificationStatus = status;
}

if (primary === 'true') {
  query.isPrimary = true;
}
```

**2. Pagination:**
```javascript
const pageNum = parseInt(page);
const limitNum = parseInt(limit);
const skip = (pageNum - 1) * limitNum;

const total = await BankAccount.countDocuments(query);
```

**3. Fetch Accounts:**
```javascript
const bankAccounts = await BankAccount.find(query)
  .populate('userId', 'name email')
  .populate('verifiedBy', 'username')
  .sort({ isPrimary: -1, createdAt: -1 })  // Primary first, then newest
  .skip(skip)
  .limit(limitNum);
```

---

### **Response (Success)**

```json
{
  "success": true,
  "count": 2,
  "total": 2,
  "page": 1,
  "limit": 10,
  "totalPages": 1,
  "data": [
    {
      "_id": "60d5f484f1b2c72e8c8e4a1a",
      "userId": {
        "_id": "60d5f484f1b2c72e8c8e4a1b",
        "name": "John Doe",
        "email": "john@example.com"
      },
      "bankName": "Nepal Bank Limited",
      "accountNumber": "1234567890123456",
      "accountName": "John Doe",
      "associatedPhoneNumber": "+977-9812345678",
      "documentType": "citizenship",
      "documentNumber": "12-34-56-78901",
      "documentImage": "http://127.0.0.1:9000/mybucket/documents/citizenship/abc123.jpg",
      "verificationStatus": "verified",
      "verifiedBy": {
        "_id": "60d5f484f1b2c72e8c8e4a1c",
        "username": "admin"
      },
      "verificationDate": "2026-01-02T17:00:00.000Z",
      "isPrimary": true,
      "isActive": true,
      "createdAt": "2026-01-02T16:30:00.000Z",
      "updatedAt": "2026-01-02T17:00:00.000Z"
    },
    {
      "_id": "60d5f484f1b2c72e8c8e4a2a",
      "userId": {
        "_id": "60d5f484f1b2c72e8c8e4a1b",
        "name": "John Doe",
        "email": "john@example.com"
      },
      "bankName": "Himalayan Bank",
      "accountNumber": "9876543210987654",
      "accountName": "John Doe",
      "associatedPhoneNumber": "+977-9812345678",
      "documentType": "license",
      "documentNumber": "DL-12345",
      "documentImage": "http://127.0.0.1:9000/mybucket/documents/license/def456.jpg",
      "verificationStatus": "pending",
      "isPrimary": false,
      "isActive": true,
      "createdAt": "2026-01-02T18:00:00.000Z",
      "updatedAt": "2026-01-02T18:00:00.000Z"
    }
  ]
}
```

---

### **Frontend Display**

#### **Status Badges:**
```javascript
const badges = {
  pending: {
    icon: ClockIcon,
    bgColor: 'bg-yellow-100 dark:bg-yellow-900/30',
    textColor: 'text-yellow-800 dark:text-yellow-400',
    label: 'Pending'
  },
  verified: {
    icon: CheckCircleIcon,
    bgColor: 'bg-green-100 dark:bg-green-900/30',
    textColor: 'text-green-800 dark:text-green-400',
    label: 'Verified'
  },
  rejected: {
    icon: XCircleIcon,
    bgColor: 'bg-red-100 dark:bg-red-900/30',
    textColor: 'text-red-800 dark:text-red-400',
    label: 'Rejected'
  },
  under_review: {
    icon: ExclamationTriangleIcon,
    bgColor: 'bg-blue-100 dark:bg-blue-900/30',
    textColor: 'text-blue-800 dark:text-blue-400',
    label: 'Under Review'
  }
};
```

#### **Card Display:**
- Bank name with icon
- Last 4 digits of account number (masked: •••• •••• 1234)
- Account holder name
- Associated phone number
- Creation date
- Status badge
- Primary account indicator (star icon)
- Action buttons (View, Edit if rejected, Set as Primary)

---

## **FEATURE 3: View Account Details**

### **Frontend Flow**
- **Component**: `BankAccountList.jsx` → Details Modal
- **Function**: `viewDetails(account)`
- **Display**: Full account information in modal

#### **Displayed Information:**
- Bank name
- Full account number
- Account holder name
- Associated phone number
- Document type
- Document number
- Document image (with view link)
- Verification status
- Rejection reason (if rejected)
- Created date
- Updated date
- Verified by (if verified)
- Verification date (if verified)

---

## **FEATURE 4: Edit Bank Account**

### **Component Flow**
- **Component**: `EditBankAccount.jsx` (Modal)
- **Parent**: `BankAccountList.jsx`
- **Trigger**: Only available for REJECTED accounts
- **Steps**: 3-step wizard (same as Add)

---

### **Frontend Flow**

**1. Initialize with Existing Data:**
```javascript
const [formData, setFormData] = useState({
  bankName: account?.bankName || '',
  accountNumber: account?.accountNumber || '',
  accountName: account?.accountName || '',
  associatedPhoneNumber: account?.associatedPhoneNumber || '',
  documentType: account?.documentType || '',
  documentNumber: account?.documentNumber || '',
  isPrimary: account?.isPrimary || false
});

const [documentFile, setDocumentFile] = useState({
  file: null,
  preview: account?.documentImage || null  // Show existing document
});
```

**2. User Actions:**
- Modify any allowed fields (bankName, accountName, phone, documentType, documentNumber, isPrimary)
- Upload new document (optional - can keep existing)
- Review and submit

---

### **API Request: Update Bank Account**

```http
PUT /api/bank/accounts/:id
Content-Type: multipart/form-data
Authorization: Bearer {token}
```

**Request Payload:**
```
FormData:
  bankName: "Nepal Bank Limited"
  accountName: "John Doe Updated"
  associatedPhoneNumber: "+977-9812345679"
  documentType: "citizenship"
  documentNumber: "12-34-56-78902"
  isPrimary: false
  documentImage: [File] (optional - only if new file uploaded)
```

---

### **Backend Route**

```javascript
router.put('/accounts/:id',
  protect,                      // Authentication required
  uploadBankDocument,           // Multer middleware (if file uploaded)
  updateBankAccount             // Controller function
);
```

---

### **Backend Processing**

**Controller**: `bankController.updateBankAccount`

**1. Allowed Updates:**
```javascript
const allowedUpdates = [
  'bankName', 
  'accountName', 
  'associatedPhoneNumber',
  'documentType', 
  'documentNumber', 
  'isPrimary', 
  'notes'
];

// Note: accountNumber is NOT editable
```

**2. Find Existing Account:**
```javascript
const existingAccount = await BankAccount.findOne({
  _id: req.params.id,
  userId: req.user.id,
  isActive: true
});

if (!existingAccount) {
  return 404: "Bank account not found"
}
```

**3. Reset Status if Rejected:**
```javascript
if (existingAccount.verificationStatus === 'rejected') {
  updates.verificationStatus = 'pending';
  updates.rejectionReason = null;
  updates.verifiedBy = null;
}
```

**4. Handle Document Update:**
```javascript
if (req.uploadedDocument) {
  // Delete old document
  if (existingAccount.documentImage) {
    const oldImageKey = existingAccount.documentImage.replace(
      'http://127.0.0.1:9000/mybucket/', ''
    );
    await fileService.deleteFile(oldImageKey);
  }
  
  // Update with new document
  updates.documentImage = req.uploadedDocument.url;
}
```

**5. Update Account:**
```javascript
updates.lastModifiedBy = req.user.id;

const bankAccount = await BankAccount.findOneAndUpdate(
  { _id: req.params.id, userId: req.user.id, isActive: true },
  updates,
  { new: true, runValidators: true }
)
.populate('userId', 'name email')
.populate('verifiedBy', 'username');
```

---

### **Response (Success)**

```json
{
  "success": true,
  "message": "Bank account updated successfully",
  "data": {
    "_id": "60d5f484f1b2c72e8c8e4a1a",
    "userId": {
      "_id": "60d5f484f1b2c72e8c8e4a1b",
      "name": "John Doe",
      "email": "john@example.com"
    },
    "bankName": "Nepal Bank Limited",
    "accountNumber": "1234567890123456",
    "accountName": "John Doe Updated",
    "associatedPhoneNumber": "+977-9812345679",
    "documentType": "citizenship",
    "documentNumber": "12-34-56-78902",
    "documentImage": "http://127.0.0.1:9000/mybucket/documents/citizenship/xyz789.jpg",
    "verificationStatus": "pending",
    "rejectionReason": null,
    "verifiedBy": null,
    "isPrimary": false,
    "isActive": true,
    "lastModifiedBy": "60d5f484f1b2c72e8c8e4a1b",
    "createdAt": "2026-01-02T16:30:00.000Z",
    "updatedAt": "2026-01-02T19:00:00.000Z"
  }
}
```

---

## **FEATURE 5: Set Primary Account**

### **Frontend Flow**
- **Component**: `BankAccountList.jsx`
- **Function**: `handleSetPrimary(accountId)`
- **Requirement**: Account must be VERIFIED

---

### **API Request: Set Primary Account**

```http
PUT /api/bank/accounts/:id
Content-Type: application/json
Authorization: Bearer {token}
```

**Request Payload:**
```json
{
  "isPrimary": true
}
```

---

### **Backend Processing**

**Note**: The backend automatically handles:
1. Setting the specified account as primary
2. Removing primary status from other accounts (only one primary allowed)

**Model Hook** (in BankAccount schema):
```javascript
// Pre-save hook to ensure only one primary account per user
bankAccountSchema.pre('save', async function(next) {
  if (this.isPrimary && this.isModified('isPrimary')) {
    await this.constructor.updateMany(
      { userId: this.userId, _id: { $ne: this._id } },
      { isPrimary: false }
    );
  }
  next();
});
```

---

### **Response (Success)**

```json
{
  "success": true,
  "message": "Bank account updated successfully",
  "data": {
    "_id": "60d5f484f1b2c72e8c8e4a1a",
    "isPrimary": true,
    ...
  }
}
```

---

## **FEATURE 6: Delete Bank Account**

### **Frontend Flow**
- **Component**: `BankAccountList.jsx`
- **Action**: Soft delete (sets isActive: false)

---

### **API Request: Delete Bank Account**

```http
DELETE /api/bank/accounts/:id
Authorization: Bearer {token}
```

---

### **Backend Route**

```javascript
router.delete('/accounts/:id',
  protect,                  // Authentication required
  deleteBankAccount         // Controller function
);
```

---

### **Backend Processing**

**Controller**: `bankController.deleteBankAccount`

**Soft Delete:**
```javascript
const bankAccount = await BankAccount.findOneAndUpdate(
  { _id: req.params.id, userId: req.user.id },
  { 
    isActive: false, 
    lastModifiedBy: req.user.id 
  },
  { new: true }
);

if (!bankAccount) {
  return 404: "Bank account not found"
}
```

---

### **Response (Success)**

```json
{
  "success": true,
  "message": "Bank account deleted successfully"
}
```

---

## **ADMIN FEATURES**

### **Admin Endpoints**

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/bank/admin/accounts` | GET | Get all bank accounts (paginated, filtered) |
| `/api/bank/admin/accounts/:id` | GET | Get single account details |
| `/api/bank/admin/accounts/:id/verify` | POST | Verify/approve account |
| `/api/bank/admin/accounts/:id/reject` | POST | Reject account with reason |
| `/api/bank/admin/accounts/:id/status` | PUT | Update verification status |
| `/api/bank/admin/accounts/:id` | DELETE | Permanently delete account |
| `/api/bank/admin/stats` | GET | Get statistics |

---

### **Admin Verify Account**

```http
POST /api/bank/admin/accounts/:id/verify
Content-Type: application/json
Authorization: Bearer {adminToken}
```

**Request:**
```json
{
  "notes": "Account verified successfully"
}
```

**Backend Processing:**
```javascript
await bankAccount.verify(req.admin.id, notes);

// Model method:
bankAccountSchema.methods.verify = function(adminId, notes) {
  this.verificationStatus = 'verified';
  this.verifiedBy = adminId;
  this.verificationDate = new Date();
  if (notes) this.notes = notes;
  return this.save();
};

// Send verification email
await sendBankAccountStatusEmail(user.email, {
  status: 'verified',
  accountName,
  bankName,
  accountNumber,
  verificationDate,
  verifiedBy: admin.username
});
```

---

### **Admin Reject Account**

```http
POST /api/bank/admin/accounts/:id/reject
Content-Type: application/json
Authorization: Bearer {adminToken}
```

**Request:**
```json
{
  "reason": "Document is not clear. Please upload a better quality image."
}
```

**Backend Processing:**
```javascript
await bankAccount.reject(req.admin.id, reason);

// Model method:
bankAccountSchema.methods.reject = function(adminId, reason) {
  this.verificationStatus = 'rejected';
  this.verifiedBy = adminId;
  this.verificationDate = new Date();
  this.rejectionReason = reason;
  return this.save();
};

// Send rejection email
await sendBankAccountStatusEmail(user.email, {
  status: 'rejected',
  accountName,
  bankName,
  accountNumber,
  rejectionReason: reason,
  verifiedBy: admin.username
});
```

---

## **Email Notifications**

### **1. Submission Email**
**Trigger**: When user creates new bank account  
**Function**: `sendBankAccountEmail(email, data)`  
**Content**:
- Account submission confirmation
- Account details (bank name, account number, document type)
- Submission date
- Next steps (pending admin verification)

### **2. Verification Email**
**Trigger**: When admin verifies account  
**Function**: `sendBankAccountStatusEmail(email, { status: 'verified', ... })`  
**Content**:
- Verification success message
- Account details
- Verification date
- Verified by (admin username)
- Admin notes (if any)

### **3. Rejection Email**
**Trigger**: When admin rejects account  
**Function**: `sendBankAccountStatusEmail(email, { status: 'rejected', ... })`  
**Content**:
- Rejection notification
- Account details
- Rejection reason
- Instructions to edit and resubmit
- Verified by (admin username)

---

## **Database Schema**

### **BankAccount Model**

```javascript
{
  _id: ObjectId,
  userId: ObjectId (ref: 'User', required, indexed),
  bankName: String (required),
  accountNumber: String (required, unique, indexed),
  accountName: String (required),
  associatedPhoneNumber: String (required),
  documentType: String (enum: ['license', 'citizenship', 'passport'], required),
  documentNumber: String (required),
  documentImage: String (required),
  verificationStatus: String (enum: ['pending', 'verified', 'rejected', 'under_review'], default: 'pending', indexed),
  verifiedBy: ObjectId (ref: 'Admin'),
  verificationDate: Date,
  rejectionReason: String,
  isPrimary: Boolean (default: false, indexed),
  isActive: Boolean (default: true, indexed),
  notes: String,
  lastModifiedBy: ObjectId (ref: 'User'),
  createdAt: Date,
  updatedAt: Date
}
```

**Indexes:**
```javascript
// Compound indexes for efficient queries
{ userId: 1, isActive: 1 }
{ userId: 1, verificationStatus: 1 }
{ userId: 1, isPrimary: 1 }
{ accountNumber: 1 } (unique)
```

**Model Methods:**
```javascript
// Verify account
bankAccountSchema.methods.verify = function(adminId, notes) { ... }

// Reject account
bankAccountSchema.methods.reject = function(adminId, reason) { ... }
```

**Pre-save Hooks:**
```javascript
// Ensure only one primary account per user
bankAccountSchema.pre('save', async function(next) {
  if (this.isPrimary && this.isModified('isPrimary')) {
    await this.constructor.updateMany(
      { userId: this.userId, _id: { $ne: this._id } },
      { isPrimary: false }
    );
  }
  next();
});
```

---

## **Security Features**

### **Authentication**
- All endpoints require JWT authentication (`protect` middleware)
- User can only access their own bank accounts
- Admin endpoints require admin role

### **Authorization**
- User ID verification on all operations
- Account ownership validation
- Admin role check for admin endpoints

### **Data Validation**
- Required field validation
- Format validation (account number, phone)
- File type and size validation
- Duplicate account number prevention

### **File Security**
- Secure file upload via presigned URLs
- File type whitelist (images and PDF only)
- Size limit enforcement (10MB)
- Automatic cleanup of old documents on update/delete

---

## **Error Codes Summary**

| Error Code | HTTP Status | Description |
|------------|-------------|-------------|
| `REQUIRED_FIELDS_MISSING` | 400 | Missing required fields |
| `DOCUMENT_REQUIRED` | 400 | Document image not provided |
| `DUPLICATE_ACCOUNT` | 400 | Account number already exists |
| `INVALID_ACCOUNT_NUMBER` | 400 | Invalid account number format |
| `INVALID_PHONE` | 400 | Invalid phone number format |
| `ACCOUNT_NOT_FOUND` | 404 | Bank account not found |
| `USER_NOT_FOUND` | 404 | User not found |
| `UNAUTHORIZED` | 401 | Not authenticated |
| `FORBIDDEN` | 403 | Not authorized (admin only) |
| `FILE_TOO_LARGE` | 400 | File exceeds 10MB limit |
| `INVALID_FILE_TYPE` | 400 | File type not allowed |
| `SERVER_ERROR` | 500 | Internal server error |

---

## **API Endpoints Summary**

### **User Endpoints**

| Endpoint | Method | Auth | Purpose |
|----------|--------|------|---------|
| `/api/bank/accounts` | POST | Yes | Create bank account |
| `/api/bank/accounts` | GET | Yes | Get user's bank accounts |
| `/api/bank/accounts/:id` | GET | Yes | Get single account |
| `/api/bank/accounts/:id` | PUT | Yes | Update bank account |
| `/api/bank/accounts/:id` | DELETE | Yes | Soft delete account |

### **Admin Endpoints**

| Endpoint | Method | Auth | Purpose |
|----------|--------|------|---------|
| `/api/bank/admin/accounts` | GET | Admin | Get all accounts (filtered) |
| `/api/bank/admin/accounts/:id` | GET | Admin | Get account details |
| `/api/bank/admin/accounts/:id/verify` | POST | Admin | Verify account |
| `/api/bank/admin/accounts/:id/reject` | POST | Admin | Reject account |
| `/api/bank/admin/accounts/:id/status` | PUT | Admin | Update status |
| `/api/bank/admin/accounts/:id` | DELETE | Admin | Permanently delete |
| `/api/bank/admin/stats` | GET | Admin | Get statistics |

---

## **Complete Flow Diagrams**

### **Add Bank Account Flow**

```
┌──────────────────────────────────────────────────────────────┐
│ STEP 1: Bank Details                                         │
├──────────────────────────────────────────────────────────────┤
│ Frontend: Enter bank info, document type, phone             │
│ Validation: Required fields, formats                        │
│ NO API CALL - State updated only                            │
│ State: bankName, accountNumber, accountName, etc.           │
└──────────────────────────────────────────────────────────────┘
                            ↓
┌──────────────────────────────────────────────────────────────┐
│ STEP 2: Document Upload                                      │
├──────────────────────────────────────────────────────────────┤
│ Frontend: Select file (Image/PDF, max 10MB)                 │
│ Upload: Presigned URL upload to MinIO                       │
│ Progress: Track upload progress (0-100%)                    │
│ State: documentFile, documentUpload (publicUrl, key)        │
└──────────────────────────────────────────────────────────────┘
                            ↓
┌──────────────────────────────────────────────────────────────┐
│ STEP 3: Review & Submit                                      │
├──────────────────────────────────────────────────────────────┤
│ Frontend: Display all data for review                       │
│ POST /api/bank/accounts                                     │
│ {                                                            │
│   bankName, accountNumber, accountName,                     │
│   associatedPhoneNumber, documentType,                      │
│   documentNumber, documentImageUrl, documentImage,          │
│   isPrimary                                                  │
│ }                                                            │
│ Backend: Validate → Check duplicates → Create account       │
│ Backend: Send submission email                              │
│ Response: { success: true, data: {...} }                   │
│ Frontend: Show success → Refresh list → Close modal         │
└──────────────────────────────────────────────────────────────┘
```

---

### **Edit Bank Account Flow**

```
┌──────────────────────────────────────────────────────────────┐
│ EDIT BANK ACCOUNT (Rejected accounts only)                  │
├──────────────────────────────────────────────────────────────┤
│ Frontend: Load existing data into form                      │
│ User: Modify allowed fields, upload new document (optional) │
│ PUT /api/bank/accounts/:id                                  │
│ FormData: { bankName, accountName, phone, ... }            │
│                                                              │
│ Backend: Find account → Verify ownership                    │
│ Backend: Reset status to 'pending' if was 'rejected'       │
│ Backend: Delete old document if new uploaded               │
│ Backend: Update account                                     │
│                                                              │
│ Response: { success: true, data: {...} }                   │
│ Frontend: Show success → Refresh list → Close modal         │
└──────────────────────────────────────────────────────────────┘
```

---

### **Admin Verification Flow**

```
┌──────────────────────────────────────────────────────────────┐
│ ADMIN VERIFICATION                                           │
├──────────────────────────────────────────────────────────────┤
│ Admin: View pending accounts                                │
│ Admin: Review document, verify details                      │
│                                                              │
│ APPROVE:                                                     │
│ POST /api/bank/admin/accounts/:id/verify                   │
│ { notes: "Verified successfully" }                         │
│ Backend: Set status='verified', verifiedBy, date           │
│ Backend: Send verification email to user                    │
│                                                              │
│ REJECT:                                                      │
│ POST /api/bank/admin/accounts/:id/reject                   │
│ { reason: "Document unclear" }                             │
│ Backend: Set status='rejected', rejectionReason            │
│ Backend: Send rejection email to user                       │
│                                                              │
│ User: Receives email notification                           │
│ User: Can edit and resubmit if rejected                     │
└──────────────────────────────────────────────────────────────┘
```

---

## **Key Technical Points**

1. **3-Step Wizard**: Progressive disclosure reduces cognitive load
2. **Presigned Upload**: Secure file upload without backend processing
3. **Document Verification**: KYC compliance with admin approval workflow
4. **Primary Account**: Only one primary account per user (enforced by model hook)
5. **Soft Delete**: Accounts are marked inactive, not permanently deleted
6. **Status Reset**: Rejected accounts reset to pending when edited
7. **Email Notifications**: Automated emails for all status changes
8. **Account Masking**: Account numbers displayed with last 4 digits only
9. **Duplicate Prevention**: Unique constraint on account number
10. **Ownership Validation**: Users can only access their own accounts
11. **Document Cleanup**: Old documents deleted when new ones uploaded
12. **Pagination Support**: Efficient loading of large account lists
13. **Status Filtering**: Filter accounts by verification status
14. **Admin Audit Trail**: Track who verified/rejected accounts

---

This documentation provides the complete technical flow for bank account management with exact payloads, responses, and implementation details! 🎯
