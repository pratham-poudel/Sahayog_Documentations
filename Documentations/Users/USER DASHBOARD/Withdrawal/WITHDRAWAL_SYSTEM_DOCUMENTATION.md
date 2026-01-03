# Withdrawal System - Complete Technical Documentation

## **Overview**
The withdrawal system allows campaign creators to withdraw funds from their campaigns to verified bank accounts. The system features a **comprehensive workflow** with intelligent validation, security measures, and a multi-stage approval process. Withdrawals are available for both active and completed campaigns with different rules for each.

---

## **Key Features**

1. **Flexible Withdrawal Rules**: Different minimum amounts for active vs. ended campaigns
2. **Dual Approval System**: Employee department approval + Admin transaction processing
3. **Security Verification**: Turnstile CAPTCHA + Rate limiting on financial operations
4. **Real-time Balance Tracking**: Available amount, withdrawn amount, pending withdrawals
5. **Comprehensive Validation**: Campaign eligibility, bank account verification, balance checks
6. **Email Notifications**: Automated emails for submission and status updates
7. **Pagination Support**: Efficient loading of withdrawal requests and eligible campaigns
8. **Status Tracking**: 6-stage status workflow (pending → approved → processing → completed/failed/rejected)

---

## **Withdrawal Rules**

### **Active Campaigns**
- **Minimum Campaign Balance**: NPR 10,000 required for withdrawal
- **Minimum Withdrawal Amount**: NPR 1,000 per request
- **Purpose**: Ensures campaign remains viable while allowing partial withdrawals

### **Ended/Completed Campaigns**
- **Minimum Campaign Balance**: NPR 1 (any amount available)
- **Minimum Withdrawal Amount**: NPR 1
- **Purpose**: Allows complete fund clearance after campaign ends

### **Common Rules**
- Must have at least one **verified** bank account
- Cannot have multiple pending/processing requests for the same campaign
- Requested amount cannot exceed available balance
- Available balance = `amountRaised - amountWithdrawn - pendingWithdrawals`

---

## **Withdrawal Lifecycle**

```
┌──────────────────────────────────────────────────────────────────────┐
│ WITHDRAWAL REQUEST LIFECYCLE                                         │
├──────────────────────────────────────────────────────────────────────┤
│ 1. User creates request → Status: PENDING                           │
│    - Campaign balance locked (pendingWithdrawals += amount)         │
│    - Email sent to user confirming submission                       │
│                                                                      │
│ 2. Employee reviews → Status: APPROVED (or REJECTED)                │
│    - Withdrawal Department processes the request                    │
│    - If rejected: pendingWithdrawals unlocked                       │
│                                                                      │
│ 3. Admin processes → Status: PROCESSING                             │
│    - Transaction Department initiates bank transfer                │
│    - Transaction reference generated                                │
│                                                                      │
│ 4. Final status → COMPLETED or FAILED                               │
│    - If COMPLETED:                                                  │
│      * amountWithdrawn += amount                                    │
│      * pendingWithdrawals -= amount                                 │
│      * Email sent confirming successful withdrawal                  │
│    - If FAILED:                                                     │
│      * pendingWithdrawals -= amount (balance restored)              │
│      * Email sent with failure details                              │
└──────────────────────────────────────────────────────────────────────┘
```

**Status Values**:
- `pending`: Awaiting employee department review
- `approved`: Approved by employee, awaiting admin processing
- `processing`: Admin is processing bank transfer
- `completed`: Funds successfully transferred to bank account
- `failed`: Transfer failed, balance restored
- `rejected`: Rejected by employee/admin with reason

---

## **FEATURE 1: View Eligible Campaigns for Withdrawal**

### **Frontend Flow**

#### **Component**: `UserDashboard.jsx` → Withdrawals Tab
#### **Function**: `fetchEligibleCampaigns(page)`
#### **Display**: Cards showing campaigns with withdrawal eligibility

#### **User View**:
- Campaign title and cover image
- Amount raised vs. target amount
- **Available for Withdrawal**: Highlighted balance
- Eligibility status badge
- "Withdraw Funds" button (if eligible)

---

### **API Request**

```http
GET /api/campaigns/my-campaigns?onlyWithdrawal=true&page=1&limit=10
Headers: {
  Authorization: Bearer <JWT_TOKEN>
}
```

#### **Query Parameters**:
- `onlyWithdrawal=true`: Filter only campaigns eligible for withdrawal
- `page`: Current page number (default: 1)
- `limit`: Items per page (default: 10)

---

### **Backend Route**

```javascript
// In campaignRoutes.js
router.get('/my-campaigns', protect, getCampaigns);
```

#### **Middleware Stack**:
1. **protect**: JWT authentication middleware

---

### **Backend Processing**

#### **Controller**: Campaign controller (implied)

**Eligibility Logic**:
```javascript
// A campaign is eligible for withdrawal if:
1. creator === current user
2. status === 'active' OR 'completed'
3. availableForWithdrawal > 0
4. For active campaigns: availableForWithdrawal >= 10000
5. For ended campaigns: availableForWithdrawal >= 1
```

**Response Format**:
```json
{
  "success": true,
  "data": [
    {
      "_id": "campaign_id_123",
      "title": "Help Build Community Center",
      "coverImage": "https://...",
      "targetAmount": 500000,
      "amountRaised": 350000,
      "amountWithdrawn": 100000,
      "pendingWithdrawals": 50000,
      "availableForWithdrawal": 200000,
      "isWithdrawalEligible": true,
      "withdrawalPercentage": 40,
      "status": "active",
      "endDate": "2026-03-01T00:00:00.000Z"
    }
  ],
  "pagination": {
    "total": 5,
    "totalPages": 1,
    "page": 1,
    "limit": 10
  }
}
```

---

## **FEATURE 2: Get Withdrawal Summary**

### **Frontend Flow**

