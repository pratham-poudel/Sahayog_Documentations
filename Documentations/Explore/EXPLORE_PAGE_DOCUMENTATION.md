# Explore Page - Complete Technical Documentation

## **Overview**
The Explore page is the **primary discovery interface** for browsing campaigns on the platform. It features an **intelligent campaign mixing algorithm**, customizable banner system, advanced search and filtering capabilities, and smooth infinite scroll pagination. The system balances **visibility** (ensuring all campaigns get shown) with **prioritization** (highlighting important campaigns) to create an optimal user experience.

---

## **Key Features**

1. **Customizable Banner System**: Fully configurable rotating banners with custom styling
2. **Two Discovery Tabs**: Regular (smart mix) and Urgent (time-sensitive campaigns)
3. **Smart Algorithm**: Intelligent campaign mixing for optimal discovery (Regular tab)
4. **Urgency Scoring**: Special scoring system for urgent campaigns (Urgent tab)
5. **Enhanced Search**: Multi-field search with relevance scoring
6. **Advanced Filtering**: Category-based filtering with visual chips
7. **Multiple Sort Options**: 5 different sorting algorithms
8. **Infinite Scroll**: Smooth pagination with Intersection Observer
9. **URL State Management**: Shareable URLs with filter state
10. **Caching Strategy**: Redis caching with optimized TTLs
11. **Debounced Search**: 2-second delay to reduce API calls
12. **Loading States**: Skeleton loaders and loading indicators

---

## **Page Architecture**

