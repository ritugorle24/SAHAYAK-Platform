# Design Document: SAHAYAK Platform

## Overview

SAHAYAK is a two-layer digital ecosystem designed to eliminate fraud in handmade product marketplaces and empower Indian artisans. The platform addresses the critical problem where 66% of handmade products online are machine-made replicas, and middlemen take 40-60% of artisan income.

The system architecture is built around two primary layers:

1. **Trust Layer (Verification Engine)**: A multi-factor authentication system that verifies artisan identity through PAN validation, government certificate verification, liveness detection, geotagging, and duplicate detection. This layer generates SAHAYAK Digital IDs and QR-based digital passports.

2. **Growth Layer (Digital Utkarsh Hub)**: An educational and business empowerment platform providing multilingual training modules, business compliance education, direct product listing capabilities, and logistics integration.

The platform serves three primary user groups:
- **Artisans**: Craftspeople seeking verification and business tools
- **Buyers**: Customers seeking authentic handmade products
- **Administrators**: Platform operators managing verification and system integrity

### Key Design Principles

- **Security First**: All sensitive data encrypted at rest and in transit
- **Fraud Prevention**: Multi-layered verification with biometric and document validation
- **Accessibility**: Multilingual support for 10 Indian languages
- **Scalability**: Microservices architecture supporting millions of artisans
- **Offline Capability**: Mobile app supports offline training access
- **Government Integration**: Real-time API integration with government verification systems

## Architecture

### High-Level System Architecture

The SAHAYAK platform follows a microservices architecture with clear separation between the Trust Layer and Growth Layer. The system is designed for cloud deployment with horizontal scalability.

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client Layer                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   Web App    │  │  Mobile App  │  │  Admin Panel │          │
│  │  (React)     │  │(React Native)│  │   (React)    │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API Gateway Layer                           │
│              (Authentication, Rate Limiting, Routing)            │
└─────────────────────────────────────────────────────────────────┘
                              │
                ┌─────────────┴─────────────┐
                ▼                           ▼
