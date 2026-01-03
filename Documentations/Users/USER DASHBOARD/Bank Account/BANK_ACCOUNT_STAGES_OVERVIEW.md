# Bank Account Management - Stages Overview

## **Quick Reference Guide**

This document provides a high-level overview of all stages in the bank account management process. For detailed technical documentation, see `BANK_ACCOUNT_MANAGEMENT_DOCUMENTATION.md`.

---

## **Stage 1: Add Bank Account**

### **Overview**
Users add a new bank account through a 3-step wizard process.

### **Steps**
1. **Bank Details** - Enter account information and select document type
2. **Document Upload** - Upload verification document (License/Citizenship/Passport)
3. **Review & Submit** - Review all information and submit for verification

### **Key Points**
- ✅ Document upload required (max 10MB)
- ✅ Account number must be unique
- ✅ All fields are required
- ✅ Can set as primary account during creation
- ✅ Status starts as "pending"
- ✅ Email sent to user confirming submission

### **API Endpoint**
```
POST /api/bank/accounts
```

### **Initial Status**
`pending` - Awaiting admin verification

---

## **Stage 2: View Bank Accounts**

### **Overview**
Users can view all their bank accounts in a grid layout with status indicators.

### **Features**
- 📋 List all active bank accounts
- 🔍 Filter by verification status
- ⭐ Primary account indicator
- 🎨 Color-coded status badges
- 📄 Pagination support
- 👁️ View detailed information

### **Status Badges**
- 🟡 **Pending** - Awaiting admin review
- 🟢 **Verified** - Approved and active
- 🔴 **Rejected** - Rejected with reason
- 🔵 **Under Review** - Admin is reviewing

### **API Endpoint**
```
GET /api/bank/accounts?status=verified&page=1&limit=10
```

### **Displayed Information**
- Bank name
- Last 4 digits of account number (masked)
- Account holder name
- Associated phone number
- Creation date
- Verification status
- Primary account indicator

---

## **Stage 3: Admin Verification**

### **Overview**
Admin reviews submitted bank accounts and either approves or rejects them.

### **Admin Actions**

#### **3A: Approve Account**
- Admin reviews document and details
- Clicks "Verify" button
- Can add optional notes
- Status changes to "verified"
- User receives verification email

**API Endpoint:**
```
POST /api/bank/admin/accounts/:id/verify
```

#### **3B: Reject Account**
- Admin finds issues with submission
- Clicks "Reject" button
- Must provide rejection reason
- Status changes to "rejected"
- User receives rejection email with reason

**API Endpoint:**
```
POST /api/bank/admin/accounts/:id/reject
```

### **Email Notifications**
- ✉️ Verification email sent on approval
- ✉️ Rejection email sent with reason
- ✉️ Includes admin username and timestamp

---

## **Stage 4: Edit Bank Account (Rejected Only)**

### **Overview**
Users can edit and resubmit rejected bank accounts.

### **Process**
1. User receives rejection email with reason
2. Opens bank account list
3. Clicks "Edit" button (only visible for rejected accounts)
4. 3-step wizard opens with existing data pre-filled
5. User makes corrections
6. Optionally uploads new document
7. Submits for re-verification

### **Key Points**
- ✏️ Only available for rejected accounts
- 🔄 Status automatically resets to "pending"
- 🗑️ Rejection reason is cleared
- 📄 Can keep existing document or upload new one
- 🚫 Account number cannot be changed

### **API Endpoint**
```
PUT /api/bank/accounts/:id
```

### **Allowed Updates**
- ✅ Bank name
- ✅ Account holder name
- ✅ Associated phone number
- ✅ Document type
- ✅ Document number
- ✅ Document image
- ✅ Primary account setting
- ❌ Account number (NOT editable)

---

## **Stage 5: Set Primary Account**

### **Overview**
Users can designate one verified account as their primary account for receiving donations.

### **Requirements**
- ✅ Account must be verified
- ✅ Only one primary account allowed per user
- ✅ Setting new primary automatically removes primary status from others

### **Process**
1. User views verified accounts
2. Clicks "Set as Primary" button
3. Account is marked as primary
4. Previous primary account (if any) is unmarked
5. Success message displayed

### **API Endpoint**
```
PUT /api/bank/accounts/:id
Body: { "isPrimary": true }
```

### **Visual Indicators**
- ⭐ Gold star icon on primary account
- 🏆 "Primary Account" badge
- 📌 Primary accounts sorted first in list

---

## **Stage 6: Delete Bank Account**

### **Overview**
Users can delete bank accounts they no longer need.