```
┌─────────────────────────────────────────────────────────────┐
│ EXPLORE PAGE ARCHITECTURE                                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────┐              │
│  │ Banner Carousel (Auto-rotating)         │              │
│  │ - Custom slides with images/gradients   │              │
│  │ - Configurable buttons and links        │              │
│  └─────────────────────────────────────────┘              │
│                                                             │
│  ┌─────────────────────────────────────────┐              │
│  │ Tab Navigation                          │              │
│  │ [Regular] [Urgent]                      │              │
│  └─────────────────────────────────────────┘              │
│                                                             │
│  ┌─────────────────────────────────────────┐              │
│  │ Search & Filter Bar                     │              │
│  │ [Search Input] [Sort Dropdown]          │              │
│  │ [Category Chips: All, Education, ...]  │              │
│  └─────────────────────────────────────────┘              │
│                                                             │
│  ┌─────────────────────────────────────────┐              │
│  │ Results Info                            │              │
│  │ "Search results for 'X' • 25 campaigns" │              │
│  └─────────────────────────────────────────┘              │
│                                                             │
│  ┌─────────────────────────────────────────┐              │
│  │ Campaign Grid (3 columns)               │              │
│  │ [Card] [Card] [Card]                    │              │
│  │ [Card] [Card] [Card]                    │              │
│  │ ...infinite scroll...                   │              │
│  └─────────────────────────────────────────┘              │
│                                                             │
│  ┌─────────────────────────────────────────┐              │
│  │ Infinite Scroll Trigger                 │              │
│  │ [Loading More...] or [End of List]      │              │
│  └─────────────────────────────────────────┘              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## **FEATURE 1: Customizable Banner System**

### **Overview**
The banner system displays rotating slides with full customization control. Each slide can have custom colors, gradients, icons, buttons, and even background images.

### **Banner Configuration**

#### **Location**: `ExploreNew.jsx` → `bannerSlides` array

#### **Banner Structure**:
```javascript
{
  id: 1,
  title: "Make a Difference Today",
  titleColor: "text-white",                    // Tailwind color class
  subtitle: "Every contribution counts...",
  subtitleColor: "text-white/90",
  gradient: "from-emerald-600 to-teal-600",    // Gradient background
  icon: Heart,                                  // Lucide icon component
  iconColor: "text-white",
  badgeText: "Featured",
  badgeColor: "bg-white/20 text-white",
  illustration: "❤️",                           // Emoji illustration
  illustrationOpacity: "opacity-20 md:opacity-30",
  bgImage: null,                                // Background image URL (optional)
  imageOnly: false,                             // Set true for image-only banner
  imageLink: "https://example.com",             // Link for image-only banner
  imageLinkOpenInNewTab: true,
  button: {
    show: true,
    text: "Explore Now",
    link: "/explore?tab=regular",
    bgColor: "bg-black",
    textColor: "text-red-900",
    hoverBgColor: "hover:bg-gray-100",
    openInNewTab: false
  }
}
```

---

### **Banner Types**

**Type 1: Gradient Banner with Content**
```javascript
{
  id: 1,
  gradient: "from-emerald-600 to-teal-600",
  bgImage: null,
  imageOnly: false,
  // ... content fields (title, subtitle, button, etc.)
}
```

**Type 2: Background Image with Overlay**
```javascript
{
  id: 2,
  gradient: "from-blue-600 to-indigo-600",
  bgImage: "https://example.com/image.jpg",
  imageOnly: false,
  // ... content fields with overlay
}
```

**Type 3: Image-Only Banner (Clickable)**
```javascript
{
  id: 3,
  bgImage: "https://example.com/banner.jpg",
  imageOnly: true,
  imageLink: "https://example.com/about",
  imageLinkOpenInNewTab: true,
  // No content, just image with link
}
```

---

### **Banner Features**

**Auto-Rotation**:
- Slides change every 5 seconds
- Pauses on hover
- Manual navigation with arrows
- Dot indicators for direct access

**Animations**:
- Slide transitions: 500ms fade with horizontal movement
- Content fade-in: Staggered animation (200-300ms delays)
- Hover effects: Scale transform on image-only banners

**Responsive Design**:
- Text sizes adjust: `text-2xl sm:text-3xl md:text-4xl lg:text-5xl`
- Illustration hides on mobile, shows on desktop: `hidden md:block`
- Button padding adjusts: `px-4 py-2 sm:px-6 sm:py-3`

---

## **FEATURE 2: Regular Tab (Smart Algorithm)**

### **Frontend Flow**

#### **Component**: `ExploreNew.jsx`
#### **Hook**: `useExplore.getRegularCampaigns()`
#### **Purpose**: Discover campaigns with intelligent mixing

#### **User Actions**:
1. Navigate to Explore page (default: Regular tab)
2. Browse mixed campaigns (featured, high engagement, less funded, etc.)
3. Apply filters (category, search, sort)
4. Scroll to load more campaigns

---

### **API Request**

```http
GET /api/explore/regular?page=1&limit=12&category=Education&search=school&sortBy=smart
Headers: None (Public endpoint)
```

#### **Query Parameters**:
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 12, max: 24)
- `category`: Category filter (optional, e.g., "Education")
- `subcategory`: Subcategory filter (optional)
- `search`: Search term (optional, searches across multiple fields)
- `sortBy`: Sort algorithm (default: "smart")
  - `smart`: Intelligent mix of campaigns
  - `newest`: Recently created first
  - `endingSoon`: Ending soonest first
  - `leastFunded`: Lowest funding percentage first
  - `mostFunded`: Highest funding percentage first

---

### **Backend Route**

```javascript
router.get('/regular', 
    cacheMiddleware(generateExploreCacheKey('regular'), 60),  // 60s cache
    getRegularExplore
);
```

#### **Middleware Stack**:
1. **cacheMiddleware**: Redis caching with 60-second TTL
   - Cache key based on query parameters (hashed)
   - Reduces database load for repeated queries
2. **getRegularExplore**: Main controller processing

---

### **Backend Processing - Smart Algorithm**

#### **Controller**: `exploreController.getRegularExplore`

---

### **Smart Algorithm (Page 1)**

**Purpose**: Create an optimal mix that ensures:
- Featured campaigns get priority
- High engagement campaigns are visible
- Less funded campaigns get attention
- Ending soon campaigns are highlighted
- Recent campaigns are included

**Mix Percentages** (Page 1 only):
```javascript
Featured:        20% of results (randomly from featured pool)
High Engagement: 25% of results (many donors or high amounts)
Less Funded:     20% of results (need attention, <50% funded)
Ending Soon:     15% of results (ending within 7 days)
Random Recent:   20% of results (variety and freshness)
```

**Implementation**:
```javascript
if (page === 1) {
  const totalSlots = limit;
  
  // 1. Calculate slots for each category
  const featuredSlots = Math.ceil(totalSlots * 0.20);    // 20%
  const highEngagementSlots = Math.ceil(totalSlots * 0.25); // 25%
  const lessFundedSlots = Math.ceil(totalSlots * 0.20);  // 20%
  const endingSoonSlots = Math.ceil(totalSlots * 0.15);  // 15%
  const randomSlots = totalSlots - (featuredSlots + highEngagementSlots + 
                                     lessFundedSlots + endingSoonSlots);
  
  // 2. Fetch each category (with aggregation pipelines)
  const featured = await Campaign.aggregate([
    { $match: { ...baseMatch, isFeatured: true } },
    { $sample: { size: featuredSlots } }, // Random sampling
    ...commonStages
  ]);
  
  const highEngagement = await Campaign.aggregate([
    { $match: baseMatch },
    { $sort: { totalDonors: -1, amountRaised: -1 } },
    { $limit: highEngagementSlots },
    ...commonStages
  ]);
  
  const lessFunded = await Campaign.aggregate([
    { $match: baseMatch },
    ...commonStages,
    { $match: { percentageRaised: { $lt: 50 } } },
    { $sort: { percentageRaised: 1 } },
    { $limit: lessFundedSlots }
  ]);
  
  const endingSoon = await Campaign.aggregate([
    { $match: baseMatch },
    ...commonStages,
    { $match: { daysLeft: { $lte: 7, $gt: 0 } } },
    { $sort: { daysLeft: 1 } },
    { $limit: endingSoonSlots }
  ]);
  
  const random = await Campaign.aggregate([
    { $match: baseMatch },
    { $sample: { size: randomSlots } },
    ...commonStages
  ]);
  
  // 3. Merge all campaigns and remove duplicates
  const allCampaigns = [...featured, ...highEngagement, ...lessFunded, 
                        ...endingSoon, ...random];
  const uniqueCampaigns = Array.from(
    new Map(allCampaigns.map(c => [c._id.toString(), c])).values()
  );
  
  // 4. Shuffle for variety
  const shuffled = uniqueCampaigns.sort(() => Math.random() - 0.5);
  
  // 5. Return first 'limit' campaigns
  const campaigns = shuffled.slice(0, limit);
}
```

---

### **Regular Pagination (Page 2+)**

**Purpose**: Simple pagination for subsequent pages

**Implementation**:
```javascript
else {
  // For page 2 and beyond, use simple sorting
  const skip = (page - 1) * limit;
  
  const campaigns = await Campaign.aggregate([
    { $match: baseMatch },
    ...commonStages,
    { $sort: { createdAt: -1 } },  // Newest first
    { $skip: skip },
    { $limit: limit }
  ]);
}
```

---

### **Enhanced Search (Regular Tab)**

**Multi-Field Search with Scoring**:
```javascript
if (searchTerm && searchTerm.trim()) {
  const searchRegex = new RegExp(searchTerm.trim(), 'i');
  
  // Search across multiple fields with weighted scoring
  const searchScore = {
    $add: [
      { $cond: [{ $regexMatch: { input: '$title', regex: searchRegex } }, 100, 0] },
      { $cond: [{ $regexMatch: { input: '$creator.name', regex: searchRegex } }, 80, 0] },
      { $cond: [{ $regexMatch: { input: '$category', regex: searchRegex } }, 60, 0] },
      { $cond: [{ $regexMatch: { input: '$subcategory', regex: searchRegex } }, 50, 0] },
      { $cond: [{ $gt: [{ $size: { $filter: { input: '$tags', ... } } }, 0] }, 40, 0] },
      { $cond: [{ $regexMatch: { input: '$shortDescription', regex: searchRegex } }, 20, 0] },
      { $cond: [{ $regexMatch: { input: '$story', regex: searchRegex } }, 10, 0] }
    ]
  };
  
  // Sort by search score (highest first)
  { $sort: { searchScore: -1, createdAt: -1 } }
}
```

**Search Weights**:
- Title match: **100 points**
- Creator name match: **80 points**
- Category match: **60 points**
- Subcategory match: **50 points**
- Tag match: **40 points**
- Short description match: **20 points**
- Story match: **10 points**

---

### **Campaign Filtering**

**Active Campaigns with Grace Period**:
```javascript
const tenDaysAgo = new Date();
tenDaysAgo.setDate(tenDaysAgo.getDate() - 10);

