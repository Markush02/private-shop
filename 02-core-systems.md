# Kern-Systeme Definition

## 🏗️ System-Architektur Überblick

```mermaid
graph TB
    A[Frontend Layer] --> B[API Gateway]
    B --> C[Shop Service]
    B --> D[Content Service]
    B --> E[User Service]
    
    C --> F[Product DB]
    C --> G[Order DB]
    D --> H[Content DB]
    E --> I[User DB]
    
    J[n8n Automation] --> B
    K[External APIs] --> B
    
    style A fill:#e1f5fe
    style B fill:#f3e5f5
    style J fill:#fff3e0
    style K fill:#e8f5e8
```

## 1. Shop-System

### 1.1 Kern-Komponenten
```
📦 Product Management
├── Catalog Service (Produkte, Kategorien)
├── Inventory Service (Lagerbestände)
├── Pricing Service (Preise, Rabatte)
└── Media Service (Produktbilder)

🛒 Order Management  
├── Cart Service (Warenkorb-Logic)
├── Checkout Service (Bestellabwicklung)
├── Payment Service (Zahlungsabwicklung)
└── Shipping Service (Versandabwicklung)

👤 Customer Management
├── Profile Service (Kundendaten)
├── Address Service (Adressen)
└── History Service (Bestellhistorie)
```

### 1.2 Datenmodell Shop
```javascript
// Produkt
Product {
  id: string
  name: string
  description: string
  shortDescription: string
  sku: string
  
  // Kategorisierung
  categories: CategoryId[]
  tags: string[]
  
  // Preise & Varianten
  basePrice: decimal
  variants: ProductVariant[]
  
  // Inventory
  inventory: {
    trackInventory: boolean
    stock: number
    lowStockWarning: number
  }
  
  // SEO
  seo: {
    title: string
    description: string
    slug: string
    keywords: string[]
  }
  
  // Media
  images: ProductImage[]
  
  // Status
  status: 'active' | 'inactive' | 'discontinued'
  published: boolean
  
  // Metadata
  createdAt: datetime
  updatedAt: datetime
}

// Bestellung
Order {
  id: string
  orderNumber: string
  
  // Kunde
  customer: {
    id?: string  // null für Gäste
    email: string
    name: string
    phone?: string
  }
  
  // Adressen
  billingAddress: Address
  shippingAddress: Address
  
  // Artikel
  items: OrderItem[]
  
  // Summen
  totals: {
    subtotal: decimal
    tax: decimal
    shipping: decimal
    discount: decimal
    total: decimal
  }
  
  // Status
  paymentStatus: 'pending' | 'paid' | 'failed' | 'refunded'
  fulfillmentStatus: 'pending' | 'processing' | 'shipped' | 'delivered'
  
  // Metadata
  createdAt: datetime
  updatedAt: datetime
}
```

## 2. Content/Blog-System

### 2.1 Kern-Komponenten
```
📝 Content Management
├── Post Service (Blog-Posts)
├── Page Service (Statische Seiten)
├── Media Service (Bilder, Videos, PDFs)
└── SEO Service (Meta-Tags, Sitemaps)

🏷️ Taxonomie
├── Category Service (Kategorien)
├── Tag Service (Tags)
└── Author Service (Autoren)

🔍 Content Discovery
├── Search Service (Volltext-Suche)
├── Related Content (Ähnliche Posts)
└── Archive Service (Datum-basiert)
```

### 2.2 Datenmodell Content
```javascript
// Blog Post
BlogPost {
  id: string
  title: string
  slug: string
  content: string
  excerpt: string
  
  // Autor & Datum
  author: {
    id: string
    name: string
    email: string
  }
  publishedAt: datetime
  
  // Kategorisierung
  categories: CategoryId[]
  tags: string[]
  
  // SEO
  seo: {
    title: string
    description: string
    keywords: string[]
    ogImage?: string
  }
  
  // Media
  featuredImage?: string
  gallery: string[]
  
  // Status
  status: 'draft' | 'published' | 'scheduled' | 'archived'
  
  // Engagement
  views: number
  comments: Comment[]
  
  // Metadata
  createdAt: datetime
  updatedAt: datetime
}

// Seite (CMS)
Page {
  id: string
  title: string
  slug: string
  content: string
  template: string
  
  // Hierarchie
  parentId?: string
  sortOrder: number
  
  // SEO
  seo: SeoData
  
  // Status
  published: boolean
  
  // Metadata  
  createdAt: datetime
  updatedAt: datetime
}
```