┌───────────────────────────┐   ┌───────────────────────────┐
│      Trust Layer          │   │      Growth Layer         │
│  (Verification Engine)    │   │  (Digital Utkarsh Hub)    │
│                           │   │                           │
│  ┌─────────────────────┐ │   │  ┌─────────────────────┐ │
│  │ Identity Service    │ │   │  │ Training Service    │ │
│  │ - PAN Verification  │ │   │  │ - Content Delivery  │ │
│  │ - Certificate Check │ │   │  │ - Progress Tracking │ │
│  └─────────────────────┘ │   │  └─────────────────────┘ │
│                           │   │                           │
│  ┌─────────────────────┐ │   │  ┌─────────────────────┐ │
│  │ Biometric Service   │ │   │  │ Marketplace Service │ │
│  │ - Liveness Check    │ │   │  │ - Product Listings  │ │
│  │ - Duplicate Detect  │ │   │  │ - Search & Filter   │ │
│  └─────────────────────┘ │   │  └─────────────────────┘ │
│                           │   │                           │
│  ┌─────────────────────┐ │   │  ┌─────────────────────┐ │
│  │ Location Service    │ │   │  │ Logistics Service   │ │
│  │ - Geotagging        │ │   │  │ - Shipping Labels   │ │
│  │ - Cluster Mapping   │ │   │  │ - Tracking          │ │
│  └─────────────────────┘ │   │  └─────────────────────┘ │
│                           │   │                           │
│  ┌─────────────────────┐ │   │  ┌─────────────────────┐ │
│  │ Digital ID Service  │ │   │  │ Compliance Service  │ │
│  │ - ID Generation     │ │   │  │ - Document Storage  │ │
│  │ - QR Code Creation  │ │   │  │ - Expiry Tracking   │ │
│  └─────────────────────┘ │   │  └─────────────────────┘ │
└───────────────────────────┘   └───────────────────────────┘
                │                           │
                └───────────┬───────────────┘
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Integration Layer                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ Government   │  │  Logistics   │  │   Payment    │          │
│  │ APIs (PAN,   │  │  Partners    │  │   Gateway    │          │
│  │ Certificates)│  │  (Shipping)  │  │              │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Data Layer                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  PostgreSQL  │  │    Redis     │  │      S3      │          │
│  │  (Primary DB)│  │   (Cache)    │  │ (File Storage)│         │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
```

### Technology Stack

**Frontend:**
- Web Application: React with TypeScript
- Mobile Application: React Native
- Admin Panel: React with TypeScript
- State Management: Redux Toolkit
- UI Framework: Material-UI / Tailwind CSS

**Backend:**
- API Gateway: Kong or AWS API Gateway
- Microservices: Node.js with Express / Python with FastAPI
- Authentication: JWT with OAuth 2.0
- Real-time Communication: WebSocket (Socket.io)

**Data Storage:**
- Primary Database: PostgreSQL (relational data)
- Cache: Redis (session management, rate limiting)
- File Storage: AWS S3 or equivalent (images, documents, videos)
- Search Engine: Elasticsearch (product search)

**Infrastructure:**
- Cloud Provider: AWS / Google Cloud / Azure
- Container Orchestration: Kubernetes
- CI/CD: GitHub Actions / GitLab CI
- Monitoring: Prometheus + Grafana
- Logging: ELK Stack (Elasticsearch, Logstash, Kibana)

**External Integrations:**
- Government APIs: Income Tax PAN API, GI Registry API
- Biometric: Face recognition libraries (OpenCV, dlib, face-api.js)
- Maps: Google Maps API / OpenStreetMap
- SMS/Email: Twilio, SendGrid
- Logistics: Delhivery, Blue Dart APIs

## Components and Interfaces

### Trust Layer Components

#### 1. Identity Service

**Responsibility:** Validates artisan identity through PAN and government certificates.

**Key Functions:**
- `validatePANFormat(pan: string): boolean` - Validates PAN format against Indian tax authority pattern
- `verifyPANWithGovernment(pan: string): Promise<PANVerificationResult>` - Calls government API to verify PAN authenticity
- `extractPANDetails(pan: string, apiResponse: object): ArtisanIdentity` - Extracts legal name and PAN number
- `validateCertificate(certificate: Certificate): Promise<CertificateValidationResult>` - Validates GI Tag or Handloom Mark
- `extractCertificateDetails(certificate: Certificate): CertificateData` - Extracts certificate number, authority, expiration

**Interfaces:**
```typescript
interface PANVerificationResult {
  isValid: boolean;
  legalName: string;
  panNumber: string;
  errorMessage?: string;
}

interface Certificate {
  type: 'GI_TAG' | 'HANDLOOM_MARK';
  imageUrl: string;
  uploadedAt: Date;
}

interface CertificateValidationResult {
  isValid: boolean;
  certificateNumber: string;
  issuingAuthority: string;
  expirationDate: Date;
  errorMessage?: string;
}

interface ArtisanIdentity {
  legalName: string;
  panNumber: string;
  certificateData?: CertificateData;
}
```

**Dependencies:**
- Government PAN API
- Certificate Authority APIs
- Database for storing verification results

#### 2. Biometric Service

**Responsibility:** Performs liveness detection and duplicate profile detection using facial biometrics.

**Key Functions:**
- `captureLivenessVideo(sessionId: string): Promise<VideoCapture>` - Captures live video sequence
- `detectLiveness(video: VideoCapture): Promise<LivenessResult>` - Verifies real person presence
- `extractBiometricFeatures(video: VideoCapture): Promise<BiometricSignature>` - Extracts facial features
- `checkForDuplicates(signature: BiometricSignature): Promise<DuplicateCheckResult>` - Compares against existing profiles
- `storeBiometricSignature(artisanId: string, signature: BiometricSignature): Promise<void>` - Securely stores signature

**Interfaces:**
```typescript
interface VideoCapture {
  sessionId: string;
  videoData: Buffer;
  capturedAt: Date;
  deviceInfo: object;
}

interface LivenessResult {
  isLive: boolean;
  confidenceScore: number;
  failureReason?: string;
}

interface BiometricSignature {
  featureVector: number[];
  captureQuality: number;
  timestamp: Date;
}