#### **Component**: `UserDashboard.jsx`
#### **Function**: `initiateWithdrawal(campaign)`
#### **Purpose**: Fetch campaign details, bank accounts, and withdrawal rules before creating request

---

### **API Request**

```http
GET /api/withdrawals/campaign/:campaignId/summary
Headers: {
  Authorization: Bearer <JWT_TOKEN>
}
```

---

### **Backend Route**

```javascript
router.get('/campaign/:campaignId/summary', protect, getWithdrawalSummary);
```

#### **Middleware Stack**:
1. **protect**: JWT authentication middleware

---

### **Backend Processing**

#### **Controller**: `withdrawalController.getWithdrawalSummary`

**Processing Steps**:
1. Fetch campaign by ID
2. Verify user is campaign creator
3. Get user's verified bank accounts
4. Get pending withdrawal requests for campaign
5. Calculate campaign end status
6. Return comprehensive summary with withdrawal rules

**Response Format**:
```json
{
  "success": true,
  "data": {
    "campaign": {
      "id": "campaign_id_123",
      "title": "Help Build Community Center",
      "targetAmount": 500000,
      "amountRaised": 350000,
      "amountWithdrawn": 100000,
      "pendingWithdrawals": 50000,
      "availableForWithdrawal": 200000,
      "isWithdrawalEligible": true,
      "withdrawalPercentage": 40,
      "isCampaignEnded": false
    },
    "verifiedBankAccounts": [
      {
        "_id": "bank_id_456",
        "bankName": "Nepal Bank Limited",
        "accountNumber": "1234567890123456",
        "accountName": "John Doe",
        "documentType": "citizenship",
        "isPrimary": true
      }
    ],
    "pendingRequests": [
      {
        "_id": "request_id_789",
        "requestedAmount": 50000,
        "status": "pending",
        "createdAt": "2026-01-01T10:00:00.000Z",
        "bankAccount": {
          "bankName": "Nepal Bank Limited",
          "accountNumber": "1234567890123456"
        }
      }
    ],
    "withdrawalRules": {
      "minimumAmount": 10000,
      "processingTime": "3-5 business days",
      "processingFee": 0,
      "note": "Campaign is active - minimum NPR 10,000 required for withdrawal"
    }
  }
}
```

---

## **FEATURE 3: Create Withdrawal Request**

### **Frontend Flow**

#### **Component**: `UserDashboard.jsx` → Withdrawal Modal
#### **Function**: `handleWithdrawalSubmit(e)`
#### **User Actions**:
1. Click "Withdraw Funds" on eligible campaign
2. Modal opens with withdrawal summary
3. Complete Turnstile CAPTCHA
4. Select verified bank account from dropdown
5. Enter withdrawal amount (respecting minimum)
6. Enter withdrawal reason (max 500 characters)
7. Click "Submit Withdrawal Request"

#### **Client-Side Validation**:
```javascript
// Required fields
- campaignId: Must be provided
- bankAccountId: Must select a verified account
- amount: Must be number, >= minimum, <= available
- reason: Must not be empty, max 500 characters
- turnstileToken: Must be completed

// Amount validation
- Active campaigns: amount >= 1000
- Ended campaigns: amount >= 1
- Cannot exceed availableForWithdrawal
```

---

### **API Request**

```http
POST /api/withdrawals/request
Headers: {
  Authorization: Bearer <JWT_TOKEN>
  Content-Type: application/json
}
```

#### **Request Payload**:
```json
{
  "campaignId": "campaign_id_123",
  "bankAccountId": "bank_id_456",
  "requestedAmount": 50000,
  "reason": "Need funds to purchase construction materials for the community center",
  "withdrawalType": "partial",
  "turnstileToken": "0.AQAAAAAAAAABC..."
}
```

#### **Field Descriptions**:
- **campaignId**: ID of campaign to withdraw from
- **bankAccountId**: ID of verified bank account to receive funds
- **requestedAmount**: Amount to withdraw (number)
- **reason**: Purpose of withdrawal (string, max 500 chars)
- **withdrawalType**: "partial" or "full" (optional, defaults to "partial")
- **turnstileToken**: Cloudflare Turnstile verification token

---

### **Backend Route**

```javascript
router.post('/request', 
    protect,                 // JWT authentication
    withdrawalLimiter,       // Rate limiting for financial operations
    turnstileMiddleware,     // Security verification
    createWithdrawalRequest  // Controller function
);
```

#### **Middleware Stack**:
1. **protect**: Validates JWT token and authenticates user
2. **withdrawalLimiter**: Rate limits withdrawal requests (e.g., 10 requests per hour per user)
3. **turnstileMiddleware**: Validates Turnstile token from request body
4. **createWithdrawalRequest**: Main controller processing

---

### **Backend Processing**

#### **Controller**: `withdrawalController.createWithdrawalRequest`

**Processing Steps**:

**1. Campaign Validation:**
```javascript
// Checks:
- Campaign exists
- User is campaign creator
- Campaign status is active or completed
```

**2. Campaign End Status Check:**
```javascript
const isCampaignEnded = campaign.status === 'completed' || 
                        new Date(campaign.endDate) < new Date();

const minimumAmount = isCampaignEnded ? 1 : 10000;
```

**3. Balance Validation:**
```javascript
// Checks:
- availableForWithdrawal >= minimumAmount (10000 for active, 1 for ended)
- requestedAmount <= availableForWithdrawal
- requestedAmount >= minimum request amount (1000 for active, 1 for ended)
```

**4. Bank Account Validation:**
```javascript
// Checks:
- Bank account exists
- Belongs to user
- Verification status === 'verified'
- isActive === true
```

**5. Duplicate Request Check:**
```javascript
// Checks for existing requests with:
- Same campaign
- Same creator
- Status: pending OR processing
// If exists → reject new request
```

