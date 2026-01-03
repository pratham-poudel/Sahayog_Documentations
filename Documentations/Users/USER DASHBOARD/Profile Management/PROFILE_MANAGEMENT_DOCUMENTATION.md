# Profile Management - Complete Technical Documentation

## **Overview**
The profile management system allows users to manage their account information, security settings, and notification preferences. The system features **comprehensive profile editing**, **secure email change with OTP verification**, **password management**, and **notification preferences**. All operations are protected with JWT authentication, rate limiting, and abuse prevention mechanisms.

---

## **Key Features**

1. **Profile Information Update**: Edit name, bio, and profile picture
2. **Secure Email Change**: OTP-verified email address updates
3. **Password Management**: Change password with current password verification
4. **Notification Preferences**: Manage email notification settings
5. **Profile Picture Upload**: Upload and update profile pictures with presigned URLs
6. **Real-time Validation**: Client-side and server-side validation
7. **Change Detection**: Tracks changes to enable/disable save buttons
8. **Cache Management**: Automatic cache invalidation after updates
9. **Abuse Protection**: Multiple layers of rate limiting and security measures

---

## **Profile Management Sections**

### **1. Basic Profile Information**
- **Name**: User's display name
- **Email**: Email address (requires OTP verification to change)
- **Phone**: Phone number (view only, cannot be changed after registration)
- **Bio**: User biography/description

### **2. Security Settings**
- **Change Password**: Update account password
- **Current Password**: Required for verification
- **New Password**: New password (min 6 characters client-side, 8 server-side)
- **Confirm Password**: Must match new password

### **3. Notification Settings**
- **Email Updates**: Receive campaign updates via email
- **New Donations**: Get notified about new donations
- **Marketing Emails**: Opt-in/out of promotional emails

---

## **FEATURE 1: Update Basic Profile Information**

### **Frontend Flow**

#### **Component**: `UserDashboard.jsx` → Profile Tab
#### **Function**: `handleProfileUpdate()`
#### **User Actions**:
1. Navigate to Profile tab
2. Edit name and/or bio fields
3. Click "Save Changes" button (enabled when changes detected)

#### **Client-Side Validation**:
```javascript
// Name validation
- Required: Must not be empty
- Max length: Varies (typically 100 characters)

// Bio validation
- Optional: Can be empty
- Max length: Varies (typically 500 characters)

// Email validation (if changed - triggers OTP flow)
- Format: Valid email address
- Pattern: /^[^\s@]+@[^\s@]+\.[^\s@]+$/

// Phone (Read-only)
- Cannot be edited after registration
```

#### **Change Detection Logic**:
```javascript
const hasProfileDataChanged = () => {
  return JSON.stringify(profileData) !== JSON.stringify(originalProfileData);
};

// Save button is disabled if no changes detected
<Button 
  disabled={!hasProfileDataChanged() || profileUpdateLoading}
  onClick={handleProfileUpdate}
>
  Save Changes
</Button>
```

---

### **API Request (Name/Bio Update)**

```http
PUT /api/users/profile
Headers: {
  Authorization: Bearer <JWT_TOKEN>
  Content-Type: application/json
}
```

#### **Request Payload**:
```json
{
  "name": "John Doe Updated",
  "bio": "Passionate about community development and social impact."
}
```

**Note**: Email and phone are excluded from basic profile updates. Email changes trigger a separate OTP verification flow.

---

### **Backend Route**

```javascript
router.put('/profile', 
    protect,          // JWT authentication
    checkBanStatus,   // Check if user is banned
    updateUserProfile // Controller function
);
```

#### **Middleware Stack**:
1. **protect**: Validates JWT token and authenticates user
2. **checkBanStatus**: Ensures user is not banned
3. **updateUserProfile**: Main controller processing

---

### **Backend Processing**

#### **Controller**: `userController.updateUserProfile`

**Processing Steps**:

**1. Extract Update Data:**
```javascript
const { name, bio, profilePictureUrl, profilePicture } = req.body;
```

**2. Build Update Object:**
```javascript
const updateData = {};
if (name) updateData.name = name;
if (bio) updateData.bio = bio;
if (profilePictureUrl) updateData.profilePictureUrl = profilePictureUrl;
if (profilePicture) updateData.profilePicture = profilePicture;
```

**3. Update User:**
```javascript
const user = await User.findByIdAndUpdate(
    req.user._id,
    updateData,
    { new: true, runValidators: true }
);
```

**4. Clear Cache:**
```javascript
await redis.del(`profile:${req.user._id}`);
await clearCampaignCaches(); // Profile changes affect campaign display
```

**5. Process Profile Picture URL:**
```javascript
let responseProfilePictureUrl = '';
if (user.profilePictureUrl) {
    // Use stored URL from presigned uploads
    responseProfilePictureUrl = user.profilePictureUrl;
} else if (user.profilePicture) {
    // Check if it's already a full URL
    if (user.profilePicture.startsWith('http://') || user.profilePicture.startsWith('https://')) {
        responseProfilePictureUrl = user.profilePicture;
    } else {
        // Legacy filename - generate URL
        const fileService = require('../services/fileService');
        const key = `users/profile-pictures/${user.profilePicture}`;
        responseProfilePictureUrl = fileService.processUploadedFile({
            key: key,
            originalname: user.profilePicture
        }).url;
    }
}
```