const baseMatch = { 
  status: 'active',
  endDate: { $gte: tenDaysAgo }  // Show campaigns that ended within 10 days
};
```

**Purpose**: Allow recently ended campaigns to remain visible for 10 days

---

### **Sort Options (Regular Tab)**

**1. Smart Mix (Default)**:
- Uses intelligent mixing algorithm (Page 1)
- Simple newest-first sorting (Page 2+)

**2. Newest First**:
```javascript
{ $sort: { createdAt: -1 } }
```

**3. Ending Soon**:
```javascript
{ $sort: { daysLeft: 1, percentageRaised: -1 } }
// Secondary sort by funding % (show well-funded ones first among same days left)
```

**4. Least Funded**:
```javascript
{ $sort: { percentageRaised: 1, createdAt: -1 } }
```

**5. Most Funded**:
```javascript
{ $sort: { percentageRaised: -1, createdAt: -1 } }
```

---

### **Response Format (Regular Tab)**

```json
{
  "success": true,
  "count": 12,
  "total": 156,
  "pagination": {
    "page": 1,
    "limit": 12,
    "totalPages": 13,
    "hasNextPage": true,
    "hasPrevPage": false,
    "nextPage": 2,
    "prevPage": null
  },
  "campaigns": [
    {
      "_id": "campaign_id_123",
      "title": "Build School in Rural Nepal",
      "shortDescription": "Help us build a school for 200 children...",
      "category": "Education",
      "subcategory": "School Infrastructure",
      "coverImage": "https://storage.example.com/campaigns/abc123.jpg",
      "images": ["https://...", "https://..."],
      "targetAmount": 500000,
      "amountRaised": 350000,
      "totalDonors": 125,
      "percentageRaised": 70,
      "daysLeft": 15,
      "status": "active",
      "isFeatured": true,
      "tags": ["Education", "Infrastructure"],
      "creator": {
        "_id": "user_id_456",
        "name": "John Doe",
        "profilePictureUrl": "https://...",
        "isPremiumAndVerified": true
      },
      "endDate": "2026-01-18T00:00:00.000Z",
      "createdAt": "2025-12-15T00:00:00.000Z"
    }
    // ... more campaigns
  ],
  "debug": {
    "featured": 2,
    "highEngagement": 3,
    "lessFunded": 2,
    "endingSoon": 2,
    "random": 3
  }
}
```

---

## **FEATURE 3: Urgent Tab (Urgency Scoring)**

### **Frontend Flow**

#### **Component**: `ExploreNew.jsx`
#### **Hook**: `useExplore.getUrgentCampaigns()`
#### **Purpose**: Show time-sensitive campaigns that need immediate attention

#### **User Actions**:
1. Click "Urgent" tab
2. Browse urgent campaigns sorted by urgency
3. Apply filters and search
4. Scroll to load more

---

### **API Request**

```http
GET /api/explore/urgent?page=1&limit=12&category=Healthcare&sortBy=urgency
Headers: None (Public endpoint)
```

#### **Query Parameters**:
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 12, max: 24)
- `category`: Category filter (optional)
- `subcategory`: Subcategory filter (optional)
- `search`: Search term (optional)
- `sortBy`: Sort algorithm (default: "urgency")
  - `urgency`: Urgency score (days left + funding gap)
  - `newest`: Recently created first
  - `endingSoon`: Ending soonest first
  - `leastFunded`: Lowest funding percentage first
  - `mostFunded`: Highest funding percentage first

---

### **Backend Route**

```javascript
router.get('/urgent', 
    cacheMiddleware(generateExploreCacheKey('urgent'), 120),  // 120s cache
    getUrgentExplore
);
```

#### **Middleware Stack**:
1. **cacheMiddleware**: Redis caching with 120-second TTL (longer than regular)
   - Urgent campaigns change less frequently
   - Reduces load for urgent tab queries
2. **getUrgentExplore**: Main controller processing

---

### **Backend Processing - Urgency Algorithm**

#### **Controller**: `exploreController.getUrgentExplore`

**Filtering Logic**:
```javascript
const matchStage = { 
  status: 'active',
  tags: { $in: ['Urgent', 'urgent'] },  // Only campaigns tagged as "Urgent"
  endDate: { $gte: tenDaysAgo }         // 10-day grace period
};
```

---

### **Urgency Score Calculation**

**Formula**:
```javascript
urgencyScore = (daysLeft/30 * -50) + ((100 - percentageRaised) * -0.3)
```

**Components**:

**1. Time Urgency** (Days Left):
```javascript
timeUrgency = (daysLeft / 30) * -50