### **Process**
1. User clicks delete button
2. Confirmation dialog appears
3. User confirms deletion
4. Account is soft-deleted (isActive: false)
5. Account no longer appears in list

### **Key Points**
- 🗑️ Soft delete (not permanently removed)
- 💾 Data retained in database
- 🚫 Account no longer visible to user
- 🔄 If primary account deleted, system may auto-assign new primary
- 🔐 Admin can still view deleted accounts

### **API Endpoint**
```
DELETE /api/bank/accounts/:id
```

---

## **Stage 7: View Account Details**

### **Overview**
Users can view complete details of any bank account.

### **Displayed Information**
- 🏦 Bank name
- 🔢 Full account number
- 👤 Account holder name
- 📞 Associated phone number
- 📄 Document type
- 🆔 Document number
- 🖼️ Document image (with view link)
- ✅ Verification status
- ❌ Rejection reason (if rejected)
- 📅 Created date
- 🔄 Updated date
- 👨‍💼 Verified by (admin username)
- ⏰ Verification date

### **Access**
- 👁️ Click "View Details" button on any account card
- 📱 Opens modal with full information
- 🔗 Document can be viewed in new tab

---

## **Complete Lifecycle Diagram**

```
┌─────────────────────────────────────────────────────────────────┐
│                    BANK ACCOUNT LIFECYCLE                       │
└─────────────────────────────────────────────────────────────────┘

    [User Adds Account]
            │
            ↓
    ┌───────────────┐
    │   PENDING     │ ← Status after submission
    └───────────────┘
            │
            ↓
    [Admin Reviews]
            │
            ├─────────────────┐
            │                 │
            ↓                 ↓
    ┌───────────┐     ┌──────────┐
    │ VERIFIED  │     │ REJECTED │
    └───────────┘     └──────────┘
            │                 │
            │                 ↓
            │         [User Edits]
            │                 │
            │                 ↓
            │         ┌───────────────┐
            │         │   PENDING     │ ← Status reset
            │         └───────────────┘
            │                 │
            │                 ↓
            │         [Admin Reviews Again]
            │                 │
            └─────────────────┘
                    │
                    ↓
            [Can Set as Primary]
                    │
                    ↓
            [Can Delete Account]
```

---

## **Status Flow**

### **Status Transitions**

```
PENDING → VERIFIED (Admin approves)
PENDING → REJECTED (Admin rejects)
REJECTED → PENDING (User edits and resubmits)
VERIFIED → VERIFIED (Can be re-verified by admin)
REJECTED → REJECTED (Can be re-rejected by admin)
```

### **Status Meanings**

| Status | Color | Meaning | User Actions Available |
|--------|-------|---------|------------------------|
| **Pending** | 🟡 Yellow | Awaiting admin review | View, Delete |
| **Verified** | 🟢 Green | Approved and active | View, Set Primary, Delete |
| **Rejected** | 🔴 Red | Rejected with reason | View, Edit, Delete |
| **Under Review** | 🔵 Blue | Admin is reviewing | View, Delete |

---

## **Email Notifications Timeline**

### **1. Submission Email**
**When:** User creates new bank account  
**To:** User's email  
**Content:**
- Confirmation of submission
- Account details
- "Pending verification" status
- Expected review timeline

### **2. Verification Email**
**When:** Admin approves account  
**To:** User's email  
**Content:**
- Verification success message
- Account is now active
- Can be set as primary
- Verified by admin name

### **3. Rejection Email**
**When:** Admin rejects account  
**To:** User's email  
**Content:**
- Rejection notification
- Specific rejection reason
- Instructions to edit and resubmit
- Link to edit account

---

## **User Actions Summary**

| Action | Available When | Result |
|--------|----------------|--------|
| **Add Account** | Always | New account created (pending) |
| **View Details** | Always | See full account information |
| **Edit Account** | Status = Rejected | Update and resubmit (pending) |
| **Set Primary** | Status = Verified | Becomes primary account |
| **Delete Account** | Always | Soft delete (hidden) |

---

## **Admin Actions Summary**

| Action | Available When | Result |
|--------|----------------|--------|
| **View All Accounts** | Always | See all user accounts |
| **View Details** | Always | See full account info |
| **Verify Account** | Any status | Status → Verified |
| **Reject Account** | Any status | Status → Rejected |
| **Update Status** | Always | Change verification status |
| **Delete Account** | Always | Permanent deletion |
| **View Statistics** | Always | Account stats dashboard |

---

## **Document Requirements**

### **Accepted Document Types**
1. **Driving License** (`license`)
   - Clear photo of license
   - All details visible
   - Not expired

2. **Citizenship Certificate** (`citizenship`)
   - Clear photo of certificate
   - All details visible
   - Government issued