**6. Actual Available Balance:**
```javascript
// Calculate considering other pending requests:
const pendingWithdrawals = await WithdrawalRequest.find({
  campaign: campaignId,
  status: { $in: ['pending', 'processing'] }
});

const totalPending = pendingWithdrawals.reduce((sum, req) => 
  sum + (req.requestedAmount || 0), 0
);

const actualAvailable = campaign.availableForWithdrawal - totalPending;

// Validate requested amount doesn't exceed actual available
```

**7. Create Withdrawal Request:**
```javascript
const withdrawalRequest = new WithdrawalRequest({
  campaign: campaignId,
  creator: userId,
  bankAccount: bankAccountId,
  requestedAmount,
  availableAmount: campaign.availableForWithdrawal,
  reason,
  withdrawalType: withdrawalType || 'partial'
});

await withdrawalRequest.save();
```

**8. Update Campaign:**
```javascript
// Lock the requested amount in pending withdrawals
campaign.pendingWithdrawals += requestedAmount;
campaign.withdrawalRequests.push(withdrawalRequest._id);
await campaign.save();
```

**9. Send Email Notification:**
```javascript
await sendWithdrawalRequestEmail(
  user.email,
  user.name,
  {
    campaignTitle: campaign.title,
    requestedAmount,
    bankAccount: bankAccount.accountNumber,
    submittedDate: new Date()
  }
);
```

**Success Response**:
```json
{
  "success": true,
  "message": "Withdrawal request submitted successfully",
  "data": {
    "_id": "request_id_789",
    "campaign": {
      "_id": "campaign_id_123",
      "title": "Help Build Community Center",
      "targetAmount": 500000,
      "amountRaised": 350000
    },
    "creator": "user_id_456",
    "bankAccount": {
      "_id": "bank_id_456",
      "bankName": "Nepal Bank Limited",
      "accountNumber": "1234567890123456",
      "accountName": "John Doe"
    },
    "requestedAmount": 50000,
    "availableAmount": 200000,
    "withdrawalType": "partial",
    "reason": "Need funds to purchase construction materials...",
    "status": "pending",
    "createdAt": "2026-01-03T10:00:00.000Z",
    "updatedAt": "2026-01-03T10:00:00.000Z"
  }
}
```

**Error Responses**:

**Campaign Not Found:**
```json
{
  "success": false,
  "message": "Campaign not found"
}
```

**Not Authorized:**
```json
{
  "success": false,
  "message": "Not authorized"
}
```

**Insufficient Balance:**
```json
{
  "success": false,
  "message": "Minimum NPR 10,000 required for withdrawal from active campaigns",
  "availableAmount": 5000,
  "campaignEnded": false
}
```

**Amount Exceeds Available:**
```json
{
  "success": false,
  "message": "Requested amount exceeds available balance",
  "availableAmount": 200000
}
```

**Bank Account Invalid:**
```json
{
  "success": false,
  "message": "Bank account must be verified and belong to you"
}
```

**Existing Pending Request:**
```json
{
  "success": false,
  "message": "You already have a pending withdrawal request for this campaign",
  "existingRequest": {
    "_id": "request_id_789",
    "status": "pending",
    "requestedAmount": 50000,
    "createdAt": "2026-01-01T10:00:00.000Z"
  }
}
```

---

## **FEATURE 4: View My Withdrawal Requests**

### **Frontend Flow**

#### **Component**: `UserDashboard.jsx` → Withdrawals Tab
#### **Function**: `fetchWithdrawals(page)`
#### **Display**: Table/Cards showing withdrawal request history

#### **User View**:
- Request date
- Campaign title with cover image
- Requested amount
- Bank account details (masked)
- Status badge with color coding
- Processing time elapsed (for pending/processing)
- Action buttons based on status

---

### **API Request**

```http
GET /api/withdrawals/my-requests?page=1&limit=10&status=pending
Headers: {
  Authorization: Bearer <JWT_TOKEN>
}
```

#### **Query Parameters**:
- `page`: Current page number (default: 1)
- `limit`: Items per page (default: 10)
- `status`: Filter by status (optional: pending/approved/processing/completed/rejected/failed)

---

### **Backend Route**

```javascript
router.get('/my-requests', protect, getMyWithdrawalRequests);
```

#### **Middleware Stack**:
1. **protect**: JWT authentication middleware

---

### **Backend Processing**

#### **Controller**: `withdrawalController.getMyWithdrawalRequests`

**Processing Steps**:
1. Build query with user ID and optional status filter
2. Fetch paginated withdrawal requests
3. Populate campaign, bank account, and admin details
4. Calculate summary statistics from ALL user withdrawals (not just current page)
5. Return paginated data with summary

**Response Format**:
```json
{
  "success": true,
  "data": [
    {
      "_id": "request_id_789",
      "campaign": {
        "_id": "campaign_id_123",
        "title": "Help Build Community Center",
        "targetAmount": 500000,
        "amountRaised": 350000,
        "coverImage": "https://..."
      },
      "bankAccount": {
        "_id": "bank_id_456",
        "bankName": "Nepal Bank Limited",
        "accountNumber": "1234567890123456",
        "accountName": "John Doe"
      },
      "requestedAmount": 50000,
      "availableAmount": 200000,
      "withdrawalType": "partial",
      "reason": "Need funds for construction materials",
      "status": "pending",
      "adminResponse": {
        "reviewedBy": null,
        "reviewedAt": null,
        "comments": null,
        "action": null
      },
      "processingDetails": {
        "processedBy": null,
        "processedAt": null,
        "transactionReference": null,
        "processingFee": 0,
        "finalAmount": null
      },
      "createdAt": "2026-01-01T10:00:00.000Z",
      "updatedAt": "2026-01-01T10:00:00.000Z",
      "processingTimeElapsed": "2 days"
    }
  ],
  "pagination": {
    "total": 15,
    "pages": 2,
    "page": 1,
    "limit": 10
  },
  "summary": {
    "totalWithdrawn": 150000,
    "pendingCount": 3
  }
}
```

