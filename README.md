# House & Room Experience Rental Service - Database Design Documentation

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Database Architecture](#database-architecture)
3. [Entity-Relationship Model](#entity-relationship-model)
4. [Tables Documentation](#tables-documentation)
5. [Relationships Explained](#relationships-explained)
6. [Design Decisions](#design-decisions)
7. [Use Cases](#use-cases)
8. [Normalization Strategy](#normalization-strategy)

---

## 🎯 Project Overview

This is a **House & Room Experience Rental Service** database designed to support a marketplace platform similar to Airbnb. The system enables:

- **Hosts** to list their properties and experiences
- **Guests** to search, book, and review accommodations
- **Property Management** with amenities, availability, and images
- **Experience Management** with activities and booking capabilities
- **Reviews and Ratings** system for community trust

The database supports both **accommodation rentals** (houses/rooms) and **experience bookings** (tours, activities, etc.), making it a comprehensive hospitality platform.

---

## 🏗️ Database Architecture

### Tech Stack

- **Database Type**: Relational Database (SQL)
- **Normalization Level**: 3NF (Third Normal Form)
- **Total Tables**: 12
- **Relationships**: One-to-Many, Many-to-Many
- **Total Entities**: 10 core entities + 2 junction tables

### Key Principles

- ✅ Separation of concerns (users, listings, experiences kept separate)
- ✅ Data integrity through foreign keys
- ✅ Scalability with junction tables for many-to-many relationships
- ✅ Minimal data redundancy
- ✅ Support for future expansion

---

## 📊 Entity-Relationship Model

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│                         USERS (Core Entity)                     │
│                            (user_id)                            │
│                                                                 │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                ┌──────────────┼──────────────┐
                │              │              │
                ▼              ▼              ▼
           ┌─────────┐  ┌───────────┐  ┌────────────┐
           │LISTINGS │  │EXPERIENCES│  │ BOOKINGS   │
           └─────────┘  └───────────┘  └────────────┘
                │              │               │
        ┌───────┴──────┬───────┘         ┌─────┘
        ▼              ▼                 ▼
   ┌─────────────┐ ┌──────────────┐ ┌─────────┐
   │   IMAGES    │ │  AVAILABILITY│ │REVIEWS  │
   └─────────────┘ └──────────────┘ └─────────┘
        │
        ├──► AMENITIES (M:M via listing_amenities)
        │
        └──► ACTIVITIES (M:M via experience_activities)
```

---

## 📚 Tables Documentation

### 1. **USERS**

**Purpose**: Core user management for both hosts and guests

| Column          | Type         | Constraint                | Description                              |
| --------------- | ------------ | ------------------------- | ---------------------------------------- |
| `user_id`       | INT          | PK, AUTO_INCREMENT        | Unique identifier for each user          |
| `first_name`    | VARCHAR(100) | NOT NULL                  | User's first name                        |
| `last_name`     | VARCHAR(100) | NOT NULL                  | User's last name                         |
| `email`         | VARCHAR(255) | UNIQUE, NOT NULL          | Email address (login credential)         |
| `phone_number`  | VARCHAR(20)  | -                         | Contact phone number                     |
| `country`       | VARCHAR(100) | -                         | User's country                           |
| `role`          | VARCHAR(50)  | DEFAULT 'guest'           | Role: 'host', 'guest', or 'admin'        |
| `language`      | VARCHAR(20)  | DEFAULT 'en'              | Preferred language preference            |
| `is_host`       | BOOLEAN      | DEFAULT FALSE             | Quick flag: is user a host?              |
| `password_hash` | VARCHAR(255) | NOT NULL                  | Hashed password (never store plain text) |
| `created_at`    | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP | Account creation date                    |

**Why This Design?**

- Single `users` table reduces duplication (hosts and guests are both users)
- `is_host` flag allows quick filtering
- Email is UNIQUE to prevent duplicate registrations
- `password_hash` uses hashing for security (bcrypt/Argon2 recommended)

---

### 2. **LISTINGS**

**Purpose**: Property/accommodation listings created by hosts

| Column               | Type         | Constraint                | Description                                             |
| -------------------- | ------------ | ------------------------- | ------------------------------------------------------- |
| `listing_id`         | INT          | PK, AUTO_INCREMENT        | Unique listing identifier                               |
| `host_id`            | INT          | FK → users.user_id        | Who owns this property                                  |
| `title`              | VARCHAR(255) | NOT NULL                  | Listing title (e.g., "Cozy Studio in Downtown")         |
| `description`        | TEXT         | -                         | Detailed property description                           |
| `city`               | VARCHAR(100) | -                         | City where property is located                          |
| `country`            | VARCHAR(100) | -                         | Country of property                                     |
| `accommodation_type` | VARCHAR(50)  | -                         | Type: "entire home", "room", "shared", etc.             |
| `max_guests`         | INT          | NOT NULL                  | Maximum occupancy                                       |
| `price_per_night`    | INT          | NOT NULL                  | Nightly rate in cents (to avoid float precision issues) |
| `created_at`         | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP | When listing was created                                |

**Why This Design?**

- `host_id` links to users table (one host can have many listings)
- Price stored as INT (cents) instead of DECIMAL to avoid floating-point precision errors
- `accommodation_type` allows filtering by property type
- Separate table from users keeps data normalized

---

### 3. **LISTING_AMENITIES** (Junction Table)

**Purpose**: Maps many amenities to many listings (Many-to-Many relationship)

| Column       | Type | Constraint                    | Description           |
| ------------ | ---- | ----------------------------- | --------------------- |
| `listing_id` | INT  | FK → listings.listing_id, PK  | Composite primary key |
| `amenity_id` | INT  | FK → amenities.amenity_id, PK | Composite primary key |

**Why Junction Table?**

- Each listing can have multiple amenities (WiFi, Pool, Gym, etc.)
- Each amenity can be associated with many listings
- Reduces redundancy (amenities are referenced, not duplicated)
- Allows efficient queries: "Find all listings with WiFi"

**Example Data**:

```
listing_id  |  amenity_id
─────────────────────────
    1       |      1      (WiFi)
    1       |      2      (Pool)
    1       |      5      (Gym)
    2       |      1      (WiFi)
    2       |      3      (TV)
```

---

### 4. **AMENITIES**

**Purpose**: Catalog of all available amenities

| Column       | Type         | Constraint         | Description                                    |
| ------------ | ------------ | ------------------ | ---------------------------------------------- |
| `amenity_id` | INT          | PK, AUTO_INCREMENT | Unique amenity identifier                      |
| `name`       | VARCHAR(100) | NOT NULL           | Amenity name (e.g., "WiFi", "Pool", "Kitchen") |

**Why This Design?**

- Centralized amenity catalog prevents duplicates
- Allows consistent naming across all listings
- Easy to add new amenities without modifying existing data
- Enables dropdown/filtering UI components

---

### 5. **LISTING_IMAGES**

**Purpose**: Stores multiple images for each listing

| Column       | Type         | Constraint               | Description                                    |
| ------------ | ------------ | ------------------------ | ---------------------------------------------- |
| `image_id`   | INT          | PK, AUTO_INCREMENT       | Unique image identifier                        |
| `listing_id` | INT          | FK → listings.listing_id | Which listing owns this image                  |
| `image_url`  | VARCHAR(500) | NOT NULL                 | URL to the image (stored in CDN/cloud storage) |

**Why This Design?**

- Separate table allows multiple images per listing
- URLs point to cloud storage (AWS S3, Cloudinary, etc.)
- Doesn't store actual image data in DB (improves performance)
- Easy to add/remove images

---

### 6. **LISTING_AVAILABILITY**

**Purpose**: Tracks availability calendar for each listing

| Column            | Type | Constraint               | Description              |
| ----------------- | ---- | ------------------------ | ------------------------ |
| `availability_id` | INT  | PK, AUTO_INCREMENT       | Unique record identifier |
| `listing_id`      | INT  | FK → listings.listing_id | Which listing            |
| `start_date`      | DATE | NOT NULL                 | Date range starts        |
| `end_date`        | DATE | NOT NULL                 | Date range ends          |

**Why This Design?**

- Date ranges (not per-day records) reduce storage
- Example: Instead of 365 daily records per year, store one record: 2024-01-01 to 2024-12-31
- Efficiently finds availability: `WHERE start_date <= check_in AND end_date >= check_out`

**Constraint**: `start_date` should be `≤ end_date` (enforced in application)

---

### 7. **BOOKINGS**

**Purpose**: Records all property bookings

| Column          | Type        | Constraint                | Description                                 |
| --------------- | ----------- | ------------------------- | ------------------------------------------- |
| `booking_id`    | INT         | PK, AUTO_INCREMENT        | Unique booking identifier                   |
| `guest_id`      | INT         | FK → users.user_id        | Who booked                                  |
| `listing_id`    | INT         | FK → listings.listing_id  | Which property                              |
| `checkin_date`  | DATE        | NOT NULL                  | Check-in date                               |
| `checkout_date` | DATE        | NOT NULL                  | Check-out date                              |
| `guests_count`  | INT         | NOT NULL                  | Number of people                            |
| `total_price`   | INT         | NOT NULL                  | Total cost in cents                         |
| `status`        | VARCHAR(50) | DEFAULT 'pending'         | Status: 'pending', 'confirmed', 'cancelled' |
| `created_at`    | TIMESTAMP   | DEFAULT CURRENT_TIMESTAMP | Booking creation time                       |

**Why This Design?**

- Tracks guest + property + dates combination
- `status` field allows state management (pending → confirmed → completed/cancelled)
- `total_price` calculated at booking time (immutable for history)
- Supports cancellations and modifications

---

### 8. **REVIEWS**

**Purpose**: Guest reviews of bookings/properties

| Column        | Type | Constraint               | Description               |
| ------------- | ---- | ------------------------ | ------------------------- |
| `review_id`   | INT  | PK, AUTO_INCREMENT       | Unique review identifier  |
| `booking_id`  | INT  | FK → bookings.booking_id | Which booking is reviewed |
| `reviewer_id` | INT  | FK → users.user_id       | Who wrote the review      |
| `rating`      | INT  | CHECK (1-5)              | Rating: 1-5 stars         |
| `comment`     | TEXT | -                        | Written review text       |
| `created_at`  | DATE | DEFAULT CURRENT_DATE     | When review was posted    |

**Why This Design?**

- Links reviews to specific bookings (not just listings)
- Prevents duplicate reviews (one review per booking)
- `reviewer_id` enables filtering by reviewer or host response tracking
- Separate from bookings table keeps concerns separated

---

### 9. **EXPERIENCES**

**Purpose**: Unique experiences offered by hosts (tours, activities, etc.)

| Column           | Type         | Constraint         | Description                                  |
| ---------------- | ------------ | ------------------ | -------------------------------------------- |
| `experience_id`  | INT          | PK, AUTO_INCREMENT | Unique experience identifier                 |
| `host_id`        | INT          | FK → users.user_id | Host offering the experience                 |
| `title`          | VARCHAR(255) | NOT NULL           | Experience title (e.g., "Wine Tasting Tour") |
| `description`    | TEXT         | -                  | Detailed description                         |
| `city`           | VARCHAR(100) | -                  | Location city                                |
| `country`        | VARCHAR(100) | -                  | Location country                             |
| `language`       | VARCHAR(50)  | -                  | Experience language                          |
| `max_group_size` | INT          | NOT NULL           | Maximum participants                         |
| `price`          | INT          | NOT NULL           | Price per person in cents                    |

**Why This Design?**

- Separate from listings (different product type)
- Allows hosts to offer both accommodations AND experiences
- `language` field crucial for international experiences
- `price` is per person (unlike listings which are per night)

---

### 10. **ACTIVITIES**

**Purpose**: Catalog of activity types for experiences

| Column        | Type         | Constraint         | Description                                    |
| ------------- | ------------ | ------------------ | ---------------------------------------------- |
| `activity_id` | INT          | PK, AUTO_INCREMENT | Unique activity identifier                     |
| `name`        | VARCHAR(100) | NOT NULL           | Activity name (e.g., "Wine Tasting", "Hiking") |

**Why This Design?**

- Standardized activity catalog (like amenities)
- Prevents duplicate naming
- Enables experience filtering

---

### 11. **EXPERIENCE_ACTIVITIES** (Junction Table)

**Purpose**: Maps activities to experiences (Many-to-Many)

| Column          | Type | Constraint                         | Description  |
| --------------- | ---- | ---------------------------------- | ------------ |
| `experience_id` | INT  | FK → experiences.experience_id, PK | Composite PK |
| `activity_id`   | INT  | FK → activities.activity_id, PK    | Composite PK |

**Why Junction Table?**

- One experience can have multiple activities (hiking + camping + wildlife)
- Many experiences can include the same activity
- Efficient filtering: "Find all experiences with hiking"

---

### 12. **EXPERIENCE_IMAGES**

**Purpose**: Images for experiences

| Column          | Type         | Constraint                     | Description             |
| --------------- | ------------ | ------------------------------ | ----------------------- |
| `image_id`      | INT          | PK, AUTO_INCREMENT             | Unique image identifier |
| `experience_id` | INT          | FK → experiences.experience_id | Which experience        |
| `image_url`     | VARCHAR(500) | NOT NULL                       | URL to image            |

**Why This Design?**

- Same principle as listing_images
- Stores URLs, not actual images
- Multiple images per experience

---

## 🔗 Relationships Explained

### **One-to-Many (1:N) Relationships**

#### Users → Listings (1:N)

- **Cardinality**: One user can create many listings
- **Relationship**: `users.user_id` ← `listings.host_id`
- **Query Example**: "Get all listings by host_id = 5"

```sql
SELECT * FROM listings WHERE host_id = 5;
```

#### Users → Experiences (1:N)

- **Cardinality**: One host can offer many experiences
- **Relationship**: `users.user_id` ← `experiences.host_id`

#### Listings → Listing_Images (1:N)

- **Cardinality**: One listing can have many images
- **Relationship**: `listings.listing_id` ← `listing_images.listing_id`
- **Query Example**: "Get all images for listing_id = 10"

```sql
SELECT image_url FROM listing_images WHERE listing_id = 10;
```

#### Listings → Listing_Availability (1:N)

- **Cardinality**: One listing has many availability periods
- **Relationship**: `listings.listing_id` ← `listing_availability.listing_id`

#### Listings → Bookings (1:N)

- **Cardinality**: One listing can have many bookings
- **Relationship**: `listings.listing_id` ← `bookings.listing_id`

#### Users → Bookings (1:N)

- **Cardinality**: One guest can make many bookings
- **Relationship**: `users.user_id` ← `bookings.guest_id`

#### Experiences → Experience_Images (1:N)

- **Cardinality**: One experience has many images
- **Relationship**: `experiences.experience_id` ← `experience_images.experience_id`

#### Bookings → Reviews (1:N)

- **Cardinality**: One booking can have one review, but one user can review many bookings
- **Relationship**: `bookings.booking_id` ← `reviews.booking_id`

---

### **Many-to-Many (M:N) Relationships**

#### Listings ↔ Amenities (M:N)

- **Cardinality**: Many listings have many amenities
- **Junction Table**: `listing_amenities` (composite PK on both FKs)
- **Query Example**: "Find all listings with WiFi and Pool"

```sql
SELECT DISTINCT l.*
FROM listings l
JOIN listing_amenities la ON l.listing_id = la.listing_id
JOIN amenities a ON la.amenity_id = a.amenity_id
WHERE a.name IN ('WiFi', 'Pool');
```

#### Experiences ↔ Activities (M:N)

- **Cardinality**: Many experiences have many activities
- **Junction Table**: `experience_activities`
- **Query Example**: "Find all experiences offering hiking"

```sql
SELECT DISTINCT e.*
FROM experiences e
JOIN experience_activities ea ON e.experience_id = ea.experience_id
JOIN activities a ON ea.activity_id = a.activity_id
WHERE a.name = 'Hiking';
```

---

## 🎨 Design Decisions

### 1. **Why Separate Tables for Listings and Experiences?**

**Decision**: Instead of one "Products" table with a type field, we have separate tables.

**Reasoning**:

- Different data requirements (listings have `price_per_night`, experiences have `price` per person)
- Different relationships (experiences have `language`, listings don't necessarily need it)
- Cleaner queries without filtering by type
- Better scalability for future expansion
- Normalization principle: Each table represents a distinct entity

---

### 2. **Why Store Prices as INT (Cents) Instead of DECIMAL?**

**Decision**: `price_per_night INT` (stored as cents)

**Reasoning**:

- Avoids floating-point arithmetic errors
- Example: `$19.99` stored as `1999` cents
- Calculation: `SELECT total_price / 100 as price_dollars` in application
- Prevents rounding errors in financial calculations
- Ensures consistent behavior across different databases

---

### 3. **Why Separate Users Table for Both Hosts and Guests?**

**Decision**: Single `users` table with `is_host` flag, not separate tables.

**Reasoning**:

- Reduces data duplication (same person can be both host and guest)
- Simpler queries (no UNION statements needed)
- Supports future evolution (user can transition from guest to host)
- All authentication in one place

**Alternative Rejected**:

```sql
-- BAD: Duplicate user data
CREATE TABLE guests (guest_id, email, password, ...);
CREATE TABLE hosts (host_id, email, password, ...);
```

---

### 4. **Why Use Junction Tables for Many-to-Many?**

**Decision**: `listing_amenities` and `experience_activities` junction tables

**Reasoning**:

- Allows flexible association of amenities/activities
- Each amenity defined once in `amenities` table (no duplication)
- Easy to query: "Which amenities does listing have?"
- Follows database normalization (3NF)

**Alternative Rejected**:

```sql
-- BAD: Violates normalization, redundant data
CREATE TABLE listings (
    amenities JSON  -- Array of amenity IDs
);
```

---

### 5. **Why Store Images as URLs, Not Binary Data?**

**Decision**: `image_url VARCHAR(500)` pointing to CDN

**Reasoning**:

- Database stays lean and fast
- Images handled by specialized services (AWS S3, Cloudinary)
- Reduces database backup size
- Better scalability for millions of images
- Can serve images from global CDN for performance

---

### 6. **Why Status Field in Bookings?**

**Decision**: `status VARCHAR(50)` with values like 'pending', 'confirmed', 'cancelled'

**Reasoning**:

- Tracks booking lifecycle
- Supports cancellations without deleting data
- Maintains audit trail
- Enables business logic (e.g., show only confirmed bookings)
- Financial tracking (how many bookings were cancelled?)

**State Transitions**:

```
pending → confirmed → completed
         → cancelled
```

---

### 7. **Why Separate Reviews Table?**

**Decision**: Not embedded in bookings

**Reasoning**:

- Reviews are optional (not all bookings have reviews)
- Separate concerns (bookings manage reservations, reviews manage feedback)
- Allows future reviews for other items (hosts, experiences)
- Cleaner queries (don't need to filter NULL reviews)

---

## 📖 Use Cases

### Use Case 1: **Search & Book Property**

**User Story**: "As a guest, I want to search properties with WiFi and Pool in downtown area"

**Database Flow**:

```sql
-- Step 1: Find properties with specific amenities in location
SELECT DISTINCT l.listing_id, l.title, l.price_per_night, l.max_guests
FROM listings l
JOIN listing_amenities la ON l.listing_id = la.listing_id
JOIN amenities a ON la.amenity_id = a.amenity_id
WHERE l.city = 'Downtown'
  AND a.name IN ('WiFi', 'Pool')
  AND l.max_guests >= 2;

-- Step 2: Check availability
SELECT * FROM listing_availability
WHERE listing_id IN (results from step 1)
  AND start_date <= '2024-02-01'
  AND end_date >= '2024-02-10';

-- Step 3: Create booking
INSERT INTO bookings (guest_id, listing_id, checkin_date, checkout_date, guests_count, total_price, status)
VALUES (5, 23, '2024-02-01', '2024-02-10', 2, 89910, 'pending');
```

---

### Use Case 2: **Host Creates Property with Images**

**User Story**: "As a host, I want to list my apartment with 5 images and define amenities"

**Database Flow**:

```sql
-- Step 1: Create listing
INSERT INTO listings (host_id, title, city, country, accommodation_type, max_guests, price_per_night, created_at)
VALUES (7, 'Luxury Loft', 'New York', 'USA', 'entire home', 4, 29999, NOW());

-- Step 2: Add images
INSERT INTO listing_images (listing_id, image_url) VALUES
  (100, 'https://cdn.example.com/image1.jpg'),
  (100, 'https://cdn.example.com/image2.jpg'),
  (100, 'https://cdn.example.com/image3.jpg');

-- Step 3: Add amenities
INSERT INTO listing_amenities (listing_id, amenity_id) VALUES
  (100, 1),  -- WiFi
  (100, 2),  -- Pool
  (100, 5);  -- Gym

-- Step 4: Set availability
INSERT INTO listing_availability (listing_id, start_date, end_date)
VALUES (100, '2024-01-01', '2024-12-31');
```

---

### Use Case 3: **Guest Reviews After Booking**

**User Story**: "After my stay, I want to leave a 5-star review"

**Database Flow**:

```sql
-- Step 1: Find user's completed bookings
SELECT b.booking_id, b.listing_id, b.checkout_date
FROM bookings b
WHERE b.guest_id = 5
  AND b.status = 'completed'
  AND b.checkout_date < CURDATE();

-- Step 2: Leave review
INSERT INTO reviews (booking_id, reviewer_id, rating, comment, created_at)
VALUES (42, 5, 5, 'Amazing property! Very clean and friendly host.', NOW());

-- Step 3: Calculate average rating for listing
SELECT listing_id, AVG(rating) as avg_rating, COUNT(*) as total_reviews
FROM reviews r
JOIN bookings b ON r.booking_id = b.booking_id
GROUP BY b.listing_id;
```

---

### Use Case 4: **Host Views Bookings & Revenue**

**User Story**: "I want to see all my bookings this month and total revenue"

**Database Flow**:

```sql
-- Get all bookings for host's listings this month
SELECT b.booking_id, l.title, b.checkin_date, b.checkout_date, b.guests_count, b.total_price, b.status
FROM bookings b
JOIN listings l ON b.listing_id = l.listing_id
WHERE l.host_id = 7
  AND MONTH(b.created_at) = MONTH(CURDATE())
  AND YEAR(b.created_at) = YEAR(CURDATE());

-- Calculate total revenue
SELECT SUM(total_price) / 100 as total_revenue_dollars
FROM bookings b
JOIN listings l ON b.listing_id = l.listing_id
WHERE l.host_id = 7
  AND b.status = 'confirmed'
  AND MONTH(b.checkin_date) = MONTH(CURDATE());
```

---

### Use Case 5: **Discover Experiences**

**User Story**: "Find all hiking experiences in Switzerland"

**Database Flow**:

```sql
-- Find experiences with specific activity in location
SELECT DISTINCT e.experience_id, e.title, e.description, e.price, e.max_group_size
FROM experiences e
JOIN experience_activities ea ON e.experience_id = ea.experience_id
JOIN activities a ON ea.activity_id = a.activity_id
WHERE e.country = 'Switzerland'
  AND a.name = 'Hiking'
  AND e.price <= 10000  -- Max $100
ORDER BY e.price ASC;

-- Get experience images
SELECT image_url FROM experience_images WHERE experience_id = 15;
```

---

### Use Case 6: **Admin Analytics Dashboard**

**User Story**: "Get platform metrics: total users, bookings, revenue"

**Database Flow**:

```sql
-- Total users breakdown
SELECT
  COUNT(*) as total_users,
  SUM(CASE WHEN is_host = TRUE THEN 1 ELSE 0 END) as total_hosts,
  SUM(CASE WHEN is_host = FALSE THEN 1 ELSE 0 END) as total_guests
FROM users;

-- Revenue metrics
SELECT
  COUNT(*) as total_bookings,
  SUM(total_price) / 100 as total_revenue,
  AVG(total_price) / 100 as avg_booking_value
FROM bookings
WHERE status = 'confirmed';

-- Popular amenities
SELECT a.name, COUNT(*) as count
FROM amenities a
JOIN listing_amenities la ON a.amenity_id = la.amenity_id
GROUP BY a.amenity_id
ORDER BY count DESC
LIMIT 10;
```

---

## ✅ Normalization Strategy

### **What is Normalization?**

Normalization is the process of organizing database design to minimize redundancy and improve data integrity.

### **Our Database: 3rd Normal Form (3NF)**

#### **1NF (First Normal Form) - Atomic Values**

✅ **Satisfied**: Each cell contains a single value

- No arrays or JSON in columns
- `price_per_night INT` (not "price: {value, currency}")

#### **2NF (Second Normal Form) - No Partial Dependency**

✅ **Satisfied**: All non-key attributes depend on the entire primary key

- `listing_amenities` has composite key (listing_id, amenity_id)
- Both amenity_id and listing_id needed to uniquely identify a record
- No field depends on only part of the key

#### **3NF (Third Normal Form) - No Transitive Dependency**

✅ **Satisfied**: Non-key attributes don't depend on other non-key attributes

**Example - Why we don't store city_id in listings**:

```sql
-- BAD (violates 3NF):
listings(listing_id, city_id, city_name, country_id, country_name)
-- city_name depends on city_id, not on listing_id (transitive dependency)

-- GOOD (3NF compliant):
listings(listing_id, city, country)
-- All non-key attributes depend directly on listing_id
```

### **Denormalization Trade-offs**

In rare cases, we accept slight denormalization for performance:

- Example: Storing `max_guests` in listings instead of querying from a separate `RoomTypes` table
- Trade-off: Minimal redundancy vs. faster queries (most common operation)
- Could be normalized further, but not practical

---

## 🔐 Data Integrity Constraints

### **Primary Keys**

Ensures each record is unique:

```sql
listing_id PRIMARY KEY AUTO_INCREMENT
```

### **Foreign Keys**

Ensures referential integrity:

```sql
host_id INT, FOREIGN KEY (host_id) REFERENCES users(user_id) ON DELETE RESTRICT
```

- `ON DELETE RESTRICT`: Prevent deleting users with active listings
- Consider `ON DELETE CASCADE` for review deletions if booking deleted

### **NOT NULL Constraints**

Ensures required data:

```sql
title VARCHAR(255) NOT NULL
```

### **UNIQUE Constraints**

Prevents duplicates:

```sql
email VARCHAR(255) UNIQUE
```

### **CHECK Constraints**

Ensures valid data ranges:

```sql
rating INT CHECK (rating >= 1 AND rating <= 5)
guests_count INT CHECK (guests_count > 0)
```

---

## 📈 Future Enhancements

### **Potential Additions**:

1. **Payments Table**

   ```sql
   CREATE TABLE payments (
     payment_id INT PRIMARY KEY,
     booking_id INT FOREIGN KEY,
     amount INT,
     payment_method VARCHAR(50),
     status VARCHAR(50),
     created_at TIMESTAMP
   );
   ```

2. **Messages/Chat**

   ```sql
   CREATE TABLE messages (
     message_id INT PRIMARY KEY,
     sender_id INT FOREIGN KEY,
     recipient_id INT FOREIGN KEY,
     booking_id INT FOREIGN KEY,
     content TEXT,
     created_at TIMESTAMP
   );
   ```

3. **Ratings for Users (not just properties)**

   ```sql
   CREATE TABLE user_ratings (
     rating_id INT PRIMARY KEY,
     rated_user_id INT FOREIGN KEY,
     reviewer_id INT FOREIGN KEY,
     rating INT,
     booking_id INT FOREIGN KEY
   );
   ```

4. **Wishlists**
   ```sql
   CREATE TABLE wishlists (
     wishlist_id INT PRIMARY KEY,
     user_id INT FOREIGN KEY,
     listing_id INT FOREIGN KEY,
     added_at TIMESTAMP
   );
   ```

---

## 🎓 Key Takeaways

| Principle             | Why It Matters                                   |
| --------------------- | ------------------------------------------------ |
| **Separate concerns** | Listings ≠ Experiences; different data/workflows |
| **Junction tables**   | Support flexible many-to-many relationships      |
| **Normalization**     | Minimize redundancy, ensure consistency          |
| **Foreign keys**      | Maintain referential integrity                   |
| **Prices as cents**   | Avoid floating-point errors                      |
| **URL storage**       | Separate image delivery from database            |
| **Status fields**     | Track entity lifecycle without deleting data     |
| **One user table**    | Support both hosts and guests flexibly           |

---

## 📞 Support & Questions

For questions about this database design:

- Review the relationships diagram (`DB Design.svg`)
- Check specific use case examples above
- Consider the design decisions section for rationale

---

**Last Updated**: January 31, 2026
**Database Version**: 1.0