interface DuplicateCheckResult {
  isDuplicate: boolean;
  matchedArtisanId?: string;
  similarityScore: number;
  threshold: number; // 0.95
}
```

**Dependencies:**
- Face recognition library (OpenCV, dlib)
- Database for storing biometric signatures (encrypted)
- Video processing infrastructure

#### 3. Location Service

**Responsibility:** Validates artisan location through GPS geotagging and assigns to craft clusters.

**Key Functions:**
- `captureGPSCoordinates(deviceId: string): Promise<GPSCoordinates>` - Captures GPS from device
- `validateIndianTerritory(coords: GPSCoordinates): boolean` - Checks if coordinates are within India
- `validateClusterProximity(coords: GPSCoordinates, clusterName: string): Promise<ProximityResult>` - Verifies 50km proximity
- `assignToCluster(artisanId: string, coords: GPSCoordinates, craftType: string): Promise<Cluster>` - Assigns artisan to cluster
- `storeVerifiedLocation(artisanId: string, coords: GPSCoordinates): Promise<void>` - Stores location with timestamp

**Interfaces:**
```typescript
interface GPSCoordinates {
  latitude: number;
  longitude: number;
  accuracy: number;
  capturedAt: Date;
}

interface ProximityResult {
  isWithinRange: boolean;
  distanceKm: number;
  clusterLocation: GPSCoordinates;
  requiresManualReview: boolean;
}

interface Cluster {
  id: string;
  name: string;
  location: GPSCoordinates;
  radius: number; // 50km
  craftTypes: string[];
  memberCount: number;
  isEstablished: boolean; // true if >= 50 members
}
```

**Dependencies:**
- GPS/Location services
- Geographic calculation libraries
- Cluster database

#### 4. Digital ID Service

**Responsibility:** Generates unique SAHAYAK Digital IDs and QR-based digital passports.

**Key Functions:**
- `generateDigitalID(): string` - Creates globally unique ID
- `createDigitalPassport(artisan: VerifiedArtisan): DigitalPassport` - Creates passport with artisan data
- `generateQRCode(passport: DigitalPassport): Promise<QRCode>` - Encodes passport into QR
- `verifyQRCode(qrData: string): Promise<DigitalPassport>` - Decodes and validates QR code
- `updateVerificationStatus(artisanId: string, status: VerificationStatus): Promise<void>` - Updates status

**Interfaces:**
```typescript
interface VerifiedArtisan {
  legalName: string;
  panNumber: string;
  craftType: string;
  clusterLocation: string;
  certificateDetails: CertificateData;
  verificationDate: Date;
}

interface DigitalPassport {
  digitalId: string;
  artisanName: string;
  craftType: string;
  clusterLocation: string;
  verificationDate: Date;
  certificateNumber: string;
  expirationDate: Date;
  qrCodeUrl: string;
}

interface QRCode {
  imageData: Buffer;
  downloadUrl: string;
  encodedData: string;
}

type VerificationStatus = 'pending' | 'verified' | 'rejected' | 'suspended';
```

**Dependencies:**
- UUID generation library
- QR code generation library
- Database for storing digital IDs

### Growth Layer Components

#### 5. Training Service

**Responsibility:** Delivers multilingual training content and tracks artisan progress.

**Key Functions:**
- `getAvailableLanguages(): string[]` - Returns supported languages
- `loadTrainingModules(language: string): Promise<TrainingModule[]>` - Loads modules in selected language
- `getModuleContent(moduleId: string, language: string): Promise<ModuleContent>` - Retrieves content
- `recordModuleStart(artisanId: string, moduleId: string): Promise<void>` - Records start timestamp
- `updateProgress(artisanId: string, moduleId: string, percentage: number): Promise<void>` - Updates completion
- `assessKnowledge(artisanId: string, moduleId: string, answers: object): Promise<AssessmentResult>` - Evaluates quiz
- `issueCertificate(artisanId: string, moduleId: string): Promise<Certificate>` - Issues completion certificate

**Interfaces:**
```typescript
interface TrainingModule {
  id: string;
  title: string;
  description: string;
  category: 'digital_skills' | 'business_compliance' | 'marketing' | 'quality';
  language: string;
  duration: number; // minutes
  contentTypes: ('text' | 'audio' | 'video')[];
}