// Examples:
// 1 day left:  (1/30) * -50 = -1.67
// 7 days left: (7/30) * -50 = -11.67
// 30 days left: (30/30) * -50 = -50
```
- **Lower score** = more urgent (fewer days left)
- Normalized to 30 days
- Weight: -50 (heavy influence)

**2. Funding Gap Urgency**:
```javascript
fundingGapUrgency = (100 - percentageRaised) * -0.3

// Examples:
// 10% funded: (100-10) * -0.3 = -27
// 50% funded: (100-50) * -0.3 = -15
// 90% funded: (100-90) * -0.3 = -3
```
- **Lower score** = more urgent (larger funding gap)
- Weight: -0.3 (moderate influence)

**Combined Example**:
```javascript
Campaign A: 2 days left, 20% funded
urgencyScore = (2/30 * -50) + ((100-20) * -0.3)
             = -3.33 + -24
             = -27.33 (VERY URGENT)

Campaign B: 15 days left, 80% funded
urgencyScore = (15/30 * -50) + ((100-80) * -0.3)
             = -25 + -6
             = -31 (Less urgent)
```

**Sorting**:
```javascript
{ $sort: { urgencyScore: 1 } }  // Ascending = most urgent first (lowest scores)
```

---

### **Enhanced Search (Urgent Tab)**

**Same as Regular Tab**:
- Multi-field search with weighted scoring
- Searches: title (100), creator (80), category (60), subcategory (50), tags (40), description (20), story (10)
- When search active: sorts by `searchScore` first, then `urgencyScore`

---

### **Sort Options (Urgent Tab)**

**1. Urgency (Default)**:
```javascript
{ $sort: { urgencyScore: 1, createdAt: -1 } }
```

**2. Newest First**:
```javascript
{ $sort: { createdAt: -1 } }
```

**3. Ending Soon**:
```javascript
{ $sort: { daysLeft: 1, percentageRaised: -1 } }
```

**4. Least Funded**:
```javascript
{ $sort: { percentageRaised: 1, createdAt: -1 } }
```

**5. Most Funded**:
```javascript
{ $sort: { percentageRaised: -1, createdAt: -1 } }
```

---

### **Response Format (Urgent Tab)**

```json
{
  "success": true,
  "count": 8,
  "total": 23,
  "pagination": {
    "page": 1,
    "limit": 12,
    "totalPages": 2,
    "hasNextPage": true,
    "hasPrevPage": false,
    "nextPage": 2,
    "prevPage": null
  },
  "campaigns": [
    {
      "_id": "campaign_id_789",
      "title": "Emergency Medical Support",
      "shortDescription": "Urgent medical help needed...",
      "category": "Healthcare",
      "tags": ["Urgent", "Medical", "Emergency"],
      "targetAmount": 200000,
      "amountRaised": 50000,
      "percentageRaised": 25,
      "daysLeft": 3,
      "urgencyScore": -25.5,  // Very urgent
      "creator": {
        "_id": "user_id_789",
        "name": "Jane Smith",
        "profilePictureUrl": "https://...",
        "isPremiumAndVerified": false
      },
      "endDate": "2026-01-06T00:00:00.000Z",
      "createdAt": "2025-12-20T00:00:00.000Z"
    }
    // ... more urgent campaigns
  ]
}
```

---

## **FEATURE 4: Search Functionality**

### **Frontend Flow**

#### **Component**: `ExploreNew.jsx`
#### **Function**: `handleSearchInput(e)`
#### **Debounce**: 2 seconds after user stops typing

#### **User Experience**:
1. User types in search box
2. "Searching..." indicator appears
3. After 2 seconds of no typing → API call
4. Results update automatically
5. Clear button (X) to reset search

---

### **Debounced Search Implementation**

```javascript
const handleSearchInput = (e) => {
  const value = e.target.value;
  setSearchInput(value);  // Update input immediately
  
  // Clear existing timer
  if (searchDebounceTimer.current) {
    clearTimeout(searchDebounceTimer.current);
  }
  
  // Show searching indicator
  setIsSearching(true);
  
  // Set new timer - 2 second delay
  searchDebounceTimer.current = setTimeout(() => {
    setSearchTerm(value);  // Trigger API call
    setIsSearching(false);
  }, 2000);
};
```

**Benefits**:
- Reduces API calls (no call on every keystroke)
- Better server performance
- Smoother user experience
- Clear loading feedback

---

### **Search Clear Function**

```javascript
const handleSearchClear = () => {
  setSearchInput('');      // Clear input field
  setSearchTerm('');       // Clear search filter (triggers new fetch)
  setIsSearching(false);   // Hide searching indicator
  
  // Clear any pending timer
  if (searchDebounceTimer.current) {
    clearTimeout(searchDebounceTimer.current);
  }
};
```

---

## **FEATURE 5: Category Filtering**

### **Frontend Flow**

#### **Component**: `ExploreNew.jsx`
#### **Hook**: `useCategories()`
#### **Display**: Horizontal scrolling chips

#### **Categories Loaded From**:
- **API Endpoint**: `GET /api/campaigns/categories`
- **Fallback**: Default categories if API fails
  ```javascript
  [
    "Education", 
    "Healthcare", 
    "Disaster Relief", 
    "Community Development", 
    "Heritage Preservation", 
    "Environment", 
    "Water & Sanitation"
  ]
  ```

---

### **Category Selection**

```javascript
const handleCategoryChange = (category) => {
  setActiveCategory(category);
  // This triggers useEffect → fetchCampaigns → URL update
};
```

**Visual States**:
- **Active**: `bg-emerald-600 text-white shadow-md`
- **Inactive**: `bg-white text-gray-700 border border-gray-300 hover:bg-gray-50`

---

## **FEATURE 6: Sort Options**

### **Available Sorts**

| Sort Option | Label | Description |
|------------|-------|-------------|
| `smart` | Smart Mix | Intelligent campaign mixing (Regular) / Urgency score (Urgent) |
| `newest` | Newest First | Recently created campaigns first |
| `endingSoon` | Ending Soon | Campaigns ending soonest first |
| `leastFunded` | Least Funded | Campaigns with lowest funding percentage |
| `mostFunded` | Most Funded | Campaigns with highest funding percentage |

---

### **Sort Dropdown**

```javascript
const getSortLabel = () => {
  switch(sortBy) {
    case 'smart': return 'Smart Mix';
    case 'newest': return 'Newest First';
    case 'endingSoon': return 'Ending Soon';
    case 'leastFunded': return 'Least Funded';
    case 'mostFunded': return 'Most Funded';
    default: return 'Smart Mix';
  }
};
```

**Dropdown Features**:
- Click outside to close
- Active option highlighted: `bg-emerald-50 text-emerald-700 font-medium`
- Hover effect: `hover:bg-gray-100`

---

## **FEATURE 7: Infinite Scroll Pagination**

### **Frontend Implementation**

#### **Intersection Observer**:
```javascript
useEffect(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      if (entries[0].isIntersecting && hasMore && !loading && !isLoadingMoreRef.current) {
        isLoadingMoreRef.current = true;
        setIsLoadingMore(true);
        setPage(prev => prev + 1);  // Triggers fetchCampaigns
      }
    },
    { threshold: 0.1 }  // Trigger when 10% visible
  );
  
  if (observerTarget.current) {
    observer.observe(observerTarget.current);
  }
  
  return () => observer.disconnect();
}, [hasMore, loading]);
```

---

### **Loading States**

**Initial Load**:
```javascript
if (isInitialLoad && loading) {
  return <div className="grid ...">
    {[...Array(6)].map((_, i) => <CampaignCardSkeleton key={i} />)}
  </div>;
}
```

**Loading More**:
```javascript
{hasMore && isLoadingMore && (
  <div className="grid ...">
    {[...Array(3)].map((_, i) => <CampaignCardSkeleton key={i} />)}
  </div>
)}
```

**End of List**:
```javascript
{!hasMore && (
  <div className="text-center py-8 text-gray-500">
    <p>You've reached the end of the list</p>
  </div>
)}
```

---

### **Fetch Logic**

```javascript
const fetchCampaigns = async (pageNum, append = false) => {
  // Prevent duplicate requests
  if (isLoadingMoreRef.current && append) return;
  
  const options = {
    page: pageNum,
    limit: 12,
    category: activeCategory !== 'All Campaigns' ? activeCategory : null,
    search: searchTerm,
    sortBy: sortBy
  };
  
  const result = activeTab === 'regular' 
    ? await getRegularCampaigns(options)
    : await getUrgentCampaigns(options);
  
  if (append) {
    // Append to existing campaigns
    setCampaigns(prev => [...prev, ...result.campaigns]);
  } else {
    // Replace campaigns (new filter)
    setCampaigns(result.campaigns);
  }
  
  setHasMore(result.pagination?.hasNextPage || false);
  setTotalCampaigns(result.total || 0);
};
```

---

## **FEATURE 8: URL State Management**

### **Purpose**
- Share filtered explore views via URL
- Support browser back/forward buttons
- Preserve state on page refresh

---

### **URL Format**

```
/explore?tab=regular&category=Education&search=school&sortBy=endingSoon
```

---

### **URL Synchronization**

**Read URL on Load**:
```javascript
useEffect(() => {
  const searchParams = new URLSearchParams(window.location.search);
  
  const tab = searchParams.get('tab') || 'regular';
  const category = searchParams.get('category') || 'All Campaigns';
  const search = searchParams.get('search') || '';
  const sort = searchParams.get('sortBy') || 'smart';
  
  setActiveTab(tab);
  setActiveCategory(category);
  setSearchTerm(search);
  setSearchInput(search);
  setSortBy(sort);
}, [urlParams]);
```

**Update URL on Filter Change**:
```javascript
const updateURL = useCallback(() => {
  const params = new URLSearchParams();
  
  if (activeTab !== 'regular') params.set('tab', activeTab);
  if (activeCategory !== 'All Campaigns') params.set('category', activeCategory);
  if (searchTerm) params.set('search', searchTerm);
  if (sortBy !== 'smart') params.set('sortBy', sortBy);
  
  const newURL = params.toString() 
    ? `/explore?${params.toString()}` 
    : '/explore';
  
  window.history.replaceState({}, '', newURL);
}, [activeTab, activeCategory, searchTerm, sortBy]);
```

---

## **Caching Strategy**

### **Redis Caching**

**Regular Tab**:
```javascript
cacheMiddleware(generateExploreCacheKey('regular'), 60)
// 60-second TTL (1 minute)
```

**Urgent Tab**:
```javascript
cacheMiddleware(generateExploreCacheKey('urgent'), 120)
// 120-second TTL (2 minutes)
```

---

### **Cache Key Generation**

```javascript
const generateExploreCacheKey = (type) => (req) => {
  // Sort query params for consistent hashing
  const queryString = Object.entries(req.query)
    .sort()
    .map(([key, value]) => `${key}:${value}`)
    .join('|');
  
  // Generate MD5 hash of query string
  const hash = require('crypto')
    .createHash('md5')
    .update(queryString)
    .digest('hex');
  
  return `explore:${type}:${hash}`;
};
```

**Example Keys**:
```
explore:regular:a3f5d8e9c2b1...  (page=1&limit=12&category=Education)
explore:urgent:7b2c9a1d4e6f...   (page=1&limit=12&search=medical)
```

---

### **Cache Invalidation**

**Automatic**:
- TTL expiration (60s for regular, 120s for urgent)

**Manual** (when campaigns change):
```javascript
// After campaign creation, update, deletion
await clearCampaignCaches();
```

---

## **Database Operations**

### **Aggregation Pipeline**

**Common Stages**:
```javascript
// 1. Lookup creator
{
  $lookup: {
    from: 'users',
    localField: 'creator',
    foreignField: '_id',
    as: 'creator',
    pipeline: [
      {
        $project: {
          name: 1,
          profilePicture: 1,
          profilePictureUrl: 1,
          isPremiumAndVerified: 1
        }
      }
    ]
  }
}

