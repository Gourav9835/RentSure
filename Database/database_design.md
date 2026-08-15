# RentSure Database Design

## 1. User Management

### users
Stores all users of the RentSure platform.

Roles:
- TENANT
- OWNER
- ADMIN

### tenant_profiles
Stores additional information about tenants.

### owner_profiles
Stores additional information about property owners.


## 2. Property Management

### properties
Stores the main information about rental properties.

### property_locations
Stores address and PostGIS location information.

### property_images
Stores property photographs.

### property_documents
Stores references to property verification documents.

### amenities
Stores available property facilities.

### property_amenities
Connects properties with their amenities.

### property_availability
Stores whether a property is currently available.


## 3. Verification and Trust

### verification_requests
Manages owner and property verification.

### trust_scores
Stores the Property Trust Score out of 100.


## 4. Smart Recommendation

### tenant_preferences
Stores what type of property a tenant wants.

### recommendation_results
Stores property recommendation results and match scores.


## 5. Location Intelligence

### nearby_facilities
Stores hospitals, schools, markets, ATMs, bus stops, restaurants, etc.

PostGIS will be used for:
- Property coordinates
- Distance calculation
- Radius-based property search
- Nearby facility search


## 6. User Interaction

### saved_properties
Stores properties saved by tenants.

### enquiries
Stores communication/enquiry requests between tenants and owners.

### reviews
Stores property/owner reviews.

### reports
Stores reports about suspicious or incorrect properties.


## 7. System Management

### notifications
Stores system notifications.

### audit_logs
Stores important system activities for security and administration.


# Main Relationships

Users
 |
 +-- Tenant Profiles
 |
 +-- Owner Profiles
          |
          +-- Properties
                    |
                    +-- Property Images
                    |
                    +-- Property Documents
                    |
                    +-- Property Locations
                    |
                    +-- Property Amenities
                    |
                    +-- Property Availability
                    |
                    +-- Verification
                    |
                    +-- Trust Score


Tenant
 |
 +-- Tenant Preferences
 |
 +-- Saved Properties
 |
 +-- Enquiries
 |
 +-- Reviews
 |
 +-- Recommendations


Property Location
 |
 +-- PostGIS
 |
 +-- Nearby Facilities


# Three Core Features

## 1. Property Trust Score

The Trust Score will be calculated from:
- Owner verification
- Document verification
- Location verification
- Availability confirmation
- Property photos
- Reviews
- Other verification factors

Score: 0 to 100


## 2. Smart Rental Recommendation

The system will recommend properties based on:
- Location
- Budget
- BHK
- Property type
- Amenities
- Distance
- Trust Score

The system will generate a Match Score.


## 3. Nearby Facilities and Travel Information

The system will show:
- Hospitals
- Schools
- Colleges
- Grocery stores
- Markets
- ATMs
- Bus stops
- Restaurants
- Pharmacies

PostGIS will calculate distances from the property to nearby facilities.