interface ModuleContent {
  moduleId: string;
  sections: ContentSection[];
  quiz: Quiz;
}

interface ContentSection {
  id: string;
  title: string;
  textContent?: string;
  audioUrl?: string;
  videoUrl?: string;
  order: number;
}

interface AssessmentResult {
  passed: boolean;
  score: number;
  totalQuestions: number;
  correctAnswers: number;
  passingScore: number; // 70%
  feedback: string[];
}
```

**Dependencies:**
- Content Management System
- Video/Audio streaming service
- Database for progress tracking

#### 6. Marketplace Service

**Responsibility:** Manages product listings, search, and buyer discovery.

**Key Functions:**
- `createProductListing(artisanId: string, product: ProductData): Promise<ProductListing>` - Creates listing
- `validateProductImages(images: File[]): Promise<ValidationResult>` - Validates image count and size
- `attachDigitalID(listingId: string, digitalId: string): Promise<void>` - Links digital ID to listing
- `searchProducts(query: string, filters: SearchFilters): Promise<SearchResult[]>` - Searches products
- `getProductDetails(listingId: string): Promise<ProductDetails>` - Retrieves product with artisan info
- `updateInventory(listingId: string, quantity: number): Promise<void>` - Updates stock count
- `rankSearchResults(results: SearchResult[]): SearchResult[]` - Ranks verified artisans higher

**Interfaces:**
```typescript
interface ProductData {
  name: string;
  description: string;
  price: number;
  images: File[];
  craftCategory: string;
  inventory: number;
}

interface ProductListing {
  id: string;
  artisanId: string;
  digitalId: string;
  productData: ProductData;
  verificationStatus: VerificationStatus;
  createdAt: Date;
  updatedAt: Date;
  versionHistory: ProductVersion[];
}

interface SearchFilters {
  craftType?: string;
  priceRange?: { min: number; max: number };
  clusterLocation?: string;
  verificationStatus?: VerificationStatus;
}

interface SearchResult {
  listingId: string;
  productName: string;
  price: number;
  imageUrl: string;
  artisanName: string;
  verificationBadge: boolean;
  clusterLocation: string;
  relevanceScore: number;
}

interface ProductDetails extends ProductListing {
  artisanInfo: {
    name: string;
    digitalPassport: DigitalPassport;
    clusterLocation: string;
    rating: number;
  };
}
```

**Dependencies:**
- Elasticsearch for search
- Image storage (S3)
- Database for product data

#### 7. Logistics Service

**Responsibility:** Integrates with logistics partners for shipping and tracking.

**Key Functions:**
- `getLogisticsPartners(): Promise<LogisticsPartner[]>` - Returns available partners
- `calculateShippingRates(order: Order): Promise<ShippingRate[]>` - Gets rates from all partners
- `generateShippingLabel(order: Order, partnerId: string): Promise<ShippingLabel>` - Creates label
- `schedulePickup(order: Order, pickupTime: Date): Promise<PickupConfirmation>` - Schedules pickup
- `trackShipment(trackingNumber: string): Promise<TrackingInfo>` - Gets tracking status
- `notifyDeliveryStatus(orderId: string, status: DeliveryStatus): Promise<void>` - Sends notifications

**Interfaces:**
```typescript
interface LogisticsPartner {
  id: string;
  name: string;
  apiEndpoint: string;
  supportedRegions: string[];
}

interface Order {
  orderId: string;
  artisanId: string;
  buyerId: string;
  pickupAddress: Address;
  deliveryAddress: Address;
  packageDetails: PackageDetails;
}

interface ShippingRate {
  partnerId: string;
  partnerName: string;
  rate: number;
  estimatedDeliveryDays: number;
}

interface ShippingLabel {
  labelUrl: string;
  trackingNumber: string;
  partnerId: string;
  generatedAt: Date;
}

interface TrackingInfo {
  trackingNumber: string;
  currentStatus: DeliveryStatus;
  statusHistory: StatusUpdate[];
  estimatedDelivery: Date;
}