## 3. User-Management System

### 3.1 Kern-Komponenten
```
👥 User Management
├── Auth Service (Login, Register, Reset)
├── Profile Service (Benutzerdaten)
├── Permission Service (Rollen & Rechte)
└── Session Service (Login-Sessions)

🔐 Security
├── Password Service (Hashing, Validation)
├── 2FA Service (Two-Factor Auth)
└── Audit Service (Login-Logs)
```

### 3.2 Datenmodell User
```javascript
// Benutzer
User {
  id: string
  email: string
  username?: string
  
  // Profile
  profile: {
    firstName: string
    lastName: string
    avatar?: string
    phone?: string
    birthDate?: date
  }
  
  // Adressen
  addresses: Address[]
  defaultBillingAddress?: AddressId
  defaultShippingAddress?: AddressId
  
  // Präferenzen
  preferences: {
    language: string
    currency: string
    newsletter: boolean
    notifications: NotificationSettings
  }
  
  // Security
  emailVerified: boolean
  twoFactorEnabled: boolean
  
  // Role & Permissions
  role: 'customer' | 'admin' | 'editor'
  permissions: string[]
  
  // Status
  status: 'active' | 'inactive' | 'suspended'
  
  // Metadata
  createdAt: datetime
  lastLoginAt: datetime
}
```

## 4. API-Design Prinzipien

### 4.1 REST API Konventionen
```
GET    /api/products          # Liste aller Produkte
GET    /api/products/{id}     # Einzelnes Produkt
POST   /api/products          # Neues Produkt
PUT    /api/products/{id}     # Produkt aktualisieren
DELETE /api/products/{id}     # Produkt löschen

GET    /api/orders            # Liste aller Bestellungen
POST   /api/orders            # Neue Bestellung
GET    /api/orders/{id}       # Einzelne Bestellung

GET    /api/posts             # Liste aller Blog-Posts
GET    /api/posts/{slug}      # Einzelner Post via Slug
```

### 4.2 Gemeinsame Datenstrukturen
```javascript
// Adresse
Address {
  id: string
  type: 'billing' | 'shipping'
  company?: string
  firstName: string
  lastName: string
  street: string
  street2?: string
  city: string
  postalCode: string
  country: string
  state?: string
}

// SEO Daten  
SeoData {
  title: string
  description: string
  keywords: string[]
  ogImage?: string
  ogTitle?: string
  ogDescription?: string
  canonical?: string
  noindex?: boolean
}
```

## 5. Integration-Vorbereitung

### 5.1 Event-System
```javascript
// Events für n8n Integration
Events {
  'order.created': OrderCreatedEvent
  'order.paid': OrderPaidEvent
  'product.low_stock': LowStockEvent
  'user.registered': UserRegisteredEvent
  'post.published': PostPublishedEvent
}
```

### 5.2 Webhook-Endpoints
```
POST /webhooks/n8n/order-automation
POST /webhooks/payment/success
POST /webhooks/shipping/tracking
```

## 6. Technologie-Entscheidungen (Vorläufig)

### 6.1 Kriterien für Tool-Auswahl
- **Schnelle Umsetzung:** MVP in 4-6 Wochen möglich
- **Erweiterbarkeit:** Modulare Architektur unterstützt
- **Community:** Aktive Entwicklung und Support
- **Kosten:** Vertretbar für Startphase
- **API-First:** Headless-fähig

### 6.2 Evaluation-Matrix
| Kriterium | Gewichtung | Shop-Tools | CMS-Tools | Frontend |
|-----------|------------|------------|-----------|----------|
| Time-to-Market | 30% | | | |
| Erweiterbarkeit | 25% | | | |
| API-Qualität | 20% | | | |
| Community | 15% | | | |
| Kosten | 10% | | | |

---

**Status:** In Definition | **Nächster Schritt:** Tool-Evaluation starten