// 2. Unwind creator array
{ $unwind: '$creator' }

// 3. Project fields (exclude sensitive data)
{
  $project: {
    amountWithdrawn: 0,
    pendingWithdrawals: 0,
    withdrawalRequests: 0
  }
}

// 4. Add computed fields
{
  $addFields: {
    percentageRaised: {
      $multiply: [
        { $divide: ['$amountRaised', '$targetAmount'] },
        100
      ]
    },
    daysLeft: {
      $max: [
        0,
        {
          $ceil: {
            $divide: [
              { $subtract: ['$endDate', new Date()] },
              86400000
            ]
          }
        }
      ]
    }
  }
}
```

---

### **Performance Optimizations**

**1. Indexes**:
```javascript
// Campaign model indexes
{ status: 1, endDate: 1 }          // For active campaigns filter
{ category: 1, status: 1 }         // For category filtering
{ tags: 1, status: 1 }             // For urgent campaigns
{ isFeatured: 1, status: 1 }       // For featured campaigns
{ createdAt: -1 }                  // For newest sorting
{ totalDonors: -1, amountRaised: -1 } // For high engagement
```

**2. Pagination**:
```javascript
{ $skip: (page - 1) * limit }
{ $limit: limit }
```

**3. Selective Projection**:
```javascript
// Exclude heavy fields not needed for listing
{
  $project: {
    story: 0,              // Large text field
    amountWithdrawn: 0,    // Not shown in cards
    pendingWithdrawals: 0,
    withdrawalRequests: 0
  }
}
```

**4. Efficient Sampling**:
```javascript
// For random selection (featured, random mix)
{ $sample: { size: featuredSlots } }
// More efficient than sort + limit for large collections
```

---

## **Frontend State Management**

### **State Variables**

```javascript
// Tab and filters
const [activeTab, setActiveTab] = useState('regular');
const [activeCategory, setActiveCategory] = useState('All Campaigns');
const [searchTerm, setSearchTerm] = useState('');
const [searchInput, setSearchInput] = useState('');  // Separate for debounce
const [sortBy, setSortBy] = useState('smart');