type DeliveryStatus = 'pending' | 'picked_up' | 'in_transit' | 'out_for_delivery' | 'delivered' | 'failed';
```

**Dependencies:**
- Logistics partner APIs (Delhivery, Blue Dart)
- Notification service
- Database for order tracking

#### 8. Compliance Service

**Responsibility:** Manages business compliance documents and expiry tracking.

**Key Functions:**
- `uploadComplianceDocument(artisanId: string, document: ComplianceDocument): Promise<void>` - Stores document
- `getComplianceStatus(artisanId: string): Promise<ComplianceStatus>` - Returns compliance overview
- `checkExpiringDocuments(): Promise<ExpiringDocument[]>` - Finds documents expiring in 30 days
- `sendExpiryReminders(documents: ExpiringDocument[]): Promise<void>` - Sends reminders
- `linkGovernmentPortals(documentType: string): string[]` - Returns relevant portal links

**Interfaces:**
```typescript
interface ComplianceDocument {
  type: 'business_registration' | 'gst_certificate' | 'tax_filing' | 'other';
  documentUrl: string;
  issueDate: Date;
  expiryDate?: Date;
  issuingAuthority: string;
}

interface ComplianceStatus {
  artisanId: string;
  documents: ComplianceDocument[];
  completedTraining: string[];
  missingDocuments: string[];
  expiringDocuments: ExpiringDocument[];
}

interface ExpiringDocument {
  artisanId: string;
  documentType: string;
  expiryDate: Date;
  daysUntilExpiry: number;
}
```

**Dependencies:**
- Document storage (S3)
- Notification service
- Database for compliance records

### API Gateway

**Responsibility:** Routes requests, handles authentication, rate limiting, and request validation.

**Key Functions:**
- `authenticateRequest(token: string): Promise<AuthResult>` - Validates JWT tokens
- `authorizeAccess(userId: string, resource: string, action: string): boolean` - Checks permissions
- `rateLimitCheck(userId: string, endpoint: string): boolean` - Enforces rate limits
- `routeRequest(request: Request): Promise<Response>` - Routes to appropriate microservice
- `logRequest(request: Request, response: Response): void` - Logs for monitoring

**Rate Limits:**
- Verification API: 10 requests per hour per user
- Search API: 100 requests per minute per user
- Product Listing API: 50 requests per hour per artisan
- Government API calls: Respects external API limits with retry logic

**Authentication Flow:**
1. User logs in with credentials
2. API Gateway validates credentials
3. JWT token issued with user role and permissions
4. Token included in subsequent requests
5. Gateway validates token on each request
6. Token expires after 24 hours (refresh token valid for 30 days)

## Data Models

### Core Entities

#### Artisan
```typescript
interface Artisan {
  id: string; // UUID
  digitalId?: string; // SAHAYAK Digital ID (after verification)
  legalName: string;
  panNumber: string; // Encrypted
  phoneNumber: string;
  email: string;
  verificationStatus: VerificationStatus;
  craftType: string;
  clusterId?: string;
  location: GPSCoordinates;
  biometricSignature: string; // Encrypted hash
  certificateData?: CertificateData;
  createdAt: Date;
  updatedAt: Date;
  verifiedAt?: Date;
  statusHistory: StatusChange[];
}

interface StatusChange {
  previousStatus: VerificationStatus;
  newStatus: VerificationStatus;
  changedBy: string; // Admin ID
  reason: string;
  timestamp: Date;
}
```

#### Buyer
```typescript
interface Buyer {
  id: string;
  name: string;
  email: string;
  phoneNumber: string;
  addresses: Address[];
  orderHistory: string[]; // Order IDs
  savedArtisans: string[]; // Artisan IDs
  preferences: BuyerPreferences;
  createdAt: Date;
}

interface BuyerPreferences {
  preferredCraftTypes: string[];
  preferredClusters: string[];
  priceRange: { min: number; max: number };
  language: string;
}
```

#### Product
```typescript
interface Product {
  id: string;
  artisanId: string;
  digitalId: string; // Artisan's SAHAYAK Digital ID
  name: string;
  description: string;
  price: number;
  currency: string; // INR
  images: string[]; // S3 URLs
  craftCategory: string;
  inventory: number;
  isActive: boolean;
  verificationStatus: VerificationStatus;
  createdAt: Date;
  updatedAt: Date;
  versions: ProductVersion[];
  views: number;
  sales: number;
}