#### **Summary Statistics Explanation**:
- **totalWithdrawn**: Sum of all completed withdrawal amounts for this user
- **pendingCount**: Count of all requests with status = 'pending' for this user
- These are calculated from ALL user's withdrawals, not just the paginated results

---

## **FEATURE 5: Get Withdrawal Request Details**

### **Frontend Flow**

#### **Component**: `UserDashboard.jsx`
#### **Purpose**: View detailed information about a specific withdrawal request
#### **Trigger**: Click on withdrawal request card/row

---

### **API Request**

```http
GET /api/withdrawals/request/:requestId
Headers: {
  Authorization: Bearer <JWT_TOKEN>
}
```

---

### **Backend Route**

```javascript
router.get('/request/:requestId', protect, getWithdrawalRequestDetails);
```

#### **Middleware Stack**:
1. **protect**: JWT authentication middleware

---

### **Backend Processing**

#### **Controller**: `withdrawalController.getWithdrawalRequestDetails`

**Processing Steps**:
1. Fetch withdrawal request by ID
2. Populate campaign, bank account, admin, and processing details
3. Verify user owns this request (or is admin)
4. Return detailed request information

**Response Format**:
```json
{
  "success": true,
  "data": {
    "_id": "request_id_789",
    "campaign": {
      "_id": "campaign_id_123",
      "title": "Help Build Community Center",
      "targetAmount": 500000,
      "amountRaised": 350000,
      "coverImage": "https://...",
      "creator": "user_id_456"
    },
    "creator": "user_id_456",
    "bankAccount": {
      "_id": "bank_id_456",
      "bankName": "Nepal Bank Limited",
      "accountNumber": "1234567890123456",
      "accountName": "John Doe"
    },
    "requestedAmount": 50000,
    "availableAmount": 200000,
    "withdrawalType": "partial",
    "reason": "Need funds for construction materials",
    "status": "processing",
    "employeeProcessedBy": {
      "employeeId": "employee_id_123",
      "employeeName": "Jane Smith",
      "employeeDesignation": "Withdrawal Officer",
      "processedAt": "2026-01-02T10:00:00.000Z",
      "action": "approved",
      "notes": "Documents verified, approved for processing"
    },
    "adminResponse": {
      "reviewedBy": {
        "_id": "admin_id_456",
        "username": "admin_john"
      },
      "reviewedAt": "2026-01-03T09:00:00.000Z",
      "comments": "Bank transfer initiated",
      "action": "processing"
    },
    "processingDetails": {
      "processedBy": {
        "_id": "admin_id_456",
        "username": "admin_john"
      },
      "processedAt": "2026-01-03T09:00:00.000Z",
      "transactionReference": "TXN-2026-01-03-789",
      "processingFee": 0,
      "finalAmount": 50000
    },
    "createdAt": "2026-01-01T10:00:00.000Z",
    "updatedAt": "2026-01-03T09:00:00.000Z",
    "processingTimeElapsed": "2 days"
  }
}
```

---

## **ADMIN FEATURE: Get All Withdrawal Requests**

### **Purpose**
Admin panel feature to view and manage all withdrawal requests across all users and campaigns.

---

### **API Request**

```http
GET /api/withdrawals/admin/all?page=1&limit=10&status=pending&search=community&startDate=2026-01-01&endDate=2026-01-31
Headers: {
  Cookie: adminToken=<JWT_TOKEN>
}
```

#### **Query Parameters**:
- `page`: Current page number (default: 1)
- `limit`: Items per page (default: 10)
- `status`: Filter by status (optional)
- `search`: Search in campaign title, user name, or bank account (optional)
- `startDate`: Filter requests created after this date (optional)
- `endDate`: Filter requests created before this date (optional)

---

### **Backend Route**

```javascript
router.get('/admin/all', 
    adminAuth,      // Admin authentication via cookies
    adminLimiter,   // Rate limiting for admin operations
    getAllWithdrawalRequests
);
```

#### **Middleware Stack**:
1. **adminAuth**: Validates admin JWT token from cookies
2. **adminLimiter**: Rate limits admin operations
3. **getAllWithdrawalRequests**: Controller function

---

### **Backend Processing**

#### **Controller**: `withdrawalController.getAllWithdrawalRequests`

**Processing Steps**:
1. Build comprehensive query with filters
2. Apply date range filter if provided
3. Fetch requests with comprehensive populated data
4. Apply search filter in memory (campaign title, user name, bank name)
5. Calculate status-based statistics
6. Return paginated data with stats

**Response Format**:
```json
{
  "success": true,
  "data": [
    {
      "_id": "request_id_789",
      "campaign": {
        "_id": "campaign_id_123",
        "title": "Help Build Community Center",
        "creator": "user_id_456",
        "targetAmount": 500000,
        "amountRaised": 350000,
        "coverImage": "https://..."
      },
      "creator": {
        "_id": "user_id_456",
        "name": "John Doe",
        "email": "john@example.com",
        "phone": "9812345678",
        "bio": "Community organizer",
        "profilePicture": "https://...",
        "createdAt": "2025-06-01T00:00:00.000Z"
      },
      "bankAccount": {
        "_id": "bank_id_456",
        "bankName": "Nepal Bank Limited",
        "accountNumber": "1234567890123456",
        "accountName": "John Doe",
        "associatedPhoneNumber": "9812345678",
        "documentType": "citizenship",
        "documentNumber": "12-34-56-78901",
        "verificationStatus": "verified",
        "verificationDate": "2025-12-01T00:00:00.000Z",
        "isPrimary": true,
        "isActive": true,
        "documentImage": "https://..."
      },
      "requestedAmount": 50000,
      "availableAmount": 200000,
      "withdrawalType": "partial",
      "reason": "Need funds for construction materials",
      "status": "pending",
      "employeeProcessedBy": {},
      "adminResponse": {},
      "processingDetails": {},
      "createdAt": "2026-01-01T10:00:00.000Z",
      "updatedAt": "2026-01-01T10:00:00.000Z"
    }
  ],
  "stats": {
    "pending": 15,
    "approved": 8,
    "processing": 5,
    "completed": 120,
    "rejected": 12,
    "failed": 3
  },
  "pagination": {
    "total": 163,
    "totalPages": 17,
    "page": 1,
    "limit": 10
  }
}
```