**Success Response**:
```json
{
  "success": true,
  "user": {
    "_id": "user_id_123",
    "name": "John Doe Updated",
    "email": "john@example.com",
    "phone": "9812345678",
    "bio": "Passionate about community development and social impact.",
    "role": "user",
    "profilePicture": "filename.jpg",
    "profilePictureUrl": "https://storage.example.com/users/profile-pictures/filename.jpg"
  }
}
```

**Error Response**:
```json
{
  "success": false,
  "message": "Error updating user profile",
  "error": "Validation error message"
}
```

---

## **FEATURE 2: Upload Profile Picture**

### **Frontend Flow**

#### **Component**: `UserDashboard.jsx`
#### **Function**: `handleProfilePictureChange(e)`
#### **User Actions**:
1. Click on profile picture or "Change Photo" button
2. Select image file from device
3. Image automatically uploads and updates

#### **Client-Side Processing**:
```javascript
const handleProfilePictureChange = async (e) => {
  const file = e.target.files[0];
  if (!file) return;
  
  setProfileUpdateLoading(true);
  
  // 1. Upload using presigned URL
  const result = await uploadService.uploadFile(
    file, 
    { fileType: 'profile-picture' },
    (progress) => console.log('Upload progress:', progress)
  );
  
  // 2. Update user profile with new URL
  const fileName = result.key.split('/').pop();
  
  const response = await apiRequest('PUT', '/api/users/profile', {
    profilePictureUrl: result.publicUrl,
    profilePicture: fileName
  });
  
  // 3. Refresh user data
  await refreshAuth();
  
  // 4. Show success message
  toast({
    title: "Profile updated",
    description: "Your profile picture has been updated successfully."
  });
};
```

---

### **Upload Process**

**Step 1: Get Presigned URL**
```http
POST /api/upload/presigned-url
Headers: {
  Authorization: Bearer <JWT_TOKEN>
  Content-Type: application/json
}
Body: {
  "fileName": "profile.jpg",
  "fileType": "profile-picture"
}
```

**Step 2: Upload to Storage**
```http
PUT <presigned_url>
Headers: {
  Content-Type: image/jpeg
}
Body: <binary image data>
```

**Step 3: Update User Profile**
```http
PUT /api/users/profile
Headers: {
  Authorization: Bearer <JWT_TOKEN>
  Content-Type: application/json
}
Body: {
  "profilePictureUrl": "https://storage.example.com/users/profile-pictures/abc123.jpg",
  "profilePicture": "abc123.jpg"
}
```

---

### **Alternative: Direct Upload**

#### **API Request**

```http
POST /api/users/profile-picture
Headers: {
  Authorization: Bearer <JWT_TOKEN>
  Content-Type: multipart/form-data
}
```

#### **Form Data**:
```
profilePicture: <file>
```

---

### **Backend Route**

```javascript
router.post('/profile-picture', 
    protect,                            // JWT authentication
    checkBanStatus,                     // Check if user is banned
    upload.single('profilePicture'),    // Multer middleware
    uploadProfilePicture                // Controller function
);
```

#### **Middleware Stack**:
1. **protect**: Validates JWT token
2. **checkBanStatus**: Ensures user is not banned
3. **upload.single('profilePicture')**: Handles multipart file upload
4. **uploadProfilePicture**: Main controller processing

---

### **Backend Processing**

#### **Controller**: `userController.uploadProfilePicture`

**Processing Steps**:

**1. Validate File:**
```javascript
if (!req.file) {
  return res.status(400).json({
    success: false,
    message: 'No file uploaded'
  });
}
```

**2. Process Uploaded File:**
```javascript
const fileService = require('../services/fileService');

// Get filename only (without folder path)
const filename = req.fileData?.profilePicture?.[0]?.filename || 
                 req.file.key.split('/').pop();

// Process file to get public URL
const fileData = fileService.processUploadedFile(req.file);
```

**3. Update User:**
```javascript
const user = await User.findByIdAndUpdate(
    req.user._id,
    { profilePicture: filename }, // Store only filename
    { new: true }
);
```

**4. Clear Caches:**
```javascript
await redis.del(`profile:${req.user._id}`);
await clearCampaignCaches(); // Profile picture affects campaign display
```

**Success Response**:
```json
{
  "success": true,
  "message": "Profile picture uploaded successfully",
  "data": {
    "user": {
      "_id": "user_id_123",
      "name": "John Doe",
      "email": "john@example.com",
      "role": "user",
      "profilePicture": "abc123.jpg",
      "profilePictureUrl": "https://storage.example.com/users/profile-pictures/abc123.jpg"
    },
    "file": {
      "url": "https://storage.example.com/users/profile-pictures/abc123.jpg",
      "key": "users/profile-pictures/abc123.jpg",
      "filename": "abc123.jpg"
    }
  }
}
```

---

## **FEATURE 3: Change Email Address (OTP Verified)**

### **Frontend Flow**

#### **Component**: `UserDashboard.jsx`
#### **Functions**: `handleSendEmailChangeOtp()` → `handleVerifyEmailChangeOtp()`

#### **User Actions**:
1. Navigate to Profile tab
2. Change email address field
3. Click "Save Changes"
4. System detects email change and sends OTP
5. Enter 6-digit OTP received via email
6. Click "Verify" to confirm email change

#### **Email Change Detection**:
```javascript
const handleProfileUpdate = async () => {
  // Check if email has changed
  if (profileData.email !== originalProfileData.email) {
    // Email changed - trigger OTP verification flow
    await handleSendEmailChangeOtp();
    return;
  }
  
  // Normal profile update (no email change)
  // ... proceed with regular update
};
```

