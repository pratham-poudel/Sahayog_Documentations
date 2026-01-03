# Campaign Creation Process - Complete Documentation

## Table of Contents
1. [Overview](#overview)
2. [User Flow](#user-flow)
3. [Technical Implementation](#technical-implementation)
4. [API Endpoints](#api-endpoints)
5. [Data Structures](#data-structures)
6. [Security Features](#security-features)
7. [File Upload Process](#file-upload-process)
8. [Error Codes](#error-codes)

---

## Overview

The campaign creation process allows authenticated users to create fundraising campaigns on the platform. The process consists of a 4-step wizard with progressive validation, file uploads, auto-save functionality, and security verification before submission.

### Key Features
- **4-Step Wizard**: Requirements → Basic Info → Details → Review & Submit
- **Auto-Save**: Automatic draft saving every 2 seconds of inactivity
- **Progressive Validation**: Step-by-step validation before proceeding
- **File Upload**: Support for cover images, additional images, verification documents, and LAP letter
- **Security**: Cloudflare Turnstile CAPTCHA verification
- **Upload Progress**: Real-time upload progress tracking with stage-by-stage feedback

---

## User Flow

### Step 0: Requirements Page
**Purpose**: Inform users about required and optional documents

#### What User Sees:
- **Required Documents**:
  - Campaign cover image (1200x630px recommended, max 15MB)
  - Basic campaign information (title, category, goal, end date, descriptions)
  
- **Optional Documents** (Recommended):
  - Local Authority Permission (LAP) Letter with template download
  - Medical reports / supporting documents (max 3, 15MB each)
  - Additional campaign images (max 3, 15MB each)

#### Actions:
- User reviews requirements
- Downloads LAP Letter template if needed
- Clicks "I Have Everything Ready →" to proceed

---

### Step 1: Basic Information
**Purpose**: Collect fundamental campaign details

#### Form Fields:
1. **Campaign Title*** (text)
   - Minimum: 10 characters
   - Maximum: 100 characters
   - Example: "Clean Water for Remote Villages in Nepal"

2. **Category*** (hierarchical dropdown)
   - Main categories: Medical, Education, Emergency, Community, etc.
   - Subcategories available based on main category selection
   - Stored as `category` and `subcategory` (subcategory is optional)

3. **Fundraising Goal*** (number)
   - Minimum: Rs. 10,000
   - Maximum: Rs. 1,00,00,000 (1 crore)
   - Currency: NPR (Nepalese Rupees)

4. **Campaign End Date*** (date)
   - Must be a future date
   - Validation: selectedDate > today

#### Validation:
```javascript
// Title validation
title: {
  required: "Campaign title is required",
  minLength: { value: 10, message: 'Title must be at least 10 characters' },
  maxLength: { value: 100, message: 'Title must be less than 100 characters' }
}

// Category validation
category: {
  required: "Please select a category"
}

// Target amount validation
targetAmount: {
  required: "Fundraising goal is required",
  min: { value: 10000, message: "Minimum goal amount is Rs. 10,000" }
}

// End date validation
endDate: {
  required: "End date is required",
  validate: value => {
    const today = new Date();
    today.setHours(0, 0, 0, 0);
    const selectedDate = new Date(value);
    return selectedDate > today || "End date must be in the future";
  }
}
```

#### Actions:
- Form auto-saves to localStorage every 2 seconds
- Click "Continue to Details →" after passing validation

---

### Step 2: Campaign Details
**Purpose**: Collect detailed campaign information and upload files

#### Form Fields:

1. **Short Description*** (textarea)
   - Minimum: 50 characters
   - Maximum: 200 characters
   - Purpose: Brief summary for campaign cards
   - Character counter displayed

2. **Campaign Story*** (textarea)
   - Minimum: 200 characters
   - No maximum limit
   - Purpose: Full campaign narrative
   - Character counter displayed

3. **Cover Image*** (file upload - REQUIRED)
   - File types: JPEG, JPG, PNG, GIF, WebP
   - Maximum size: 15MB
   - Recommended dimensions: 1200x630px
   - File type in uploadService: `campaign-cover`

4. **LAP Letter** (file upload - OPTIONAL)
   - File types: JPEG, JPG, PNG, GIF, PDF
   - Maximum size: 15MB
   - Must have official seal/stamp if provided
   - Template download available
   - File type in uploadService: `document-lap`

5. **Additional Images** (file upload - OPTIONAL)
   - Maximum files: 3
   - File types: JPEG, JPG, PNG, GIF, WebP
   - Maximum size per file: 15MB
   - Purpose: Campaign gallery
   - File type in uploadService: `campaign-image`

6. **Verification Documents** (file upload - OPTIONAL)
   - Maximum files: 3
   - File types: JPEG, JPG, PNG, GIF, WebP, PDF
   - Maximum size per file: 15MB
   - Examples: Medical reports, prescriptions, school certificates
   - Purpose: Increase campaign authenticity
   - File type in uploadService: `campaign-verification`

#### Validation:
```javascript
// Short description validation
shortDescription: {
  required: "Description is required",
  minLength: { value: 50, message: 'Description must be at least 50 characters' },
  maxLength: { value: 200, message: "Description must be less than 200 characters" }
}

// Story validation
story: {
  required: "Campaign story is required",
  minLength: { value: 200, message: 'Story must be at least 200 characters' }
}

// Cover image validation (custom)
if (!selectedCoverImage) {
  toast({
    title: "Cover image required",
    description: "Please select a cover image for your campaign",
    variant: "destructive"
  });
  return;
}
```

#### Actions:
- Select files using FileSelector components
- Files stored in component state (not uploaded yet)
- Form auto-saves to localStorage
- Click "Review & Submit →" after validation

---

### Step 3: Review & Submit
**Purpose**: Review all information and complete security verification

#### Display Sections:

1. **Campaign Details Summary**
   - Title
   - Category (with subcategory if selected)
   - Fundraising Goal (formatted with commas)
   - End Date (formatted)

2. **Short Description Display**
   - Full text display

3. **Campaign Story Display**
   - Full text with preserved line breaks

4. **Cover Image Preview**
   - Image preview with filename and size

5. **Additional Images Preview** (if uploaded)
   - Grid display of all images
   - Filename for each image

6. **LAP Letter Display** (if uploaded)
   - Image preview or PDF icon
   - Filename and file size
   - "Official document uploaded" indicator

7. **Verification Documents Display** (if uploaded)
   - List view with previews
   - Filename and file size for each

8. **Security Verification** (REQUIRED)
   - Cloudflare Turnstile CAPTCHA widget
   - Required before submission enabled
   - Token expires after verification
   - Theme matches user's dark/light mode preference

#### Important Notes Section:
- Campaign will be reviewed by team (1-2 business days)
- All documents must be clear and legible
- Accurate information mandatory
- False information may lead to rejection

#### Actions:
- Complete Turnstile verification
- Click "Submit Campaign" (only enabled after Turnstile verification)

---

### Step 4: Upload & Submission Process
**Purpose**: Upload files and create campaign

#### Upload Stages (Sequential):

1. **Cover Image Upload**
   - Calls `uploadCampaignCover()`
   - Progress tracking
   - Status: uploading → completed/error

2. **LAP Letter Upload** (if provided)
   - Calls `uploadService.uploadFile()` with `fileType: 'document-lap'`
   - Progress tracking
   - Status: uploading → completed/error

3. **Additional Images Upload** (if provided)
   - Calls `uploadCampaignImages()`
   - Batch upload with per-file progress
   - Status: uploading → completed/error
   - Validates no failed uploads

4. **Verification Documents Upload** (if provided)
   - Calls `uploadCampaignVerification()`
   - Batch upload with per-file progress
   - Status: uploading → completed/error
   - Validates no failed uploads

5. **Campaign Submission**
   - POST request to API with all data
   - Progress tracking
   - Status: uploading → completed/error

#### Overall Progress:
- Calculated as: `(completedStages / totalStages) * 100`
- Display modal with stage-by-stage progress
- Error handling with specific error messages per stage

---

## Technical Implementation

### Frontend (React)

#### Component Structure:
```
StartCampaign.jsx
├── CampaignBanner (carousel component)
├── Step 0: Requirements Page
├── Step 1: Basic Information Form
├── Step 2: Campaign Details Form
│   ├── FileSelector (Cover Image)
│   ├── FileSelector (LAP Letter)
│   ├── FileSelector (Additional Images)
│   └── FileSelector (Verification Documents)
├── Step 3: Review & Submit
│   ├── TurnstileWidget
│   └── UploadProgressModal
└── Auto-save functionality
```

#### State Management:
```javascript
// Form state (react-hook-form)
const { register, handleSubmit, watch, trigger, setValue, getValues } = useForm({
  defaultValues: {
    title: '',
    category: '',
    subcategory: '',
    targetAmount: 10000,
    endDate: '',
    shortDescription: '',
    story: '',
    coverImage: null,
    additionalImages: [],
    verificationDocuments: [],
    lapLetter: null
  },
  mode: 'onChange'
});

// Component state
const [currentStep, setCurrentStep] = useState(0); // 0-3
const [selectedCoverImage, setSelectedCoverImage] = useState(null);
const [selectedAdditionalImages, setSelectedAdditionalImages] = useState([]);
const [selectedVerificationDocs, setSelectedVerificationDocs] = useState([]);
const [selectedLapLetter, setSelectedLapLetter] = useState(null);
const [turnstileToken, setTurnstileToken] = useState(null);

// Upload progress state
const [showUploadProgress, setShowUploadProgress] = useState(false);
const [uploadStages, setUploadStages] = useState([]);
const [currentUploadStage, setCurrentUploadStage] = useState('');
const [overallProgress, setOverallProgress] = useState(0);
const [uploadErrors, setUploadErrors] = useState([]);

// Auto-save state
const [autoSaveEnabled, setAutoSaveEnabled] = useState(true);
const [autoSaveStatus, setAutoSaveStatus] = useState(''); // 'saving', 'saved', 'error'
const [showContinueModal, setShowContinueModal] = useState(false);
```

#### Auto-Save Implementation:
```javascript
// Auto-save key structure
const AUTO_SAVE_KEY = `campaign_draft_${user?.id || 'anonymous'}`;
const AUTO_SAVE_TIMESTAMP_KEY = `${AUTO_SAVE_KEY}_timestamp`;

// Auto-save data structure
const dataToSave = {
  formData,
  step,
  timestamp: Date.now(),
  userId: user?.id,
  images: {
    hasCoverImage: !!selectedCoverImage,
    hasAdditionalImages: selectedAdditionalImages.length > 0,
    hasVerificationDocs: selectedVerificationDocs.length > 0,
    additionalImagesCount: selectedAdditionalImages.length,
    verificationDocsCount: selectedVerificationDocs.length
  }
};

// Auto-save trigger (debounced)
useEffect(() => {
  const timeoutId = setTimeout(() => {
    const formData = getValues();
    if (formData.title?.trim() || formData.category || formData.shortDescription?.trim()) {
      saveFormData(formData, currentStep);
    }
  }, 2000); // 2 seconds debounce
  
  return () => clearTimeout(timeoutId);
}, [watchedValues, currentStep]);

// Auto-save retention: 24 hours
// On mount, check for saved data less than 24 hours old
// Show modal to continue or start over
```

---

## API Endpoints

### POST /api/campaigns

**Purpose**: Create a new campaign

**Route**: `POST /api/campaigns`

**Access**: Private (requires authentication)

**Middleware Stack**:
1. `protect` - Verify JWT token and load user
2. `checkBanStatus` - Ensure user is not banned
3. `campaignCreationLimiter` - Rate limiting for campaign creation
4. `turnstileMiddleware` - Verify Cloudflare Turnstile token

#### Request Headers:
```http
Authorization: Bearer <JWT_TOKEN>
Content-Type: application/json
```

#### Request Body:
```json
{
  "title": "Clean Water for Remote Villages in Nepal",
  "shortDescription": "Help us bring clean drinking water to 500 families in remote mountain villages of Nepal through sustainable water filtration systems.",
  "story": "The communities in the remote villages of Humla district have been struggling with access to clean drinking water for decades. Women and children walk for hours daily to collect water from contaminated sources, leading to waterborne diseases and health issues...",
  "category": "Community Development",
  "subcategory": "Water & Sanitation",
  "targetAmount": 500000,
  "endDate": "2026-06-30T00:00:00.000Z",
  "coverImageUrl": "https://filesatsahayognepal.dallytech.com/campaigns/covers/user-123-1735829442157-a1b2c3d4.jpg",
  "additionalImageUrls": [
    "https://filesatsahayognepal.dallytech.com/campaigns/images/user-123-1735829442201-e5f6g7h8.jpg",
    "https://filesatsahayognepal.dallytech.com/campaigns/images/user-123-1735829442245-i9j0k1l2.jpg"
  ],
  "verificationDocumentUrls": [
    "https://filesatsahayognepal.dallytech.com/campaigns/verification/user-123-1735829442289-m3n4o5p6.pdf"
  ],
  "lapLetterUrl": "https://filesatsahayognepal.dallytech.com/campaigns/lap/user-123-1735829442333-q7r8s9t0.pdf",
  "turnstileToken": "0.abc123.xyz789.def456"
}
```

#### Field Descriptions:

**Required Fields**:
- `title` (string): Campaign title (10-100 characters)
- `shortDescription` (string): Brief summary (50-200 characters)
- `story` (string): Full campaign narrative (minimum 200 characters)
- `category` (string): Main category
- `targetAmount` (number): Fundraising goal in NPR (10,000 - 10,000,000)
- `endDate` (string): ISO 8601 date string
- `coverImageUrl` (string): Full URL of uploaded cover image
- `turnstileToken` (string): Cloudflare Turnstile verification token

**Optional Fields**:
- `subcategory` (string): Subcategory within main category
- `additionalImageUrls` (array of strings): Up to 3 additional image URLs
- `verificationDocumentUrls` (array of strings): Up to 3 verification document URLs
- `lapLetterUrl` (string): Local Authority Permission Letter URL

#### Backend Processing:

1. **Authentication Check**:
   ```javascript
   // Handled by protect middleware
   // User attached to req.user
   ```

2. **Validation**:
   ```javascript
   // Required fields check
   if (!title || !shortDescription || !story || !category || !targetAmount || !endDate) {
     return res.status(400).json({
       success: false,
       message: 'All required fields must be provided'
     });
   }

   // Cover image check
   if (!coverImageUrl && !coverImage) {
     return res.status(400).json({
       success: false, 
       message: 'Cover image is required'
     });
   }
   ```

3. **URL Processing**:
   ```javascript
   // Store full URLs directly (already presigned from upload)
   const finalCoverImage = coverImageUrl || coverImage;
   const finalLapLetter = lapLetterUrl || lapLetter || null;
   
   // Process additional images
   let campaignImages = [];
   if (additionalImageUrls && Array.isArray(additionalImageUrls)) {
     campaignImages = additionalImageUrls; // Full URLs
   }
   
   // Process verification documents
   let verificationDocs = [];
   if (verificationDocumentUrls && Array.isArray(verificationDocumentUrls)) {
     verificationDocs = verificationDocumentUrls; // Full URLs
   }
   ```

4. **Campaign Creation**:
   ```javascript
   const campaign = await Campaign.create({
     title,
     shortDescription,
     story,
     category,
     subcategory: subcategory || null,
     targetAmount,
     endDate,
     coverImage: finalCoverImage,
     images: campaignImages,
     verificationDocuments: verificationDocs,
     lapLetter: finalLapLetter,
     creator: req.user._id,
     featured: false // Always false for new campaigns
   });
   ```

5. **User Update**:
   ```javascript
   // Add campaign to user's campaigns array
   await User.findByIdAndUpdate(req.user._id, {
     $push: { campaigns: campaign._id }
   });
   ```

6. **Cache Invalidation**:
   ```javascript
   await clearCampaignCaches(); // All campaign caches
   await clearUserCampaignCache(req.user._id); // User-specific cache
   await clearCategoryCampaignCache(campaign.category); // Category cache
   ```

#### Success Response (201 Created):
```json
{
  "success": true,
  "message": "Campaign created successfully and submitted for review",
  "campaignId": "67890abcdef12345",
  "coverImageUrl": "https://filesatsahayognepal.dallytech.com/campaigns/covers/user-123-1735829442157-a1b2c3d4.jpg",
  "imageUrls": [
    "https://filesatsahayognepal.dallytech.com/campaigns/images/user-123-1735829442201-e5f6g7h8.jpg",
    "https://filesatsahayognepal.dallytech.com/campaigns/images/user-123-1735829442245-i9j0k1l2.jpg"
  ],
  "verificationDocumentUrls": [
    "https://filesatsahayognepal.dallytech.com/campaigns/verification/user-123-1735829442289-m3n4o5p6.pdf"
  ]
}
```

#### Error Responses:

**400 Bad Request** - Missing required fields:
```json
{
  "success": false,
  "message": "All required fields must be provided"
}
```

**400 Bad Request** - Missing cover image:
```json
{
  "success": false,
  "message": "Cover image is required"
}
```

**401 Unauthorized** - Invalid/missing token:
```json
{
  "success": false,
  "message": "Not authorized to access this route"
}
```

**403 Forbidden** - User is banned:
```json
{
  "success": false,
  "message": "Your account has been banned. You cannot create campaigns."
}
```

**429 Too Many Requests** - Rate limit exceeded:
```json
{
  "success": false,
  "message": "Too many campaign creation attempts. Please try again later."
}
```

**500 Internal Server Error**:
```json
{
  "success": false,
  "message": "Error creating campaign",
  "error": "Error details..."
}
```

---

## Data Structures

### Campaign Model (MongoDB)

```javascript
const CampaignSchema = new mongoose.Schema({
  // Basic Information
  title: {
    type: String,
    required: [true, 'Campaign title is required'],
    trim: true,
    minlength: [10, 'Title must be at least 10 characters'],
    maxlength: [100, 'Title must be less than 100 characters']
  },
  
  shortDescription: {
    type: String,
    required: [true, 'Short description is required'],
    trim: true,
    minlength: [50, 'Description must be at least 50 characters'],
    maxlength: [200, 'Description must be less than 200 characters']
  },
  
  story: {
    type: String,
    required: [true, 'Campaign story is required'],
    minlength: [200, 'Story must be at least 200 characters']
  },
  
  // Categorization
  category: {
    type: String,
    required: [true, 'Campaign category is required'],
    enum: [
      'Medical', 'Education', 'Emergency', 
      'Community Development', 'Animal Welfare',
      'Arts & Culture', 'Sports', 'Technology',
      'Environment', 'Disaster Relief', 'Other'
    ]
  },
  
  subcategory: {
    type: String,
    default: null
  },
  
  tags: {
    type: [String],
    default: []
  },
  
  featured: {
    type: Boolean,
    default: false
  },
  
  // Financial Details
  targetAmount: {
    type: Number,
    required: [true, 'Target amount is required'],
    min: [10000, 'Minimum target amount is Rs. 10,000']
  },
  
  amountRaised: {
    type: Number,
    default: 0
  },
  
  amountWithdrawn: {
    type: Number,
    default: 0
  },
  
  pendingWithdrawals: {
    type: Number,
    default: 0
  },
  
  donors: {
    type: Number,
    default: 0
  },
  
  // Dates
  startDate: {
    type: Date,
    default: Date.now
  },
  
  endDate: {
    type: Date,
    required: [true, 'Campaign end date is required']
  },
  
  // Media Files
  coverImage: {
    type: String,
    required: [true, 'Cover image is required']
  },
  
  images: {
    type: [String],
    default: []
  },
  
  verificationDocuments: {
    type: [String],
    default: []
  },
  
  lapLetter: {
    type: String,
    default: null
  },
  
  verificationNotes: {
    type: String,
    default: null
  },
  
  // Status & Relations
  status: {
    type: String,
    enum: ['pending', 'active', 'rejected', 'completed', 'suspended'],
    default: 'pending'
  },
  
  creator: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    required: true
  },
  
  // Updates
  updates: [{
    title: String,
    content: String,
    createdAt: {
      type: Date,
      default: Date.now
    }
  }],
  
  // Withdrawal Requests
  withdrawalRequests: [{
    type: mongoose.Schema.Types.ObjectId,
    ref: 'WithdrawalRequest'
  }]
}, {
  timestamps: true,
  toJSON: { virtuals: true },
  toObject: { virtuals: true }
});

// Virtual fields
CampaignSchema.virtual('percentageRaised').get(function() {
  return (this.amountRaised / this.targetAmount) * 100;
});

CampaignSchema.virtual('isCampaignEnded').get(function() {
  return this.status === 'completed' || new Date(this.endDate) < new Date();
});

CampaignSchema.virtual('daysLeft').get(function() {
  const now = new Date();
  const end = new Date(this.endDate);
  const diffTime = end - now;
  const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24));
  return diffDays > 0 ? diffDays : 0;
});

CampaignSchema.virtual('availableForWithdrawal').get(function() {
  const available = this.amountRaised - this.amountWithdrawn - this.pendingWithdrawals;
  return available > 0 ? available : 0;
});
```

### User Model Update

```javascript
// User campaigns reference
campaigns: [{
  type: mongoose.Schema.Types.ObjectId,
  ref: 'Campaign'
}]
```

---

## Security Features

### 1. Authentication (JWT)
```javascript
// Middleware: protect
// Verifies JWT token from Authorization header
// Loads user data and attaches to req.user
// Checks token expiration (2 hours)
```

### 2. Ban Status Check
```javascript
// Middleware: checkBanStatus
// Verifies user is not banned
// Prevents banned users from creating campaigns
if (req.user.isBanned) {
  return res.status(403).json({
    success: false,
    message: 'Your account has been banned. You cannot create campaigns.'
  });
}
```

### 3. Rate Limiting
```javascript
// Middleware: campaignCreationLimiter
// Limits campaign creation attempts
// Configuration:
// - Window: 1 hour
// - Max requests: 5 per user
// - Uses Redis for tracking
```

### 4. Cloudflare Turnstile CAPTCHA
```javascript
// Middleware: turnstileMiddleware
// Verifies Turnstile token from request body
// Prevents automated spam and bot submissions

// Verification process:
POST https://challenges.cloudflare.com/turnstile/v0/siteverify
{
  "secret": process.env.TURNSTILE_SECRET_KEY,
  "response": turnstileToken,
  "remoteip": clientIp
}

// Success response:
{
  "success": true,
  "challenge_ts": "2026-01-02T12:34:56Z",
  "hostname": "sahayognepal.org"
}
```

### 5. File Upload Security
- File type validation (MIME type checking)
- File size limits (15MB per file)
- Virus scanning (ClamAV integration)
- Unique filename generation
- Secure presigned URL generation
- MinIO/S3 bucket permissions

### 6. Input Validation
- Title length: 10-100 characters
- Short description: 50-200 characters
- Story: minimum 200 characters
- Target amount: 10,000 - 10,000,000 NPR
- End date: must be in future
- Category: enum validation
- File formats: whitelist validation

---

## File Upload Process

### Upload Service Architecture

```
Client → FileSelector → uploadService → MinIO/S3 → Database (URL storage)
```

### Upload Functions

#### 1. uploadCampaignCover()
```javascript
// Function: uploadCampaignCover(file, onProgress)
// Purpose: Upload campaign cover image
// File type: campaign-cover
// Accepted formats: image/jpeg, image/jpg, image/png, image/gif, image/webp
// Max size: 15MB
// Returns: { publicUrl, key, filename }

const uploadCampaignCover = async (file, onProgress) => {
  return await uploadService.uploadFile(file, { fileType: 'campaign-cover' }, onProgress);
};
```

#### 2. uploadCampaignImages()
```javascript
// Function: uploadCampaignImages(files, onProgress)
// Purpose: Batch upload additional campaign images
// File type: campaign-image
// Max files: 3
// Returns: Array of { success, publicUrl, key, filename, error }

const uploadCampaignImages = async (files, onProgress) => {
  const results = [];
  const totalFiles = files.length;
  
  for (let i = 0; i < totalFiles; i++) {
    try {
      const result = await uploadService.uploadFile(
        files[i],
        { fileType: 'campaign-image' },
        (fileProgress) => {
          const overallProgress = ((i + fileProgress / 100) / totalFiles) * 100;
          if (onProgress) onProgress(overallProgress, i, fileProgress);
        }
      );
      results.push({ success: true, ...result });
    } catch (error) {
      results.push({ success: false, error: error.message });
    }
  }
  
  return results;
};
```

#### 3. uploadCampaignVerification()
```javascript
// Function: uploadCampaignVerification(files, onProgress)
// Purpose: Batch upload verification documents
// File type: campaign-verification
// Max files: 3
// Accepted formats: images + PDF
// Returns: Array of { success, publicUrl, key, filename, error }

const uploadCampaignVerification = async (files, onProgress) => {
  // Similar implementation to uploadCampaignImages
  // Supports both image and PDF formats
};
```

#### 4. uploadService.uploadFile()
```javascript
// Core upload function
// Process:
// 1. Get presigned upload URL from server
// 2. Upload file directly to MinIO/S3 using PUT request
// 3. Track progress with onUploadProgress
// 4. Return public URL and metadata

const uploadFile = async (file, options = {}, onProgress) => {
  // Step 1: Get presigned URL
  const presignedResponse = await axios.post(
    `${API_URL}/api/upload/presigned-url`,
    {
      filename: file.name,
      contentType: file.type,
      fileType: options.fileType
    },
    {
      headers: {
        'Authorization': `Bearer ${token}`
      }
    }
  );
  
  const { uploadUrl, publicUrl, key } = presignedResponse.data;
  
  // Step 2: Upload to MinIO/S3
  await axios.put(uploadUrl, file, {
    headers: {
      'Content-Type': file.type
    },
    onUploadProgress: (progressEvent) => {
      const percentCompleted = Math.round(
        (progressEvent.loaded * 100) / progressEvent.total
      );
      if (onProgress) onProgress(percentCompleted);
    }
  });
  
  // Step 3: Return public URL
  return {
    publicUrl,
    key,
    filename: file.name
  };
};
```

### Upload Stage Management

```javascript
// Upload stages structure
const stages = [
  {
    id: 'cover',
    name: 'Uploading cover image...',
    status: 'pending', // 'pending' | 'uploading' | 'completed' | 'error'
    progress: 0,
    error: null
  },
  {
    id: 'lap',
    name: 'Uploading LAP Letter...',
    status: 'pending',
    progress: 0,
    error: null
  },
  // ... more stages
];

// Status updates during upload
setUploadStages(prev => prev.map(stage => 
  stage.id === 'cover' 
    ? { ...stage, status: 'uploading', progress: 45 } 
    : stage
));

// Overall progress calculation
const completedStages = stages.filter(s => s.status === 'completed').length;
const overallProgress = (completedStages / totalStages) * 100;
```

### Error Handling

```javascript
// File upload errors
try {
  uploadedCoverImage = await uploadCampaignCover(selectedCoverImage, onProgress);
} catch (error) {
  setUploadStages(prev => prev.map(stage => 
    stage.id === 'cover' 
      ? { ...stage, status: 'error', error: error.message } 
      : stage
  ));
  throw new Error(`Cover image upload failed: ${error.message}`);
}

// API submission errors
try {
  const response = await axios.post(`${API_URL}/api/campaigns`, campaignData);
} catch (error) {
  let errorMessage = "An error occurred while creating your campaign.";
  
  if (error.response) {
    errorMessage = error.response.data.message || error.response.data.error;
  } else if (error.request) {
    errorMessage = "No response received from server. Please check your internet connection.";
  } else {
    errorMessage = error.message;
  }
  
  setUploadErrors([errorMessage]);
}
```

---

## Error Codes

### Frontend Validation Errors

| Error Code | Message | Cause | Solution |
|------------|---------|-------|----------|
| TITLE_REQUIRED | Campaign title is required | Empty title field | Enter campaign title |
| TITLE_TOO_SHORT | Title must be at least 10 characters | Title < 10 chars | Add more detail to title |
| TITLE_TOO_LONG | Title must be less than 100 characters | Title > 100 chars | Shorten title |
| CATEGORY_REQUIRED | Please select a category | No category selected | Select a category |
| AMOUNT_REQUIRED | Fundraising goal is required | Empty target amount | Enter target amount |
| AMOUNT_TOO_LOW | Minimum goal amount is Rs. 10,000 | Amount < 10,000 | Increase amount |
| DATE_REQUIRED | End date is required | No end date selected | Select end date |
| DATE_INVALID | End date must be in the future | Date is in past | Select future date |
| DESC_REQUIRED | Description is required | Empty short description | Enter description |
| DESC_TOO_SHORT | Description must be at least 50 characters | Description < 50 chars | Add more detail |
| DESC_TOO_LONG | Description must be less than 200 characters | Description > 200 chars | Shorten description |
| STORY_REQUIRED | Campaign story is required | Empty story field | Enter campaign story |
| STORY_TOO_SHORT | Story must be at least 200 characters | Story < 200 chars | Add more detail to story |
| COVER_REQUIRED | Cover image required | No cover image selected | Select cover image |
| TURNSTILE_REQUIRED | Security verification required | Turnstile not completed | Complete CAPTCHA |

### Backend API Errors

| Status Code | Error Message | Cause | Solution |
|-------------|---------------|-------|----------|
| 400 | All required fields must be provided | Missing required fields | Check all required fields |
| 400 | Cover image is required | No cover image URL | Upload cover image first |
| 401 | Not authorized to access this route | Invalid/missing JWT | Login again |
| 401 | Token expired | JWT expired | Login again |
| 403 | Your account has been banned | User is banned | Contact support |
| 429 | Too many campaign creation attempts | Rate limit exceeded | Wait and try again |
| 500 | Error creating campaign | Server error | Try again or contact support |

### File Upload Errors

| Error Code | Message | Cause | Solution |
|------------|---------|-------|----------|
| FILE_TOO_LARGE | File exceeds maximum size of 15MB | File > 15MB | Compress or resize file |
| INVALID_FILE_TYPE | File type not allowed | Wrong file format | Use supported format |
| UPLOAD_FAILED | Failed to upload file | Network/server error | Retry upload |
| PRESIGNED_URL_FAILED | Failed to get upload URL | Server error | Try again |
| VIRUS_DETECTED | File contains malware | Infected file | Scan and clean file |
| STORAGE_FULL | Storage quota exceeded | Quota reached | Contact support |

### Upload Stage Errors

| Stage | Error Message | Cause | Solution |
|-------|---------------|-------|----------|
| cover | Cover image upload failed: [reason] | Upload error | Retry upload |
| lap | LAP Letter upload failed: [reason] | Upload error | Retry upload |
| additional | [N] images failed to upload | Batch upload error | Retry failed uploads |
| verification | [N] verification documents failed to upload | Batch upload error | Retry failed uploads |
| submit | Unable to create campaign | API error | Check all data and retry |

---

## Complete Request/Response Examples

### Example 1: Minimal Campaign (Required Fields Only)

**Frontend State:**
```javascript
{
  title: "Emergency Medical Aid for Accident Victim",
  shortDescription: "Urgent medical support needed for a 25-year-old accident victim requiring immediate surgery and post-operative care.",
  story: "On December 28th, 2025, Ramesh was involved in a severe road accident while returning home from work. He suffered multiple fractures and internal injuries that require immediate surgical intervention. The estimated cost of surgery and treatment is Rs. 500,000. As a daily wage worker, his family cannot afford these expenses. Your support can save his life and help him recover to support his family again.",
  category: "Medical",
  subcategory: "Emergency Treatment",
  targetAmount: 500000,
  endDate: "2026-03-31T00:00:00.000Z",
  coverImage: <File object>
}
```

**API Request:**
```http
POST /api/campaigns HTTP/1.1
Host: api.sahayognepal.org
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "title": "Emergency Medical Aid for Accident Victim",
  "shortDescription": "Urgent medical support needed for a 25-year-old accident victim requiring immediate surgery and post-operative care.",
  "story": "On December 28th, 2025, Ramesh was involved in a severe road accident while returning home from work. He suffered multiple fractures and internal injuries that require immediate surgical intervention. The estimated cost of surgery and treatment is Rs. 500,000. As a daily wage worker, his family cannot afford these expenses. Your support can save his life and help him recover to support his family again.",
  "category": "Medical",
  "subcategory": "Emergency Treatment",
  "targetAmount": 500000,
  "endDate": "2026-03-31T00:00:00.000Z",
  "coverImageUrl": "https://filesatsahayognepal.dallytech.com/campaigns/covers/user-abc123-1735829442157-xyz789.jpg",
  "turnstileToken": "0.abc123def456.xyz789ghi012.jkl345"
}
```

**API Response:**
```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "success": true,
  "message": "Campaign created successfully and submitted for review",
  "campaignId": "67890abcdef12345ghijk",
  "coverImageUrl": "https://filesatsahayognepal.dallytech.com/campaigns/covers/user-abc123-1735829442157-xyz789.jpg",
  "imageUrls": [],
  "verificationDocumentUrls": []
}
```

---

### Example 2: Complete Campaign (All Fields)

**Frontend State:**
```javascript
{
  title: "Clean Water Project for Mountain Villages",
  shortDescription: "Installing sustainable water filtration systems to provide clean drinking water for 500 families in remote Himalayan villages of Nepal.",
  story: "The remote villages of Humla district in northwest Nepal face a severe water crisis. Women and children walk 3-4 hours daily to collect water from contaminated sources, leading to widespread waterborne diseases. Last year alone, 45 children fell seriously ill due to contaminated water...[full story continues]",
  category: "Community Development",
  subcategory: "Water & Sanitation",
  targetAmount: 2000000,
  endDate: "2026-12-31T00:00:00.000Z",
  coverImage: <File object>,
  additionalImages: [<File1>, <File2>, <File3>],
  verificationDocuments: [<Doc1>, <Doc2>],
  lapLetter: <File object>
}
```

**Upload Sequence:**
1. Cover image → `coverImageUrl`
2. LAP letter → `lapLetterUrl`
3. Additional images → `additionalImageUrls[]`
4. Verification docs → `verificationDocumentUrls[]`

**API Request:**
```http
POST /api/campaigns HTTP/1.1
Host: api.sahayognepal.org
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "title": "Clean Water Project for Mountain Villages",
  "shortDescription": "Installing sustainable water filtration systems to provide clean drinking water for 500 families in remote Himalayan villages of Nepal.",
  "story": "The remote villages of Humla district in northwest Nepal face a severe water crisis. Women and children walk 3-4 hours daily to collect water from contaminated sources, leading to widespread waterborne diseases. Last year alone, 45 children fell seriously ill due to contaminated water. Our project aims to install 10 community water filtration systems that will serve 500 families with clean, safe drinking water. Each system costs Rs. 200,000 including installation, training, and first-year maintenance. This will dramatically improve health outcomes, save countless hours of daily water collection, allow children to attend school regularly, and improve overall quality of life for these remote communities.",
  "category": "Community Development",
  "subcategory": "Water & Sanitation",
  "targetAmount": 2000000,
  "endDate": "2026-12-31T00:00:00.000Z",
  "coverImageUrl": "https://filesatsahayognepal.dallytech.com/campaigns/covers/user-def456-1735830001234-cover1.jpg",
  "lapLetterUrl": "https://filesatsahayognepal.dallytech.com/campaigns/lap/user-def456-1735830001278-lap-letter.pdf",
  "additionalImageUrls": [
    "https://filesatsahayognepal.dallytech.com/campaigns/images/user-def456-1735830001322-image1.jpg",
    "https://filesatsahayognepal.dallytech.com/campaigns/images/user-def456-1735830001366-image2.jpg",
    "https://filesatsahayognepal.dallytech.com/campaigns/images/user-def456-1735830001410-image3.jpg"
  ],
  "verificationDocumentUrls": [
    "https://filesatsahayognepal.dallytech.com/campaigns/verification/user-def456-1735830001454-project-proposal.pdf",
    "https://filesatsahayognepal.dallytech.com/campaigns/verification/user-def456-1735830001498-community-letter.pdf"
  ],
  "turnstileToken": "0.mno678pqr901.stu234vwx567.yza890"
}
```

**API Response:**
```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "success": true,
  "message": "Campaign created successfully and submitted for review",
  "campaignId": "98765zyxwvu43210ponml",
  "coverImageUrl": "https://filesatsahayognepal.dallytech.com/campaigns/covers/user-def456-1735830001234-cover1.jpg",
  "imageUrls": [
    "https://filesatsahayognepal.dallytech.com/campaigns/images/user-def456-1735830001322-image1.jpg",
    "https://filesatsahayognepal.dallytech.com/campaigns/images/user-def456-1735830001366-image2.jpg",
    "https://filesatsahayognepal.dallytech.com/campaigns/images/user-def456-1735830001410-image3.jpg"
  ],
  "verificationDocumentUrls": [
    "https://filesatsahayognepal.dallytech.com/campaigns/verification/user-def456-1735830001454-project-proposal.pdf",
    "https://filesatsahayognepal.dallytech.com/campaigns/verification/user-def456-1735830001498-community-letter.pdf"
  ]
}
```

---

## Redis Data Structures

### Auto-Save Data (localStorage)

**Key**: `campaign_draft_${userId}`
```json
{
  "formData": {
    "title": "Campaign Title...",
    "category": "Medical",
    "subcategory": "Surgery",
    "targetAmount": 500000,
    "endDate": "2026-06-30T00:00:00.000Z",
    "shortDescription": "Short description...",
    "story": "Full story..."
  },
  "step": 2,
  "timestamp": 1735829442157,
  "userId": "abc123def456",
  "images": {
    "hasCoverImage": true,
    "hasAdditionalImages": true,
    "hasVerificationDocs": false,
    "additionalImagesCount": 2,
    "verificationDocsCount": 0
  }
}
```

**Timestamp Key**: `campaign_draft_${userId}_timestamp`
```
1735829442157
```

### Rate Limiting Data (Redis)

**Campaign Creation Limiter**:
```
Key: rate_limit:campaign_creation:${userId}
Value: 3
TTL: 3600 seconds (1 hour)
Max: 5 attempts per hour
```

---

## Post-Submission Process

### Campaign Status Flow

1. **Initial Status: `pending`**
   - Campaign created but not visible to public
   - Awaiting admin review
   - Creator can view in their dashboard

2. **Admin Review**
   - Admin reviews all campaign details
   - Verifies documents (LAP letter, verification docs)
   - Checks story authenticity
   - Reviews images for appropriateness

3. **Status: `active`**
   - Campaign approved and live
   - Visible to public on explore page
   - Can receive donations
   - Appears in search and category filters

4. **Status: `rejected`**
   - Campaign denied due to:
     - Incomplete/false information
     - Inappropriate content
     - Invalid documents
     - Policy violations
   - Creator notified with rejection reason
   - Can resubmit with corrections

5. **Status: `completed`**
   - Campaign reached end date
   - OR target amount reached
   - OR manually marked complete
   - No longer accepts donations
   - Final withdrawal available

6. **Status: `suspended`**
   - Campaign temporarily suspended
   - Possible reasons:
     - Report investigation
     - Document verification needed
     - Suspicious activity
   - Donations paused

### Notification Flow

After successful submission:
1. ✅ Success toast shown to user
2. ✅ Auto-save data cleared from localStorage
3. ✅ Redirect to user dashboard
4. ✉️ Email sent to user confirming submission
5. 🔔 Admin notification for review
6. ⏳ Review typically takes 1-2 business days
7. ✉️ Email sent when status changes (approved/rejected)

---

## Performance Optimizations

### Frontend Optimizations

1. **Debounced Auto-Save**
   - Saves after 2 seconds of inactivity
   - Prevents excessive localStorage writes
   - Reduces unnecessary updates

2. **Image Preview Optimization**
   - Uses `URL.createObjectURL()` for instant previews
   - Cleanup with `URL.revokeObjectURL()` to prevent memory leaks
   - Lazy loading for review step images

3. **Form Validation**
   - `mode: 'onChange'` for real-time validation
   - Progressive validation per step
   - Prevents unnecessary API calls

4. **Upload Progress**
   - Real-time progress tracking
   - Stage-by-stage feedback
   - Prevents duplicate submissions

### Backend Optimizations

1. **Cache Invalidation**
   - Selective cache clearing
   - Only clears relevant caches:
     - All campaigns cache
     - User-specific cache
     - Category-specific cache
   - Uses Redis for fast cache operations

2. **Bulk Operations**
   - Single database write for campaign
   - Single update for user's campaigns array
   - Batch cache invalidation

3. **URL Storage**
   - Stores full presigned URLs directly
   - Eliminates URL reconstruction overhead
   - Faster response times for campaign retrieval

4. **Index Optimization**
   - Indexes on: creator, category, status, createdAt
   - Compound index on (status, category, createdAt)
   - Faster campaign queries

---

## Testing Checklist

### Manual Testing

- [ ] Create campaign with minimum required fields
- [ ] Create campaign with all optional fields
- [ ] Test auto-save functionality (wait 2+ seconds, refresh page)
- [ ] Test continue draft vs start over modal
- [ ] Upload all file types (images, PDFs)
- [ ] Test file size validation (>15MB)
- [ ] Test file type validation (wrong formats)
- [ ] Test all form field validations
- [ ] Test step navigation (forward/backward)
- [ ] Test Turnstile verification
- [ ] Test Turnstile expiration
- [ ] Test upload progress tracking
- [ ] Test upload error handling
- [ ] Test API error responses
- [ ] Test rate limiting (create 6 campaigns in 1 hour)
- [ ] Test with banned user account
- [ ] Test campaign visibility after creation
- [ ] Test dashboard campaign display
- [ ] Verify email notifications

### Edge Cases

- [ ] Very long campaign story (>5000 characters)
- [ ] Special characters in title/description
- [ ] Campaign with end date 1 year in future
- [ ] Campaign with minimum amount (Rs. 10,000)
- [ ] Campaign with maximum amount (Rs. 1 crore)
- [ ] Upload files in slow network conditions
- [ ] Interrupt upload midway
- [ ] Submit without completing Turnstile
- [ ] Change category after selecting subcategory
- [ ] Go back from review step and modify data
- [ ] Token expiration during form fill
- [ ] Multiple browser tabs with same draft
- [ ] Mobile device testing

---

## Troubleshooting Guide

### "Cover image required" error despite uploading
**Cause**: Upload failed silently or URL not set
**Solution**: 
1. Check browser console for upload errors
2. Verify uploadService configuration
3. Check MinIO/S3 bucket permissions
4. Retry file selection and upload

### Auto-save not working
**Cause**: localStorage disabled or quota exceeded
**Solution**:
1. Check browser localStorage settings
2. Clear old localStorage data
3. Ensure cookies/storage enabled
4. Check available storage quota

### Turnstile widget not loading
**Cause**: Site key mismatch or network issues
**Solution**:
1. Verify TURNSTILE_SITE_KEY in config
2. Check domain whitelist in Cloudflare
3. Disable ad blockers
4. Try different network

### Upload progress stuck
**Cause**: Network timeout or large file size
**Solution**:
1. Check internet connection
2. Reduce file sizes (compress images)
3. Upload fewer files at once
4. Try again with stable connection

### "Rate limit exceeded" error
**Cause**: Too many campaign creation attempts
**Solution**:
1. Wait 1 hour before trying again
2. Contact support if genuine need
3. Check for duplicate submissions

---

## Best Practices

### For Users:
1. ✅ Have all documents ready before starting
2. ✅ Use high-quality cover images (1200x630px)
3. ✅ Write compelling, honest stories (300+ words)
4. ✅ Provide LAP letter when possible
5. ✅ Upload clear, legible documents
6. ✅ Set realistic funding goals
7. ✅ Choose appropriate category and subcategory
8. ✅ Review all information before submitting
9. ✅ Save draft if need to gather more info
10. ✅ Respond promptly to admin queries

### For Developers:
1. ✅ Always validate on both frontend and backend
2. ✅ Handle all upload errors gracefully
3. ✅ Clear auto-save data on successful submission
4. ✅ Invalidate relevant caches after creation
5. ✅ Log all errors for debugging
6. ✅ Monitor rate limiting effectiveness
7. ✅ Test with various file sizes and types
8. ✅ Ensure presigned URLs have correct permissions
9. ✅ Handle token expiration gracefully
10. ✅ Optimize database queries with indexes

---

## Conclusion

The campaign creation process is a comprehensive, multi-step workflow designed to ensure high-quality campaign submissions while providing an excellent user experience. The combination of progressive validation, auto-save functionality, real-time upload progress, and robust security measures creates a reliable system for campaign creation.

Key success factors:
- **User-Friendly**: 4-step wizard with clear instructions
- **Secure**: Multiple layers of validation and verification
- **Reliable**: Auto-save and error recovery
- **Transparent**: Real-time progress tracking
- **Scalable**: Rate limiting and caching strategies

For GitBook integration, this documentation provides complete technical specifications for both frontend and backend implementation details.