// Data
const [campaigns, setCampaigns] = useState([]);
const [page, setPage] = useState(1);
const [hasMore, setHasMore] = useState(true);
const [totalCampaigns, setTotalCampaigns] = useState(0);

// Loading states
const [isInitialLoad, setIsInitialLoad] = useState(true);
const [isSearching, setIsSearching] = useState(false);
const [isLoadingMore, setIsLoadingMore] = useState(false);
const [isFilterLoading, setIsFilterLoading] = useState(false);

// UI
const [showSortDropdown, setShowSortDropdown] = useState(false);
const [urlParams, setUrlParams] = useState('');

// Refs
const observerTarget = useRef(null);
const isLoadingMoreRef = useRef(false);
const searchDebounceTimer = useRef(null);
const sortDropdownRef = useRef(null);
const hasLoadedFromURL = useRef(false);
const isFirstRender = useRef(true);
```

---

### **Effect Dependencies**

**Reset on Filter Change**:
```javascript
useEffect(() => {
  if (!isFirstRender.current) {
    setPage(1);
    setCampaigns([]);
    setIsFilterLoading(true);
    fetchCampaigns(1, false);
    updateURL();
  }
}, [activeTab, activeCategory, searchTerm, sortBy]);
```

**Infinite Scroll**:
```javascript
useEffect(() => {
  // Setup Intersection Observer
}, [hasMore, loading, page, fetchCampaigns]);
```

**URL Navigation**:
```javascript
useEffect(() => {
  // Listen for popstate (back/forward)
  const handleNavigation = () => {
    setUrlParams(window.location.search);
  };
  
  window.addEventListener('popstate', handleNavigation);
  return () => window.removeEventListener('popstate', handleNavigation);
}, []);
```

---

## **Error Handling**

### **API Errors**

**Hook Level** (useExplore.js):
```javascript
try {
  const response = await axios.get(`${API_URL}/explore/regular?${params}`);
  
  if (response.data.success) {
    return { campaigns: response.data.campaigns, ... };
  } else {
    throw new Error(response.data.message || 'Failed to load campaigns');
  }
} catch (error) {
  console.error('Error loading regular campaigns:', error);
  toast({
    title: "Error loading campaigns",
    description: error.message,
    variant: "destructive"
  });
  return { campaigns: [], pagination: null, total: 0 };
}
```

---

### **Empty States**

**No Campaigns Found**:
```jsx
{campaigns.length === 0 && (
  <div className="text-center py-16">
    <Search className="w-16 h-16 mx-auto text-gray-400" />
    <h3 className="text-xl font-semibold text-gray-900 mb-2">
      No campaigns found
    </h3>
    <p className="text-gray-600">
      {searchTerm
        ? 'Try adjusting your search or filters'
        : 'No campaigns available at the moment'}
    </p>
  </div>
)}
```

---

### **Network Errors**

**Timeout Handling**:
```javascript
// axios default timeout
axios.defaults.timeout = 30000; // 30 seconds
```

**Retry Logic** (in toast):
```javascript
toast({
  title: "Error loading campaigns",
  description: "Please check your connection and try again",
  variant: "destructive"
});
```

---

## **SEO Optimization**

### **SEO Component**

```jsx
<SEO 
  title="Explore Campaigns" 
  description="Discover campaigns that need your support. Browse education, healthcare, disaster relief, and community development campaigns in Nepal."
  keywords="crowdfunding nepal, donate nepal, charity nepal, fundraising campaigns"
  canonicalUrl="https://www.sahayognepal.org/explore"
  ogUrl="https://www.sahayognepal.org/explore"