---

### **STEP 1: Send Email Change OTP**

#### **API Request**

```http
POST /api/users/send-email-change-otp
Headers: {
  Authorization: Bearer <JWT_TOKEN>
  Content-Type: application/json
}
```

#### **Request Payload**:
```json
{
  "newEmail": "newemail@example.com"
}
```

---

### **Backend Route**

```javascript
router.post('/send-email-change-otp', 
    protect,                          // JWT authentication
    checkBanStatus,                   // Check if user is banned
    checkBlockedIP,                   // Check if IP is blocked
    dailyEmailLimiter,                // 20 emails/day per IP
    emailLimiter,                     // 4 emails/hour per IP
    otpLimiter,                       // 4 OTPs/hour per IP
    perEmailLimiter,                  // 3 emails/hour per email address
    honeypotProtection,               // Bot detection
    emailDomainProtection,            // Block disposable emails
    suspiciousPatternDetection,       // Detect suspicious patterns
    emailFrequencyProtection,         // 60s interval between same email
    sendEmailChangeOtp                // Controller function
);
```

#### **Middleware Stack** (9 Security Layers):
1. **protect**: JWT authentication
2. **checkBanStatus**: Ban status verification
3. **checkBlockedIP**: IP blocking check
4. **dailyEmailLimiter**: 20 emails per day per IP
5. **emailLimiter**: 4 emails per hour per IP
6. **otpLimiter**: 4 OTP requests per hour per IP
7. **perEmailLimiter**: 3 requests per hour per email
8. **honeypotProtection**: Bot detection via honeypot field
9. **emailDomainProtection**: Validate email domain, block disposable
10. **suspiciousPatternDetection**: Pattern-based abuse detection
11. **emailFrequencyProtection**: 60-second interval enforcement

---

### **Backend Processing**

#### **Controller**: `userController.sendEmailChangeOtp`

**Processing Steps**:

**1. Validate New Email:**
```javascript
const { newEmail } = req.body;

if (!newEmail) {
  return res.status(400).json({
    success: false,
    message: 'New email address is required'
  });
}

// Check if email is already in use by another user
const existingUser = await User.findOne({
  email: newEmail,
  _id: { $ne: req.user._id }
});

if (existingUser) {
  return res.status(400).json({
    success: false,
    message: 'This email is already in use by another account'
  });
}
```

**2. Generate OTP:**
```javascript
// Generate 6-digit OTP
const otp = Math.floor(100000 + Math.random() * 900000).toString();
```

**3. Store OTP in Redis:**
```javascript
const otpKey = `email_change_otp:${req.user._id}`;
const otpData = JSON.stringify({ 
  otp, 
  newEmail,
  timestamp: Date.now()
});

// Store with 10-minute expiration
await redis.setex(otpKey, 600, otpData);
```

**4. Send OTP Email:**
```javascript
const { sendEmailChangeOtpEmail } = require('../utils/sendOtpEmail');

await sendEmailChangeOtpEmail(
  newEmail,
  req.user.name,
  otp
);
```

**Success Response**:
```json
{
  "success": true,
  "message": "Verification code sent to your new email address"
}
```

**Error Responses**:

**Email Already in Use:**
```json
{
  "success": false,
  "message": "This email is already in use by another account"
}
```

**Rate Limit Exceeded:**
```json
{
  "success": false,
  "message": "Too many requests. Please try again later.",
  "retryAfter": 3600
}
```

---

### **STEP 2: Verify Email Change OTP**

#### **Frontend Flow**

**Component**: `UserDashboard.jsx`  
**Function**: `handleVerifyEmailChangeOtp()`

**User Actions**:
1. Receive OTP email
2. Enter 6-digit code in modal
3. Click "Verify" button

**Client-Side Validation**:
```javascript
if (!emailOtp || emailOtp.length !== 6) {
  toast({
    title: "Invalid code",
    description: "Please enter a valid 6-digit verification code.",
    variant: "destructive"
  });
  return;
}
```

---

#### **API Request**

```http
POST /api/users/verify-email-change-otp
Headers: {
  Authorization: Bearer <JWT_TOKEN>
  Content-Type: application/json
}
```

#### **Request Payload**:
```json
{
  "otp": "123456"
}
```

---

### **Backend Route**

```javascript
router.post('/verify-email-change-otp', 
    protect,                  // JWT authentication
    checkBanStatus,           // Ban status check
    strictAuthLimiter,        // Strict rate limiting
    checkBlockedIP,           // IP blocking check
    otpAttemptProtection,     // Track and limit failed OTP attempts
    verifyEmailChangeOtp      // Controller function
);
```

#### **Middleware Stack**:
1. **protect**: JWT authentication
2. **checkBanStatus**: Ban status verification
3. **strictAuthLimiter**: Strict rate limiting (e.g., 10 attempts per hour)
4. **checkBlockedIP**: IP blocking check
5. **otpAttemptProtection**: Failed attempt tracking (locks after 5 failed attempts)
6. **verifyEmailChangeOtp**: Main controller processing

---

### **Backend Processing**

#### **Controller**: `userController.verifyEmailChangeOtp`

**Processing Steps**:

**1. Validate OTP Input:**
```javascript
const { otp } = req.body;

if (!otp) {
  return res.status(400).json({
    success: false,
    message: 'Verification code is required'
  });
}
```