3. **Passport** (`passport`)
   - Clear photo of passport
   - All details visible
   - Not expired

### **File Requirements**
- **Formats:** JPEG, PNG, GIF, PDF
- **Max Size:** 10MB
- **Quality:** Clear and readable
- **Content:** Full document visible

---

## **Primary Account Rules**

### **What is a Primary Account?**
The primary account is the default account used for receiving donation funds.

### **Rules**
1. ✅ Only verified accounts can be primary
2. ✅ Only ONE primary account per user
3. ✅ Setting new primary removes old primary
4. ✅ Primary accounts shown first in list
5. ✅ Marked with star icon (⭐)

### **Auto-Assignment**
- If primary account is deleted, system may auto-assign another verified account as primary
- If no verified accounts exist, no primary account

---

## **Security Features**

### **Authentication**
- 🔐 JWT token required for all operations
- 🔐 User can only access their own accounts
- 🔐 Admin role required for admin endpoints

### **Validation**
- ✅ Required field validation
- ✅ Format validation (account number, phone)
- ✅ File type and size validation
- ✅ Duplicate account number prevention

### **Data Protection**
- 🔒 Account numbers masked in list view
- 🔒 Full number only in details view
- 🔒 Documents stored securely in MinIO
- 🔒 Presigned URLs for secure upload

---

## **Quick API Reference**

### **User Endpoints**
```
POST   /api/bank/accounts          - Create account
GET    /api/bank/accounts          - List accounts
GET    /api/bank/accounts/:id      - Get account details
PUT    /api/bank/accounts/:id      - Update account
DELETE /api/bank/accounts/:id      - Delete account
```

### **Admin Endpoints**
```
GET    /api/bank/admin/accounts              - List all accounts
GET    /api/bank/admin/accounts/:id          - Get account details
POST   /api/bank/admin/accounts/:id/verify   - Verify account
POST   /api/bank/admin/accounts/:id/reject   - Reject account
PUT    /api/bank/admin/accounts/:id/status   - Update status
DELETE /api/bank/admin/accounts/:id          - Permanent delete
GET    /api/bank/admin/stats                 - Get statistics
```

---

## **Common Workflows**

### **Workflow 1: First-Time User Adding Account**
1. User clicks "Add Bank Account"
2. Fills in bank details (Step 1)
3. Uploads document (Step 2)
4. Reviews and submits (Step 3)
5. Receives submission email
6. Waits for admin verification
7. Receives verification/rejection email
8. If verified, can set as primary

### **Workflow 2: Editing Rejected Account**
1. User receives rejection email
2. Opens bank account list
3. Sees rejected account with red badge
4. Clicks "Edit" button
5. Reviews rejection reason
6. Makes corrections
7. Uploads new document (if needed)
8. Resubmits for verification
9. Status changes to pending
10. Waits for admin re-review

### **Workflow 3: Admin Verification**
1. Admin opens admin panel
2. Views pending accounts
3. Clicks on account to review
4. Views document and details
5. Decides to approve or reject
6. If approve: Clicks verify, adds notes
7. If reject: Clicks reject, adds reason
8. System sends email to user
9. Account status updated

---

## **Troubleshooting**

### **Common Issues**

**Issue:** "Account number already exists"  
**Solution:** Each account number must be unique. Use a different account number.

**Issue:** "Document upload failed"  
**Solution:** Check file size (max 10MB) and format (JPEG, PNG, GIF, PDF).

**Issue:** "Cannot set as primary"  
**Solution:** Account must be verified first. Wait for admin approval.

**Issue:** "Edit button not visible"  
**Solution:** Edit is only available for rejected accounts.

**Issue:** "Account not appearing in list"  
**Solution:** Account may be deleted (soft delete). Check with admin.

---

## **Best Practices**

### **For Users**
✅ Upload clear, high-quality document images  
✅ Double-check all information before submitting  
✅ Use a valid phone number associated with the account  
✅ Keep document details up to date  
✅ Set one account as primary for easier fund receipt  

### **For Admins**
✅ Review documents carefully for authenticity  
✅ Provide clear rejection reasons  
✅ Verify account holder name matches document  
✅ Check document expiry dates  
✅ Respond to pending accounts promptly  

---

## **Related Documentation**

- **Full Technical Documentation:** `BANK_ACCOUNT_MANAGEMENT_DOCUMENTATION.md`
- **API Reference:** See backend controller documentation
- **Database Schema:** See BankAccount model documentation
- **Email Templates:** See email service documentation

---

This overview provides a quick reference for all stages in the bank account management process! 🎯