---

## **ADMIN FEATURE: Process Withdrawal Request**

### **Purpose**
Admin panel feature to approve, reject, process, complete, or fail withdrawal requests.

---

### **API Request**

```http
PATCH /api/withdrawals/admin/process/:requestId
Headers: {
  Cookie: adminToken=<JWT_TOKEN>
  Content-Type: application/json
}
```

#### **Request Payload (Approve)**:
```json
{
  "action": "approved",
  "comments": "Verified and approved for processing"
}
```

#### **Request Payload (Processing)**:
```json
{
  "action": "processing",
  "comments": "Bank transfer initiated",
  "transactionReference": "TXN-2026-01-03-789"
}
```

#### **Request Payload (Complete)**:
```json
{
  "action": "completed",
  "comments": "Transfer completed successfully",
  "transactionReference": "TXN-2026-01-03-789",
  "processingFee": 0
}
```

#### **Request Payload (Reject/Fail)**:
```json
{
  "action": "rejected",
  "comments": "Invalid bank account details"
}
```

---

### **Backend Route**

```javascript
router.patch('/admin/process/:requestId', 
    adminAuth,              // Admin authentication
    adminLimiter,           // Rate limiting
    processWithdrawalRequest
);
```

#### **Middleware Stack**:
1. **adminAuth**: Validates admin JWT token from cookies
2. **adminLimiter**: Rate limits admin operations
3. **processWithdrawalRequest**: Controller function

---

### **Backend Processing**

#### **Controller**: `withdrawalController.processWithdrawalRequest`

**Processing Steps**:

**1. Fetch Request:**
```javascript
const request = await WithdrawalRequest.findById(requestId)
  .populate('campaign');

if (!request) {
  return res.status(404).json({ message: 'Withdrawal request not found' });
}
```

**2. Update Status and Details:**

**For APPROVED:**
```javascript
request.status = 'approved';
request.adminResponse = {
  reviewedBy: adminId,
  reviewedAt: new Date(),
  comments: comments,
  action: 'approved'
};
```

**For PROCESSING:**
```javascript
request.status = 'processing';
request.adminResponse.action = 'processing';
request.processingDetails = {
  processedBy: adminId,
  processedAt: new Date(),
  transactionReference: transactionReference,
  processingFee: processingFee || 0,
  finalAmount: request.requestedAmount - (processingFee || 0)
};
```

**For COMPLETED:**
```javascript
// Update request
request.status = 'completed';
request.adminResponse.action = 'completed';
request.processingDetails.finalAmount = request.requestedAmount - (processingFee || 0);

// Update campaign balances
const campaign = request.campaign;
campaign.amountWithdrawn += request.requestedAmount;
campaign.pendingWithdrawals -= request.requestedAmount;
await campaign.save();

// Clear campaign cache
clearSpecificCampaignCache(campaign._id);

// Send success email
await sendWithdrawStatusEmail(
  user.email,
  user.name,
  'completed',
  {
    campaignTitle: campaign.title,
    requestedAmount: request.requestedAmount,
    bankAccount: bankAccount.accountNumber,
    transactionReference: transactionReference
  }
);
```

**For REJECTED:**
```javascript
// Update request
request.status = 'rejected';
request.adminResponse = {
  reviewedBy: adminId,
  reviewedAt: new Date(),
  comments: comments,
  action: 'rejected'
};

// Restore campaign balance (unlock pending amount)
const campaign = request.campaign;
campaign.pendingWithdrawals -= request.requestedAmount;
await campaign.save();

// Send rejection email
await sendWithdrawStatusEmail(
  user.email,
  user.name,
  'rejected',
  {
    campaignTitle: campaign.title,
    requestedAmount: request.requestedAmount,
    rejectionReason: comments
  }
);
```

**For FAILED:**
```javascript
// Update request
request.status = 'failed';
request.adminResponse.action = 'failed';

// Restore campaign balance
const campaign = request.campaign;
campaign.pendingWithdrawals -= request.requestedAmount;
await campaign.save();

// Send failure email
await sendWithdrawStatusEmail(
  user.email,
  user.name,
  'failed',
  {
    campaignTitle: campaign.title,
    requestedAmount: request.requestedAmount,
    failureReason: comments
  }
);
```

**Success Response**:
```json
{
  "success": true,
  "message": "Withdrawal request completed successfully",
  "data": {
    "_id": "request_id_789",
    "status": "completed",
    "adminResponse": {
      "reviewedBy": "admin_id_456",
      "reviewedAt": "2026-01-03T09:00:00.000Z",
      "comments": "Transfer completed successfully",
      "action": "completed"
    },
    "processingDetails": {
      "processedBy": "admin_id_456",
      "processedAt": "2026-01-03T09:00:00.000Z",
      "transactionReference": "TXN-2026-01-03-789",
      "processingFee": 0,
      "finalAmount": 50000
    }
  }
}
```

---

## **Database Schema**

### **WithdrawalRequest Model**