**2. Retrieve OTP from Redis:**
```javascript
const otpKey = `email_change_otp:${req.user._id}`;
const storedData = await redis.get(otpKey);

if (!storedData) {
  return res.status(400).json({
    success: false,
    message: 'Verification code has expired. Please request a new one.'
  });
}

const { otp: storedOtp, newEmail } = JSON.parse(storedData);
```

**3. Verify OTP:**
```javascript
if (otp !== storedOtp) {
  return res.status(400).json({
    success: false,
    message: 'Invalid verification code'
  });
}
```

**4. Race Condition Prevention:**
```javascript
// Double-check email is still available
const existingUser = await User.findOne({
  email: newEmail,
  _id: { $ne: req.user._id }
});

if (existingUser) {
  await redis.del(otpKey);
  return res.status(400).json({
    success: false,
    message: 'This email is already in use by another account'
  });
}
```

**5. Update User Email:**
```javascript
const user = await User.findByIdAndUpdate(
  req.user._id,
  { email: newEmail },
  { new: true, runValidators: true }
);
```

**6. Clear OTP and Caches:**
```javascript
// Clear OTP from Redis
await redis.del(otpKey);

// Clear user cache
await redis.del(`profile:${req.user._id}`);
await clearCampaignCaches();
```

**7. Process Profile Picture URL:**
```javascript
let responseProfilePictureUrl = '';
if (user.profilePictureUrl) {
  responseProfilePictureUrl = user.profilePictureUrl;
} else if (user.profilePicture) {
  // ... URL processing logic
}
```

**Success Response**:
```json
{
  "success": true,
  "message": "Email address updated successfully",
  "user": {
    "_id": "user_id_123",
    "name": "John Doe",
    "email": "newemail@example.com",
    "phone": "9812345678",
    "bio": "Community organizer",
    "role": "user",
    "profilePicture": "abc123.jpg",
    "profilePictureUrl": "https://storage.example.com/users/profile-pictures/abc123.jpg"
  }
}
```

**Error Responses**:

**OTP Expired:**
```json
{
  "success": false,
  "message": "Verification code has expired. Please request a new one."
}
```

**Invalid OTP:**
```json
{
  "success": false,
  "message": "Invalid verification code"
}
```

**Email Taken (Race Condition):**
```json
{
  "success": false,
  "message": "This email is already in use by another account"
}
```

---

### **Email Change Cancel Flow**

**Frontend Function**: `handleCancelEmailChange()`

**Actions**:
1. Close OTP input modal
2. Reset OTP state
3. Restore original email value

```javascript
const handleCancelEmailChange = () => {
  setShowEmailOtpInput(false);
  setEmailOtp('');
  setNewEmail('');
  setProfileData({...profileData, email: originalProfileData.email});
};
```

---

## **FEATURE 4: Change Password**

### **Frontend Flow**

#### **Component**: `UserDashboard.jsx`
#### **Function**: `handleChangePassword()`
#### **User Actions**:
1. Navigate to Profile tab → Security section
2. Enter current password
3. Enter new password
4. Confirm new password
5. Click "Update Password"

#### **Client-Side Validation**:
```javascript
// Password match validation
if (passwordData.newPassword !== passwordData.confirmPassword) {
  toast({
    title: "Password mismatch",
    description: "New passwords do not match.",
    variant: "destructive"
  });
  return;
}

// Minimum length validation
- Client-side: 6 characters minimum
- Server-side: 8 characters minimum (enforced by backend)
```

---

### **API Request**

```http
PUT /api/users/change-password
Headers: {
  Authorization: Bearer <JWT_TOKEN>
  Content-Type: application/json
}
```

#### **Request Payload**:
```json
{
  "currentPassword": "oldPassword123",
  "newPassword": "newSecurePassword456"
}
```

---

### **Backend Route**

```javascript
router.put('/change-password', 
    protect,                  // JWT authentication
    checkBanStatus,           // Ban status check
    passwordResetLimiter,     // Rate limiting (e.g., 5 attempts per hour)
    changePassword            // Controller function
);
```

#### **Middleware Stack**:
1. **protect**: JWT authentication
2. **checkBanStatus**: Ensures user is not banned
3. **passwordResetLimiter**: Rate limits password change attempts
4. **changePassword**: Main controller processing

---

### **Backend Processing**

#### **Controller**: `userController.changePassword`

**Processing Steps**:

**1. Extract Passwords:**
```javascript
const { currentPassword, newPassword } = req.body;
```

**2. Fetch User with Password:**
```javascript
// Password field is excluded by default, must explicitly select
const user = await User.findById(req.user._id).select('+password');
```

**3. Verify Current Password:**
```javascript
const isMatch = await user.comparePassword(currentPassword);

if (!isMatch) {
  return res.status(400).json({
    success: false,
    message: 'Current password is incorrect'
  });
}
```

**4. Update Password:**
```javascript
// Password will be hashed by pre-save middleware
user.password = newPassword;
await user.save();
```

**5. Clear Cache:**
```javascript
await redis.del(`profile:${req.user._id}`);
```

**Success Response**:
```json
{
  "success": true,
  "message": "Password updated successfully"
}
```

**Error Responses**:

**Current Password Incorrect:**
```json
{
  "success": false,
  "message": "Current password is incorrect"
}
```

**Validation Error:**
```json
{
  "success": false,
  "message": "Error changing password",
  "error": "Password must be at least 8 characters long"
}
```

---