/>
```

---

### **URL Structure**

**Clean URLs**:
```
/explore                           (Default view)
/explore?tab=urgent                (Urgent campaigns)
/explore?category=Education        (Category filter)
/explore?search=school             (Search results)
```

**Benefits**:
- Search engine friendly
- Shareable links
- Meaningful URLs

---

## **Accessibility**

### **Keyboard Navigation**

**Banner Controls**:
```jsx
<button
  onClick={prevSlide}
  aria-label="Previous slide"
  className="..."
>
  <ChevronLeft className="w-6 h-6" />
</button>
```

**Sort Dropdown**:
```jsx
<button
  onClick={() => handleSortChange('smart')}
  className={sortBy === 'smart' ? 'bg-emerald-50 ...' : '...'}
>
  Smart Mix
</button>
```

---

### **Screen Reader Support**

**Tab Navigation**:
```jsx
<button
  onClick={() => handleTabChange('regular')}
  className={activeTab === 'regular' ? '...' : '...'}
  role="tab"
  aria-selected={activeTab === 'regular'}
>
  Regular
</button>
```

**Loading States**:
```jsx
{isSearching && (
  <div className="flex items-center gap-2" role="status" aria-live="polite">
    <Loader2 className="w-4 h-4 animate-spin" />
    <span>Searching...</span>
  </div>
)}
```

---

## **Best Practices**

### **For Users**

1. **Use Search**: Specific searches return more relevant results
2. **Apply Filters**: Combine category + sort for targeted discovery
3. **Check Urgent Tab**: Time-sensitive campaigns needing immediate help
4. **Share URLs**: Bookmark or share filtered views with others
5. **Scroll to Explore**: More campaigns load automatically as you scroll

---

### **For Developers**

1. **Debounce Search**: Always use debounce for search inputs (2s recommended)
2. **Cache Wisely**: Different TTLs based on data volatility (60s regular, 120s urgent)
3. **Optimize Queries**: Use aggregation pipelines, indexes, and selective projection
4. **Handle Loading**: Show skeletons for initial load, minimal indicators for more loading
5. **Prevent Duplicates**: Use refs to prevent double-fetching during infinite scroll
6. **Clean URLs**: Use query parameters for filters, not hash fragments
7. **Error Gracefully**: Always provide fallback data and clear error messages
8. **Test Algorithms**: Verify smart mix percentages and urgency scores with real data
9. **Monitor Performance**: Track cache hit rates, query times, API response times
10. **Responsive Design**: Test on mobile, tablet, desktop breakpoints

---

### **For System Administrators**

1. **Monitor Cache Hit Rate**: Should be >70% for explore endpoints
2. **Index Maintenance**: Regularly analyze slow queries and add indexes
3. **TTL Tuning**: Adjust cache TTLs based on campaign update frequency
4. **Load Balancing**: Distribute explore page requests across servers
5. **CDN Integration**: Serve campaign images via CDN
6. **Query Optimization**: Use MongoDB explain() to analyze query performance
7. **Rate Limiting**: Apply rate limits to prevent abuse (e.g., 100 req/min per IP)
8. **Logging**: Track search terms, popular categories for insights

---

## **Testing Scenarios**

### **1. Basic Navigation**
1. Visit /explore
2. Verify regular tab active by default
3. Verify campaigns load (grid layout)
4. Click urgent tab
5. Verify urgent campaigns load
6. Verify URL updates: `/explore?tab=urgent`

---

### **2. Search Functionality**
1. Type "school" in search box
2. Verify "Searching..." indicator appears
3. Wait 2 seconds
4. Verify API call made
5. Verify results filtered
6. Verify results count updated
7. Click clear (X) button
8. Verify search cleared

---

### **3. Category Filter**
1. Click "Education" category chip
2. Verify chip highlighted
3. Verify campaigns filtered by category
4. Verify URL: `/explore?category=Education`
5. Click "All Campaigns"
6. Verify all campaigns shown again

---

### **4. Sort Options**
1. Click sort dropdown
2. Select "Ending Soon"
3. Verify campaigns reorder
4. Verify URL: `/explore?sortBy=endingSoon`
5. Verify dropdown closes

---

### **5. Infinite Scroll**
1. Scroll to bottom
2. Verify loading skeletons appear
3. Verify more campaigns load
4. Continue scrolling
5. Verify "End of list" message when no more

---

### **6. URL Sharing**
1. Apply filters: Urgent + Healthcare + Search "medical"
2. Copy URL: `/explore?tab=urgent&category=Healthcare&search=medical`
3. Open URL in new tab
4. Verify all filters applied correctly
5. Verify results match

---

### **7. Banner Interaction**
1. Wait 5 seconds
2. Verify banner auto-rotates to next slide
3. Hover over banner
4. Verify auto-rotation pauses
5. Click left arrow
6. Verify slides to previous
7. Click dot indicator
8. Verify jumps to that slide

---

### **8. Edge Cases**

**No Results**:
- Search for "xyzabc123"
- Verify "No campaigns found" message
- Verify helpful suggestion shown

**Network Error**:
- Disconnect internet
- Try loading campaigns
- Verify error toast appears
- Verify user-friendly message

**Empty Category**:
- Select category with no campaigns
- Verify "No campaigns found" message
- Verify can switch to other categories

---

## **Performance Metrics**

### **Target Metrics**

| Metric | Target | Description |
|--------|--------|-------------|
| Initial Load Time | < 2s | Time to first contentful paint |
| Search Response | < 500ms | Time from API call to results |
| Cache Hit Rate | > 70% | Percentage of requests served from cache |
| Infinite Scroll Load | < 1s | Time to load next page |
| Banner Transition | 500ms | Smooth slide animation |

---

### **Optimization Checklist**

- ✅ Redis caching (60s regular, 120s urgent)
- ✅ Database indexes on common queries
- ✅ Aggregation pipelines (not multiple queries)
- ✅ Selective field projection
- ✅ Debounced search (2s delay)
- ✅ Lazy loading images
- ✅ Skeleton loaders
- ✅ Infinite scroll (not traditional pagination)
- ✅ CDN for static assets
- ✅ Image optimization (compressed, responsive)

---

## **API Summary**

| Endpoint | Method | Cache | Purpose |
|----------|--------|-------|---------|
| `/api/explore/regular` | GET | 60s | Get regular campaigns with smart mix |
| `/api/explore/urgent` | GET | 120s | Get urgent campaigns with urgency score |
| `/api/campaigns/categories` | GET | Long | Get available campaign categories |

---

## **Conclusion**

The Explore page is a **sophisticated discovery system** that balances multiple objectives:

**Key Strengths**:
- ✅ **Smart Algorithm**: Ensures all campaigns get visibility while prioritizing important ones
- ✅ **Dual Discovery**: Regular (smart mix) + Urgent (time-sensitive) tabs
- ✅ **Advanced Search**: Multi-field search with weighted scoring
- ✅ **Flexible Filtering**: Category chips + 5 sort options
- ✅ **Smooth UX**: Infinite scroll, debounced search, loading states
- ✅ **Shareable State**: URL-based filters for sharing
- ✅ **Performance**: Redis caching, optimized queries, efficient pagination
- ✅ **Customizable**: Banner system with full design control
- ✅ **Responsive**: Mobile-first design with adaptive layouts
- ✅ **SEO-Friendly**: Clean URLs, meta tags, semantic HTML

**Technical Highlights**:
- MongoDB aggregation pipelines
- Intersection Observer for infinite scroll
- Debounced search (2s delay)
- Redis caching with smart TTLs
- URL state management
- Weighted search scoring
- Urgency score algorithm
- Smart mixing algorithm

This Explore page provides an **optimal campaign discovery experience** that helps users find causes they care about while ensuring fair visibility for all campaigns on the platform.