interface ProductVersion {
  versionNumber: number;
  changes: object;
  updatedAt: Date;
  updatedBy: string;
}
```

#### Cluster
```typescript
interface Cluster {
  id: string;
  name: string;
  location: GPSCoordinates;
  radius: number; // 50km
  craftTypes: string[];
  memberCount: number;
  isEstablished: boolean; // >= 50 members
  averageRating: number;
  representativeProducts: string[]; // Product IDs
  createdAt: Date;
  updatedAt: Date;
}
```

#### Training Progress
```typescript
interface TrainingProgress {
  artisanId: string;
  moduleId: string;
  startedAt: Date;
  completedAt?: Date;
  completionPercentage: number;
  lastAccessedAt: Date;
  quizAttempts: QuizAttempt[];
  certificateIssued: boolean;
  certificateUrl?: string;
}

interface QuizAttempt {
  attemptNumber: number;
  score: number;
  passed: boolean;
  attemptedAt: Date;
  answers: object;
}
```

#### Order
```typescript
interface Order {
  id: string;
  buyerId: string;
  artisanId: string;
  productId: string;
  quantity: number;
  totalAmount: number;
  orderStatus: OrderStatus;
  paymentStatus: PaymentStatus;
  shippingDetails: ShippingDetails;
  createdAt: Date;
  updatedAt: Date;
  statusHistory: OrderStatusChange[];
}

interface ShippingDetails {
  trackingNumber?: string;
  logisticsPartner?: string;
  pickupAddress: Address;
  deliveryAddress: Address;
  shippingLabel?: string;
  estimatedDelivery?: Date;
  actualDelivery?: Date;
}

type OrderStatus = 'pending' | 'confirmed' | 'shipped' | 'delivered' | 'cancelled';
type PaymentStatus = 'pending' | 'completed' | 'failed' | 'refunded';
```

#### Verification Session
```typescript
interface VerificationSession {
  id: string;
  artisanId: string;
  sessionStatus: 'in_progress' | 'completed' | 'failed';
  steps: VerificationStep[];
  startedAt: Date;
  completedAt?: Date;
  failureReason?: string;
}

interface VerificationStep {
  stepName: 'pan_verification' | 'certificate_validation' | 'liveness_detection' | 'geolocation' | 'duplicate_check';
  status: 'pending' | 'in_progress' | 'completed' | 'failed';
  attemptedAt?: Date;
  completedAt?: Date;
  result?: object;
  errorMessage?: string;
}
```

### Database Schema Overview

**PostgreSQL Tables:**

1. **artisans** - Core artisan data with verification status
2. **buyers** - Buyer accounts and preferences
3. **products** - Product listings with versioning
4. **clusters** - Geographic craft clusters
5. **orders** - Order transactions and shipping
6. **training_modules** - Training content metadata
7. **training_progress** - Artisan learning progress
8. **verification_sessions** - Verification attempt tracking
9. **compliance_documents** - Business compliance records
10. **audit_logs** - System activity audit trail

**Indexes:**
- artisans: `pan_number`, `digital_id`, `verification_status`, `cluster_id`
- products: `artisan_id`, `craft_category`, `verification_status`, `is_active`
- orders: `buyer_id`, `artisan_id`, `order_status`, `created_at`
- training_progress: `artisan_id`, `module_id`, `completion_percentage`

**Redis Cache:**
- Session tokens (TTL: 24 hours)
- Rate limiting counters (TTL: 1 hour)
- Search results cache (TTL: 15 minutes)
- Frequently accessed artisan profiles (TTL: 1 hour)

**S3 Buckets:**
- `sahayak-documents` - PAN cards, certificates (encrypted)
- `sahayak-biometrics` - Biometric data (encrypted, restricted access)
- `sahayak-products` - Product images
- `sahayak-training` - Training videos and audio
- `sahayak-qr-codes` - Generated QR codes

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