## **FEATURE 5: Update Notification Settings**

### **Frontend Flow**

#### **Component**: `UserDashboard.jsx`
#### **Function**: `handleNotificationSettingsUpdate()`
#### **User Actions**:
1. Navigate to Profile tab → Preferences section
2. Toggle notification switches
3. Click "Save Preferences"

#### **Notification Options**:
```javascript
{
  emailUpdates: boolean,      // Receive campaign updates via email
  newDonations: boolean,      // Get notified about new donations
  marketingEmails: boolean    // Opt-in/out of promotional emails
}
```

---

### **API Request**

```http
PUT /api/users/notification-settings
Headers: {
  Authorization: Bearer <JWT_TOKEN>
  Content-Type: application/json
}
```

#### **Request Payload**:
```json
{
  "emailUpdates": true,
  "newDonations": true,
  "marketingEmails": false
}
```

---

### **Backend Route**

```javascript
router.put('/notification-settings', 
    protect,                        // JWT authentication
    checkBanStatus,                 // Ban status check
    updateNotificationSettings      // Controller function
);
```

#### **Middleware Stack**:
1. **protect**: JWT authentication
2. **checkBanStatus**: Ensures user is not banned
3. **updateNotificationSettings**: Main controller processing

---

### **Backend Processing**

#### **Controller**: `userController.updateNotificationSettings`

**Processing Steps**:

**1. Extract Settings:**
```javascript
const { emailUpdates, newDonations, marketingEmails } = req.body;
```

**2. Update User:**
```javascript
await User.findByIdAndUpdate(
  req.user._id,
  {
    notificationSettings: {
      emailUpdates: emailUpdates ?? true,
      newDonations: newDonations ?? true,
      marketingEmails: marketingEmails ?? false
    }
  }
);
```

**3. Clear Cache:**
```javascript
await redis.del(`profile:${req.user._id}`);
```

**Success Response**:
```json
{
  "success": true,
  "message": "Notification settings updated successfully"
}
```

**Error Response**:
```json
{
  "success": false,
  "message": "Error updating notification settings",
  "error": "Validation error message"
}
```

---

## **FEATURE 6: Get User Profile**

### **Frontend Flow**

#### **Component**: `UserDashboard.jsx`
#### **Trigger**: Component mount, tab change, profile update
#### **Purpose**: Load user profile data into form fields

---

### **API Request**

```http
GET /api/users/profile
Headers: {
  Authorization: Bearer <JWT_TOKEN>
}
```

---

### **Backend Route**

```javascript
router.get('/profile', 
    protect,                                          // JWT authentication
    checkBanStatus,                                   // Ban status check
    cacheMiddleware((req) => `profile:${req.user._id}`), // Cache layer
    getUserProfile                                    // Controller function
);
```

#### **Middleware Stack**:
1. **protect**: JWT authentication
2. **checkBanStatus**: Ensures user is not banned
3. **cacheMiddleware**: Caches profile data with user-specific key
4. **getUserProfile**: Main controller processing

---

### **Backend Processing**

#### **Controller**: `userController.getUserProfile`

**Processing Steps**:

**1. Fetch User:**
```javascript
const user = await User.findById(req.user._id)
  .select('name email phone bio role profilePicture profilePictureUrl notificationSettings');
```

**2. Process Profile Picture URL:**
```javascript
let responseProfilePictureUrl = '';
if (user.profilePictureUrl) {
  // Use stored URL
  responseProfilePictureUrl = user.profilePictureUrl;
} else if (user.profilePicture) {
  if (user.profilePicture.startsWith('http://') || user.profilePicture.startsWith('https://')) {
    responseProfilePictureUrl = user.profilePicture;
  } else {
    // Generate URL from filename
    const fileService = require('../services/fileService');
    const key = `users/profile-pictures/${user.profilePicture}`;
    responseProfilePictureUrl = fileService.processUploadedFile({
      key: key,
      originalname: user.profilePicture
    }).url;
  }
}
```

**Success Response**:
```json
{
  "success": true,
  "user": {
    "_id": "user_id_123",
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "9812345678",
    "bio": "Community organizer and social impact advocate",
    "role": "user",
    "profilePicture": "abc123.jpg",
    "profilePictureUrl": "https://storage.example.com/users/profile-pictures/abc123.jpg",
    "notificationSettings": {
      "emailUpdates": true,
      "newDonations": true,
      "marketingEmails": false
    }
  }
}
```

---

## **Database Schema**

### **User Model - Profile-Related Fields**

```javascript
{
  name: {
    type: String,
    required: [true, 'Please provide a name'],
    trim: true,
    maxlength: [100, 'Name cannot exceed 100 characters']
  },
  email: {
    type: String,
    required: [true, 'Please provide an email'],
    unique: true,
    lowercase: true,
    validate: {
      validator: function(v) {
        return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v);
      },
      message: 'Please provide a valid email'
    },
    index: true
  },
  phone: {
    type: String,
    required: [true, 'Please provide a phone number'],
    validate: {
      validator: function(v) {
        return /^[0-9]{10}$/.test(v);
      },
      message: 'Please provide a valid 10-digit phone number'
    }
  },
  password: {
    type: String,
    required: [true, 'Please provide a password'],
    minlength: [8, 'Password must be at least 8 characters'],
    select: false  // Excluded by default, must explicitly select
  },
  bio: {
    type: String,
    maxlength: [500, 'Bio cannot exceed 500 characters'],
    trim: true
  },
  profilePicture: {
    type: String,
    default: ''
  },
  profilePictureUrl: {
    type: String,
    default: ''
  },
  role: {
    type: String,
    enum: ['user', 'admin'],
    default: 'user'
  },
  notificationSettings: {
    emailUpdates: {
      type: Boolean,
      default: true
    },
    newDonations: {
      type: Boolean,
      default: true
    },
    marketingEmails: {
      type: Boolean,
      default: false
    }
  },
  createdAt: {
    type: Date,
    default: Date.now
  },
  updatedAt: {
    type: Date,
    default: Date.now
  }
}
```