```javascript
{
  campaign: {
    type: ObjectId,
    ref: 'Campaign',
    required: true,
    index: true
  },
  creator: {
    type: ObjectId,
    ref: 'User',
    required: true,
    index: true
  },
  bankAccount: {
    type: ObjectId,
    ref: 'BankAccount',
    required: true,
    // Validation: must be verified, active, and belong to creator
  },
  requestedAmount: {
    type: Number,
    required: true,
    min: 1
  },
  availableAmount: {
    type: Number,
    required: true
    // Snapshot of campaign's availableForWithdrawal at request time
  },
  withdrawalType: {
    type: String,
    enum: ['full', 'partial'],
    default: 'partial'
  },
  reason: {
    type: String,
    required: true,
    maxlength: 500
  },
  status: {
    type: String,
    enum: ['pending', 'approved', 'rejected', 'processing', 'completed', 'failed'],
    default: 'pending',
    index: true
  },
  
  // Employee department processing (Withdrawal Department)
  employeeProcessedBy: {
    employeeId: ObjectId,
    employeeName: String,
    employeeDesignation: String,
    processedAt: Date,
    action: String, // 'approved' or 'rejected'
    notes: String
  },
  
  // Admin processing (Transaction Department)
  adminResponse: {
    reviewedBy: ObjectId,
    reviewedAt: Date,
    comments: String,
    action: String // 'approved', 'rejected', 'processing', 'completed', 'failed'
  },
  
  // Final processing details
  processingDetails: {
    processedBy: ObjectId,
    processedAt: Date,
    transactionReference: String,
    processingFee: Number,
    finalAmount: Number
  },
  
  timestamps: true // createdAt, updatedAt
}
```

### **Database Indexes**

```javascript
// Compound index for status-based queries with sorting (CRITICAL for pagination)
{ status: 1, createdAt: -1 }

// Compound indexes for filtering
{ campaign: 1, status: 1 }
{ creator: 1, status: 1, createdAt: -1 }

// Transaction reference search
{ 'processingDetails.transactionReference': 1 }

// Employee tracking
{ 'employeeProcessedBy.employeeId': 1 }
{ 'processingDetails.processedBy': 1 }

// Multi-status queries
{ status: 1, 'processingDetails.processedAt': -1 }
```

---

## **Campaign Schema Updates**

### **Withdrawal-Related Fields**

```javascript
{
  amountWithdrawn: {
    type: Number,
    default: 0
    // Total amount successfully withdrawn
  },
  pendingWithdrawals: {
    type: Number,
    default: 0
    // Total amount in pending/processing withdrawal requests
  },
  withdrawalRequests: [{
    type: ObjectId,
    ref: 'WithdrawalRequest'
  }]
}
```

### **Virtual Fields**

```javascript
// Available amount for withdrawal
availableForWithdrawal: amountRaised - amountWithdrawn - pendingWithdrawals

// Withdrawal eligibility
isWithdrawalEligible: {
  - For active campaigns: availableForWithdrawal >= 10000
  - For ended campaigns: availableForWithdrawal >= 1
}

// Withdrawal percentage
withdrawalPercentage: (amountWithdrawn / amountRaised) * 100
```

---

## **Security Features**

### **1. Turnstile CAPTCHA Verification**
```javascript
// Applied to withdrawal request creation
router.post('/request', 
    protect, 
    withdrawalLimiter, 
    turnstileMiddleware,  // ← Security verification
    createWithdrawalRequest
);
```

**Purpose**: Prevents automated abuse and bot attacks on financial operations

---

### **2. Rate Limiting**
```javascript
// Different limits for users and admins
- withdrawalLimiter: For user withdrawal requests (e.g., 10 per hour)
- adminLimiter: For admin processing operations (e.g., 100 per hour)
```

**Purpose**: Prevents abuse and ensures system stability

---

### **3. JWT Authentication**
```javascript
// User routes
router.post('/request', protect, ...);  // JWT from Authorization header

// Admin routes
router.patch('/admin/process/:requestId', adminAuth, ...);  // JWT from cookies
```

**Purpose**: Ensures only authenticated users/admins can access endpoints

---

### **4. Authorization Checks**
```javascript
// Campaign ownership
if (campaign.creator.toString() !== userId) {
  return res.status(403).json({ message: 'Not authorized' });
}

// Bank account ownership
if (bankAccount.userId.toString() !== userId) {
  return res.status(403).json({ message: 'Bank account must belong to you' });
}

// Withdrawal request ownership
if (request.creator.toString() !== userId && req.user.role !== 'admin') {
  return res.status(403).json({ message: 'Not authorized' });
}
```

**Purpose**: Ensures users can only access their own data

---

### **5. Bank Account Validation**
```javascript
// Only verified, active bank accounts allowed
const bankAccount = await BankAccount.findById(bankAccountId);
if (!bankAccount || 
    bankAccount.userId.toString() !== userId || 
    bankAccount.verificationStatus !== 'verified' || 
    !bankAccount.isActive) {
  return res.status(400).json({ 
    message: 'Bank account must be verified and belong to you' 
  });
}
```

**Purpose**: Ensures funds go to legitimate, verified bank accounts

---

### **6. Duplicate Request Prevention**
```javascript
// Check for existing pending/processing requests
const existingPendingRequest = await WithdrawalRequest.findOne({
  campaign: campaignId,
  creator: userId,
  status: { $in: ['pending', 'processing'] }
});

if (existingPendingRequest) {
  return res.status(400).json({ 
    message: 'You already have a pending withdrawal request for this campaign' 
  });
}
```

**Purpose**: Prevents balance manipulation and duplicate withdrawals

---

### **7. Balance Locking Mechanism**
```javascript
// When request is created:
campaign.pendingWithdrawals += requestedAmount;  // Lock the amount

// When request is completed:
campaign.amountWithdrawn += requestedAmount;      // Move to withdrawn
campaign.pendingWithdrawals -= requestedAmount;   // Unlock

// When request is rejected/failed:
campaign.pendingWithdrawals -= requestedAmount;   // Unlock (restore balance)
```

**Purpose**: Prevents over-withdrawal and ensures balance integrity

---

### **8. Cache Invalidation**
```javascript
// Clear campaign cache after balance changes
clearSpecificCampaignCache(campaign._id);
```