### **Pre-Save Middleware**

```javascript
// Hash password before saving
userSchema.pre('save', async function(next) {
  if (!this.isModified('password')) return next();
  
  const salt = await bcrypt.genSalt(10);
  this.password = await bcrypt.hash(this.password, salt);
  next();
});

// Update timestamps
userSchema.pre('save', function(next) {
  this.updatedAt = Date.now();
  next();
});
```

### **Instance Methods**

```javascript
// Compare password for login/password change
userSchema.methods.comparePassword = async function(enteredPassword) {
  return await bcrypt.compare(enteredPassword, this.password);
};
```

---

## **Security Features**

### **1. JWT Authentication**
```javascript
// All profile routes require valid JWT
router.put('/profile', protect, ...);
router.put('/change-password', protect, ...);
router.put('/notification-settings', protect, ...);
```

**Purpose**: Ensures only authenticated users can access profile features

---

### **2. Ban Status Check**
```javascript
// Check if user is banned before allowing actions
router.put('/profile', protect, checkBanStatus, ...);
```

**Purpose**: Prevents banned users from using the platform

---

### **3. Rate Limiting**

**Password Change:**
```javascript
passwordResetLimiter: 5 attempts per hour per IP
```

**Email Change OTP:**
```javascript
dailyEmailLimiter: 20 emails per day per IP
emailLimiter: 4 emails per hour per IP
otpLimiter: 4 OTP requests per hour per IP
perEmailLimiter: 3 requests per hour per email address
```

**OTP Verification:**
```javascript
strictAuthLimiter: 10 attempts per hour per IP
otpAttemptProtection: Locks after 5 failed attempts
```

**Purpose**: Prevents brute force attacks and abuse

---

### **4. Email Abuse Protection**

**11 Layers of Protection for Email Change:**
1. **checkBlockedIP**: IP blacklist check
2. **dailyEmailLimiter**: 20 emails/day per IP
3. **emailLimiter**: 4 emails/hour per IP
4. **otpLimiter**: 4 OTPs/hour per IP
5. **perEmailLimiter**: 3 requests/hour per email
6. **honeypotProtection**: Bot detection
7. **emailDomainProtection**: Block disposable emails
8. **suspiciousPatternDetection**: Pattern-based detection
9. **emailFrequencyProtection**: 60-second interval
10. **OTP Expiration**: 10-minute validity
11. **Failed Attempt Tracking**: Lock after 5 failures

---

### **5. OTP Security**

**Generation:**
```javascript
const otp = Math.floor(100000 + Math.random() * 900000).toString();
// Generates 6-digit numeric OTP
```

**Storage:**
```javascript
const otpKey = `email_change_otp:${req.user._id}`;
await redis.setex(otpKey, 600, JSON.stringify({ otp, newEmail }));
// Expires after 10 minutes
```

**Deletion:**
```javascript
// Clear OTP after successful verification or expiration
await redis.del(otpKey);
```

---

### **6. Password Security**

**Hashing:**
```javascript
// Bcrypt with salt rounds = 10
const salt = await bcrypt.genSalt(10);
this.password = await bcrypt.hash(this.password, salt);
```

**Verification:**
```javascript
// Compare plaintext with hashed password
const isMatch = await user.comparePassword(currentPassword);
```

**Requirements:**
- Minimum 8 characters (server-side)
- Current password required for change
- New password must be confirmed

---

### **7. Cache Invalidation**

**Profile Updates:**
```javascript
await redis.del(`profile:${req.user._id}`);
await clearCampaignCaches(); // Profile changes affect campaign display
```

**Purpose**: Ensures users always see up-to-date information

---

### **8. Race Condition Prevention**

**Email Change:**
```javascript
// Double-check email availability before updating
const existingUser = await User.findOne({
  email: newEmail,
  _id: { $ne: req.user._id }
});

if (existingUser) {
  return res.status(400).json({
    message: 'This email is already in use by another account'
  });
}
```

---

## **Frontend State Management**

### **State Variables**

```javascript
// Profile data
const [profileData, setProfileData] = useState({
  name: '',
  email: '',
  phone: '',
  bio: '',
  profilePicture: ''
});

// Original data for change detection
const [originalProfileData, setOriginalProfileData] = useState({
  name: '',
  email: '',
  phone: '',
  bio: '',
  profilePicture: ''
});

// Password data
const [passwordData, setPasswordData] = useState({
  currentPassword: '',
  newPassword: '',
  confirmPassword: ''
});

// Notification settings
const [notificationSettings, setNotificationSettings] = useState({
  emailUpdates: true,
  newDonations: true,
  marketingEmails: false
});

// Original notification settings for change detection
const [originalNotificationSettings, setOriginalNotificationSettings] = useState({
  emailUpdates: true,
  newDonations: true,
  marketingEmails: false
});

// Loading states
const [profileUpdateLoading, setProfileUpdateLoading] = useState(false);
const [passwordUpdateLoading, setPasswordUpdateLoading] = useState(false);
const [notificationUpdateLoading, setNotificationUpdateLoading] = useState(false);

// Email change OTP states
const [showEmailOtpInput, setShowEmailOtpInput] = useState(false);
const [emailOtp, setEmailOtp] = useState('');
const [emailOtpSending, setEmailOtpSending] = useState(false);
const [emailOtpVerifying, setEmailOtpVerifying] = useState(false);
const [newEmail, setNewEmail] = useState('');
```

---

### **Change Detection Functions**

```javascript
// Check if profile data has changed
const hasProfileDataChanged = () => {
  return JSON.stringify(profileData) !== JSON.stringify(originalProfileData);
};

// Check if password data has changed
const hasPasswordDataChanged = () => {
  return passwordData.currentPassword !== '' ||
         passwordData.newPassword !== '' ||
         passwordData.confirmPassword !== '';
};

// Check if notification settings have changed
const hasNotificationSettingsChanged = () => {
  return JSON.stringify(notificationSettings) !== JSON.stringify(originalNotificationSettings);
};
```

---

### **Data Synchronization**

```javascript
// Load profile data when user changes or tab becomes active
useEffect(() => {
  if (user && activeTab === 'profile') {
    setProfileData({
      name: user.name || '',
      email: user.email || '',
      phone: user.phone || '',
      bio: user.bio || '',
      profilePicture: user.profilePictureUrl || ''
    });
    
    setOriginalProfileData({
      name: user.name || '',
      email: user.email || '',
      phone: user.phone || '',
      bio: user.bio || '',
      profilePicture: user.profilePictureUrl || ''
    });
    
    setNotificationSettings({
      emailUpdates: user.notificationSettings?.emailUpdates ?? true,
      newDonations: user.notificationSettings?.newDonations ?? true,
      marketingEmails: user.notificationSettings?.marketingEmails ?? false
    });
    
    setOriginalNotificationSettings({
      emailUpdates: user.notificationSettings?.emailUpdates ?? true,
      newDonations: user.notificationSettings?.newDonations ?? true,
      marketingEmails: user.notificationSettings?.marketingEmails ?? false
    });
  }
}, [user, activeTab]);
```

---

## **Error Handling**

### **Common Error Scenarios**

**1. Current Password Incorrect:**
```json
{
  "success": false,
  "message": "Current password is incorrect"
}
```
**Frontend Action**: Show error toast, clear current password field

---

**2. Email Already in Use:**
```json
{
  "success": false,
  "message": "This email is already in use by another account"
}
```
**Frontend Action**: Show error toast, reset email to original value

---

**3. OTP Expired:**
```json
{
  "success": false,
  "message": "Verification code has expired. Please request a new one."
}
```
**Frontend Action**: Show error toast, reset OTP input, offer resend option

---

**4. Invalid OTP:**
```json
{
  "success": false,
  "message": "Invalid verification code"
}
```
**Frontend Action**: Show error toast, clear OTP input, allow retry

---

**5. Rate Limit Exceeded:**
```json
{
  "success": false,
  "message": "Too many requests. Please try again later.",
  "retryAfter": 3600
}
```
**Frontend Action**: Show error with retry time, disable action temporarily

---

**6. Password Mismatch:**
```javascript
// Client-side validation
if (passwordData.newPassword !== passwordData.confirmPassword) {
  toast({
    title: "Password mismatch",
    description: "New passwords do not match.",
    variant: "destructive"
  });
  return;
}
```

---

**7. Validation Error:**
```json
{
  "success": false,
  "message": "Error updating user profile",
  "error": "Name cannot exceed 100 characters"
}
```
**Frontend Action**: Show specific validation error in toast

---

**8. Upload Failed:**
```javascript
try {
  const result = await uploadService.uploadFile(file, ...);
  if (!result.success) {
    throw new Error(result.error || 'Failed to upload profile picture');
  }
} catch (error) {
  toast({
    title: "Update failed",
    description: "Failed to update profile picture. Please try again.",
    variant: "destructive"
  });
}
```

---

## **Best Practices**

### **For Users**

1. **Strong Passwords**: Use strong, unique passwords (minimum 8 characters)
2. **Email Verification**: Keep email address up-to-date for account recovery
3. **Notification Preferences**: Configure notifications based on preferences
4. **Profile Completeness**: Fill out bio and profile picture for better visibility
5. **Regular Updates**: Review and update profile information periodically
6. **Secure Email**: Use a secure, non-disposable email address

---

### **For Developers**

1. **Change Detection**: Always track original data to detect changes
2. **Cache Invalidation**: Clear caches after profile updates
3. **Validation**: Implement both client-side and server-side validation
4. **Error Handling**: Provide clear, actionable error messages
5. **Loading States**: Show loading indicators during async operations
6. **Race Conditions**: Prevent race conditions in email updates
7. **OTP Security**: Use Redis with expiration for OTP storage
8. **Password Hashing**: Never store plaintext passwords
9. **State Management**: Keep form state synchronized with user data
10. **Accessibility**: Ensure all form fields have proper labels

---

### **For System Administrators**

1. **Monitor Rate Limits**: Track rate limit hits and adjust thresholds
2. **OTP Delivery**: Monitor email delivery success rates
3. **Cache Performance**: Monitor Redis cache hit/miss rates
4. **Security Logs**: Review authentication and OTP logs regularly
5. **Email Abuse**: Monitor and block suspicious email patterns
6. **Failed Attempts**: Track failed password/OTP attempts
7. **Database Indexes**: Ensure email index exists for fast lookups