**Purpose**: Ensures users always see accurate, up-to-date balance information

---

## **Email Notifications**

### **1. Withdrawal Request Submitted**
**Trigger**: When user creates withdrawal request  
**Recipient**: Campaign creator (user)  
**Content**:
- Campaign title
- Requested amount
- Bank account (masked)
- Submission date
- Expected processing time

---

### **2. Withdrawal Status Update**
**Trigger**: When admin updates status to completed/rejected/failed  
**Recipient**: Campaign creator (user)  
**Content**:

**For Completed:**
- Campaign title
- Withdrawn amount
- Bank account
- Transaction reference
- Expected deposit date

**For Rejected:**
- Campaign title
- Requested amount
- Rejection reason
- Next steps (edit bank account, contact support)

**For Failed:**
- Campaign title
- Requested amount
- Failure reason
- Balance restored notice
- Next steps (retry, contact support)

---

## **Frontend Components**

### **1. Withdrawal Tab (UserDashboard.jsx)**
**Location**: `/dashboard?tab=withdrawals`  
**Features**:
- View eligible campaigns for withdrawal
- Pagination for eligible campaigns list
- Summary cards (total withdrawn, pending requests)
- Withdrawal request history with pagination
- Status filtering
- Create new withdrawal request

---

### **2. Withdrawal Modal**
**Trigger**: Click "Withdraw Funds" button  
**Components**:
- Campaign summary display
- Bank account dropdown (verified accounts only)
- Amount input with min/max validation
- Reason textarea (max 500 chars)
- Turnstile CAPTCHA
- Withdrawal rules display
- Submit button

---

### **3. Withdrawal Request Card**
**Display**:
- Campaign title and cover
- Requested amount (highlighted)
- Bank account (masked last 4 digits)
- Status badge with color coding
- Created date
- Processing time elapsed (for pending/processing)
- Admin comments (if any)
- Transaction reference (if completed)

---

### **4. Status Badges**
```javascript
const getWithdrawalStatusBadge = (status) => {
  const badges = {
    pending: { color: 'yellow', text: 'Pending Review' },
    approved: { color: 'blue', text: 'Approved' },
    processing: { color: 'purple', text: 'Processing' },
    completed: { color: 'green', text: 'Completed' },
    rejected: { color: 'red', text: 'Rejected' },
    failed: { color: 'red', text: 'Failed' }
  };
  return badges[status];
};
```

---

## **Error Handling**

### **Common Error Scenarios**

**1. No Verified Bank Account:**
```json
{
  "success": false,
  "message": "You need at least one verified bank account to request withdrawal",
  "action": "add_bank_account"
}
```
**Frontend Action**: Show "Add Bank Account" button/modal

---

**2. Campaign Not Eligible:**
```json
{
  "success": false,
  "message": "Minimum NPR 10,000 required for withdrawal from active campaigns",
  "availableAmount": 5000,
  "campaignEnded": false
}
```
**Frontend Action**: Show ineligibility notice with available amount

---

**3. Existing Pending Request:**
```json
{
  "success": false,
  "message": "You already have a pending withdrawal request for this campaign",
  "existingRequest": { ... }
}
```
**Frontend Action**: Show existing request details, disable withdrawal button

---

**4. Insufficient Balance:**
```json
{
  "success": false,
  "message": "Requested amount exceeds available balance",
  "availableAmount": 200000
}
```
**Frontend Action**: Show error, update max amount in form

---

**5. Invalid Turnstile Token:**
```json
{
  "success": false,
  "message": "Invalid or expired security verification. Please try again."
}
```
**Frontend Action**: Reset Turnstile widget, show error message

---

**6. Rate Limit Exceeded:**
```json
{
  "success": false,
  "message": "Too many withdrawal requests. Please try again later.",
  "retryAfter": 3600
}
```
**Frontend Action**: Show rate limit error with retry time

---

## **Best Practices**

### **For Users**

1. **Verify Bank Account First**: Add and verify bank account before campaigns end
2. **Timely Withdrawals**: Don't wait until campaign ends to request first withdrawal
3. **Accurate Bank Details**: Ensure bank account information is correct to avoid rejections
4. **Reasonable Amounts**: Request withdrawals in reasonable increments
5. **Clear Reasons**: Provide clear, detailed reasons for withdrawal requests
6. **Monitor Status**: Regularly check withdrawal request status in dashboard

---

### **For Developers**

1. **Always Lock Balance**: Update `pendingWithdrawals` before confirming request
2. **Unlock on Failure**: Restore balance if request is rejected or failed
3. **Validate Thoroughly**: Check campaign eligibility, bank account status, amount limits
4. **Prevent Duplicates**: Check for existing pending requests before creating new
5. **Cache Invalidation**: Clear campaign cache after balance changes
6. **Email Notifications**: Send status updates to keep users informed
7. **Comprehensive Logging**: Log all withdrawal operations for audit trails
8. **Transaction References**: Generate unique transaction IDs for tracking
9. **Error Handling**: Provide clear, actionable error messages
10. **Security First**: Always use Turnstile + rate limiting on financial operations

---

### **For Admins**

1. **Timely Processing**: Process withdrawal requests within 3-5 business days
2. **Verify Documents**: Check bank account documents before approval
3. **Clear Comments**: Provide clear reasons for rejection
4. **Transaction Records**: Always add transaction reference for completed withdrawals
5. **Failed Handling**: Investigate and document failure reasons
6. **User Communication**: Ensure email notifications are working properly

---

## **Testing Scenarios**

### **1. Happy Path**
1. Create campaign → Receive donations → Campaign balance reaches NPR 10,000+
2. Add bank account → Upload documents → Wait for admin verification
3. Request withdrawal → Enter amount and reason → Complete Turnstile
4. Admin approves → Admin processes → Admin completes
5. Check balance updated → Check email received → Funds deposited

---

### **2. Edge Cases**

**Campaign Ending:**
- Request withdrawal when campaign is about to end
- Verify minimum changes from 10,000 to 1

**Multiple Campaigns:**
- User has 5 campaigns
- Request withdrawals from multiple campaigns
- Verify each campaign's balance is tracked separately

**Pending Request:**
- Create withdrawal request (status: pending)
- Try to create another for same campaign
- Should be rejected with existing request details

**Balance Changes:**
- Request withdrawal of 50,000
- Receive 20,000 more donations while request is pending
- Available balance should be: (totalRaised - withdrawn - 50,000pending)

**Bank Account Changes:**
- Request withdrawal with Bank Account A
- Bank account gets deactivated/unverified before admin processes
- Should handle gracefully

---

### **3. Error Cases**

**Insufficient Balance:**
- Campaign has 5,000 NPR (active)
- Try to request withdrawal
- Should reject with minimum 10,000 message

**Amount Too Low:**
- Campaign has 50,000 NPR (active)
- Try to request 500 NPR
- Should reject with minimum 1,000 message

**Unverified Bank Account:**
- Try to request withdrawal with pending/rejected bank account
- Should reject with verification requirement

**Not Campaign Creator:**
- User A creates campaign
- User B tries to request withdrawal
- Should reject with authorization error

**Campaign Not Found:**
- Request withdrawal with invalid campaign ID
- Should return 404 error

---

## **Performance Optimizations**

### **1. Database Indexes**
```javascript
// Critical indexes for fast queries
{ status: 1, createdAt: -1 }                    // Paginated lists
{ creator: 1, status: 1, createdAt: -1 }        // User's requests
{ campaign: 1, status: 1 }                      // Campaign's requests
{ 'processingDetails.transactionReference': 1 } // Transaction lookup
```

---

### **2. Pagination**
- Default limit: 10 items per page
- Applied to: Eligible campaigns, withdrawal requests, admin view
- Reduces memory usage and API response time

---

### **3. Selective Population**
```javascript
// Only populate needed fields
.populate('campaign', 'title targetAmount amountRaised coverImage')
.populate('bankAccount', 'bankName accountNumber accountName')
.populate('adminResponse.reviewedBy', 'username')
```

---

### **4. Summary Statistics**
```javascript
// Calculate summary from ALL data (not just paginated)
const allUserWithdrawals = await WithdrawalRequest.find({ creator: userId });
const totalWithdrawn = allUserWithdrawals
  .filter(w => w.status === 'completed')
  .reduce((sum, w) => sum + w.requestedAmount, 0);
```

---

### **5. Cache Invalidation**
```javascript
// Clear specific campaign cache after balance changes
clearSpecificCampaignCache(campaign._id);
```

---

## **Future Enhancements**

### **1. Partial Withdrawals with History**
- Track multiple partial withdrawals per campaign
- Show withdrawal history timeline
- Calculate total withdrawn percentage

---

### **2. Scheduled Withdrawals**
- Allow users to schedule future withdrawals
- Automatic processing on specified date
- Email reminders before scheduled date

---

### **3. Withdrawal Limits per Campaign**
- Set maximum withdrawal percentage per request
- Enforce cooldown period between withdrawals
- Campaign-specific withdrawal rules

---

### **4. Multiple Currency Support**
- Support for international campaigns
- Currency conversion at withdrawal time
- Forex fees calculation

---

### **5. Bulk Admin Processing**
- Process multiple withdrawal requests at once
- CSV export for bank transfer batching
- Bulk status updates

---

### **6. Webhook Notifications**
- Real-time status updates via webhooks
- Integration with third-party banking APIs
- Automatic transaction confirmation

---

### **7. Withdrawal Analytics**
- Average processing time
- Success/failure rates
- Top withdrawal reasons
- Bank-wise statistics

---

### **8. Two-Factor Authentication**
- Require 2FA for withdrawal requests above certain amount
- SMS/Email OTP verification
- Enhanced security for large transactions

---

## **API Summary**

| Endpoint | Method | Auth | Purpose |
|----------|--------|------|---------|
| `/api/campaigns/my-campaigns` | GET | User JWT | Get eligible campaigns |
| `/api/withdrawals/campaign/:id/summary` | GET | User JWT | Get withdrawal summary |
| `/api/withdrawals/request` | POST | User JWT + Turnstile | Create withdrawal request |
| `/api/withdrawals/my-requests` | GET | User JWT | Get user's withdrawal history |
| `/api/withdrawals/request/:id` | GET | User JWT | Get request details |
| `/api/withdrawals/admin/all` | GET | Admin Cookie | Get all requests (admin) |
| `/api/withdrawals/admin/process/:id` | PATCH | Admin Cookie | Process request (admin) |

---

## **Conclusion**

The withdrawal system is a **comprehensive, secure, and user-friendly** solution for managing fund withdrawals from crowdfunding campaigns. It balances **flexibility** (different rules for active vs. ended campaigns) with **security** (Turnstile verification, rate limiting, balance locking) to ensure safe and efficient financial operations.

**Key Strengths**:
- ✅ Intelligent validation (campaign status, bank verification, balance checks)
- ✅ Multi-stage approval workflow (employee → admin)
- ✅ Real-time balance tracking with pending withdrawals
- ✅ Comprehensive error handling and user feedback
- ✅ Security-first approach (Turnstile, rate limiting, JWT)
- ✅ Email notifications for transparency
- ✅ Pagination and performance optimization
- ✅ Detailed admin panel for management

**Architecture Highlights**:
- RESTful API design
- MongoDB with optimized indexes
- Middleware-based security layers
- Virtual fields for computed values
- Cache invalidation for data consistency
- Comprehensive audit trail with timestamps

This withdrawal system provides a solid foundation for secure financial transactions in the crowdfunding platform while maintaining excellent user experience and system performance.