---

## **Testing Scenarios**

### **1. Basic Profile Update**
1. Login → Navigate to Profile tab
2. Change name and bio
3. Click "Save Changes"
4. Verify success message and UI update
5. Refresh page and verify changes persist

---

### **2. Profile Picture Upload**
1. Login → Navigate to Profile tab
2. Click profile picture or "Change Photo"
3. Select image file (JPEG/PNG)
4. Wait for upload to complete
5. Verify new picture displays immediately
6. Check picture appears on campaigns

---

### **3. Email Change with OTP**
1. Login → Navigate to Profile tab
2. Change email address
3. Click "Save Changes"
4. Check email for OTP
5. Enter OTP in modal
6. Click "Verify"
7. Verify success message and email updated
8. Try logging in with new email

---

### **4. Password Change**
1. Login → Navigate to Profile tab → Security
2. Enter current password
3. Enter new password
4. Confirm new password
5. Click "Update Password"
6. Verify success message
7. Logout and login with new password

---

### **5. Notification Settings**
1. Login → Navigate to Profile tab → Preferences
2. Toggle notification switches
3. Click "Save Preferences"
4. Verify success message
5. Check that new preferences are applied

---

### **6. Edge Cases**

**Email Already in Use:**
- Try to change email to existing user's email
- Should show "Email already in use" error

**Invalid OTP:**
- Enter wrong OTP code
- Should show "Invalid verification code" error
- Allow retry (up to 5 attempts)

**OTP Expired:**
- Wait 10+ minutes after receiving OTP
- Try to verify
- Should show "Verification code has expired" error
- Offer resend option

**Current Password Wrong:**
- Enter incorrect current password when changing
- Should show "Current password is incorrect" error

**Password Mismatch:**
- Enter different values for new password and confirm
- Should show client-side error before API call

**Rate Limit:**
- Send multiple OTP requests rapidly
- Should be rate-limited after threshold

---

## **Performance Optimizations**

### **1. Caching**

**Profile Data:**
```javascript
router.get('/profile', 
  protect, 
  checkBanStatus, 
  cacheMiddleware((req) => `profile:${req.user._id}`),  // Cache with user-specific key
  getUserProfile
);
```

**Cache Invalidation:**
```javascript
// Clear cache after any profile update
await redis.del(`profile:${req.user._id}`);
```

---

### **2. Change Detection**

**Avoid Unnecessary Updates:**
```javascript
// Only enable save button when changes detected
<Button 
  disabled={!hasProfileDataChanged() || profileUpdateLoading}
  onClick={handleProfileUpdate}
>
  Save Changes
</Button>
```

---

### **3. Lazy Loading**

**Load Profile Data Only When Needed:**
```javascript
useEffect(() => {
  if (user && activeTab === 'profile') {
    // Load profile data only when profile tab is active
    setProfileData({ ... });
  }
}, [user, activeTab]);
```

---

### **4. Optimistic Updates**

**Profile Picture:**
```javascript
// Show uploaded image immediately while saving
const result = await uploadService.uploadFile(file, ...);
// Image appears in UI before API call completes
```

---

### **5. Selective Field Updates**

**Only Send Changed Fields:**
```javascript
// Only include fields that changed
const updateData = {};
if (name !== originalName) updateData.name = name;
if (bio !== originalBio) updateData.bio = bio;
```

---

## **API Summary**

| Endpoint | Method | Auth | Rate Limit | Purpose |
|----------|--------|------|------------|---------|
| `/api/users/profile` | GET | User JWT | None | Get user profile |
| `/api/users/profile` | PUT | User JWT | None | Update profile (name, bio) |
| `/api/users/profile-picture` | POST | User JWT | None | Upload profile picture |
| `/api/users/send-email-change-otp` | POST | User JWT | 4/hour + 11 layers | Send email change OTP |
| `/api/users/verify-email-change-otp` | POST | User JWT | 10/hour | Verify email change OTP |
| `/api/users/change-password` | PUT | User JWT | 5/hour | Change password |
| `/api/users/notification-settings` | PUT | User JWT | None | Update notification preferences |

---

## **Conclusion**

The profile management system is a **comprehensive, secure, and user-friendly** solution for managing user account information. It balances **ease of use** (simple profile editing, real-time updates) with **security** (OTP verification for email changes, password hashing, rate limiting) to provide a safe and efficient user experience.

**Key Strengths**:
- ✅ Intelligent change detection (enables/disables save buttons)
- ✅ Secure email change with OTP verification
- ✅ Multi-layered security (11 layers for email change)
- ✅ Real-time validation (client-side and server-side)
- ✅ Cache management for performance
- ✅ Comprehensive error handling with clear messages
- ✅ Profile picture upload with presigned URLs
- ✅ Password management with current password verification
- ✅ Notification preference management
- ✅ Race condition prevention

**Architecture Highlights**:
- RESTful API design
- MongoDB with proper indexes
- Redis caching for performance
- Rate limiting for abuse prevention
- OTP-based email verification
- Bcrypt password hashing
- JWT authentication
- Middleware-based security layers
- State management with change tracking
- Optimistic UI updates

This profile management system provides a solid foundation for user account management while maintaining excellent user experience, strong security, and optimal performance.
