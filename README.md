# Fake-Review-Detection-Data-Model
Yelp is facing an issue with fake reviews. The goal is to find those reviewers who are fake but also the restaurants are may have hired a bunch of fake reviewers. Create a data model that would help data scientists with this issue.


## Core Entities

### 1. Users Table
```sql
users (
    user_id PRIMARY KEY,
    account_creation_date,
    profile_completion_score, -- % of profile fields filled
    profile_photo_exists,
    verified_email,
    verified_phone,
    social_media_linked,
    friend_count,
    elite_status,
    total_reviews_count,
    total_photos_uploaded,
    account_status -- active, suspended, deleted
)
```

### 2. Reviews Table
```sql
reviews (
    review_id PRIMARY KEY,
    user_id FOREIGN KEY,
    business_id FOREIGN KEY,
    rating (1-5),
    review_text,
    review_length,
    created_date,
    updated_date,
    helpful_votes,
    funny_votes,
    cool_votes,
    photos_count,
    check_in_associated, -- boolean if user checked in
    device_type, -- mobile, desktop, app
    ip_address_hash, -- hashed for privacy
    geolocation_lat,
    geolocation_lng,
    time_spent_writing -- if trackable
)
```

### 3. Businesses Table
```sql
businesses (
    business_id PRIMARY KEY,
    business_name,
    category,
    address,
    city,
    state,
    zip_code,
    latitude,
    longitude,
    registration_date,
    claimed_status,
    owner_response_rate,
    total_reviews_count,
    average_rating,
    price_range
)
```

## Behavioral Analysis Tables

### 4. User Behavior Patterns
```sql
user_behavior_metrics (
    user_id FOREIGN KEY,
    calculation_date,
    avg_time_between_reviews,
    review_burst_frequency, -- reviews in short time periods
    geographic_spread_score, -- how spread out their reviews are
    category_diversity_score, -- variety of business types reviewed
    avg_review_length,
    sentiment_consistency_score,
    rating_variance,
    weekend_vs_weekday_ratio,
    peak_activity_hours,
    seasonal_activity_pattern
)
```

### 5. Review Content Analysis
```sql
review_content_features (
    review_id FOREIGN KEY,
    sentiment_score,
    readability_score,
    keyword_density_score,
    generic_phrase_count, -- "great food", "excellent service"
    specific_detail_score, -- mentions of specific dishes, staff names
    grammar_error_count,
    spelling_error_count,
    caps_lock_percentage,
    exclamation_usage,
    promotional_language_score,
    language_complexity_score
)
```

### 6. Network Analysis
```sql
reviewer_networks (
    network_id PRIMARY KEY,
    user_ids, -- array of connected users
    connection_strength, -- based on review patterns
    shared_businesses_count,
    review_timing_correlation,
    geographic_proximity,
    similar_language_patterns,
    detection_date,
    confidence_score
)
```

## Anomaly Detection Features

### 7. Business Review Patterns
```sql
business_review_anomalies (
    business_id FOREIGN KEY,
    analysis_date,
    sudden_rating_spike, -- boolean
    review_volume_spike, -- unusual increase in reviews
    new_reviewer_percentage, -- % of reviews from new accounts
    geographic_anomaly_score, -- reviews from unusual locations
    timing_pattern_score, -- reviews clustered in time
    rating_distribution_anomaly,
    first_time_reviewer_ratio,
    avg_reviewer_history_length
)
```

### 8. Suspicious Activity Indicators
```sql
fraud_indicators (
    indicator_id PRIMARY KEY,
    entity_type, -- 'user', 'business', 'review'
    entity_id,
    indicator_type, -- 'review_burst', 'fake_location', 'template_text'
    severity_score (1-10),
    detection_date,
    algorithm_used,
    confidence_level,
    human_verified, -- boolean
    false_positive -- boolean if later determined innocent
)
```

## Advanced Detection Tables

### 9. Device and IP Analysis
```sql
device_fingerprints (
    fingerprint_id PRIMARY KEY,
    ip_address_hash,
    device_signature, -- browser, OS, screen resolution combo
    associated_user_ids, -- array of users from this device
    review_count_from_device,
    first_seen_date,
    last_seen_date,
    suspicious_score
)
```

### 10. Temporal Patterns
```sql
temporal_anomalies (
    pattern_id PRIMARY KEY,
    business_id FOREIGN KEY,
    anomaly_type, -- 'batch_reviews', 'coordinated_timing'
    start_timestamp,
    end_timestamp,
    involved_user_ids,
    review_count,
    average_rating,
    detection_confidence
)
```

### 11. Language and Style Analysis
```sql
writing_style_clusters (
    cluster_id PRIMARY KEY,
    style_signature, -- linguistic fingerprint
    associated_user_ids,
    common_phrases,
    grammar_patterns,
    vocabulary_complexity,
    sentence_structure_patterns,
    cluster_size,
    suspicion_score
)
```

## Machine Learning Feature Tables

### 12. ML Features for Users
```sql
user_ml_features (
    user_id FOREIGN KEY,
    feature_extraction_date,
    -- Behavioral features
    review_frequency_score,
    rating_entropy,
    location_entropy,
    category_entropy,
    -- Network features
    network_centrality_score,
    similarity_to_known_fakes,
    -- Content features
    avg_sentiment_score,
    language_consistency_score,
    -- Final scores
    fake_probability_score,
    model_version
)
```

### 13. ML Features for Businesses
```sql
business_ml_features (
    business_id FOREIGN KEY,
    feature_extraction_date,
    -- Review pattern features
    review_velocity_anomaly,
    rating_manipulation_score,
    reviewer_diversity_score,
    -- Network features
    suspicious_reviewer_percentage,
    review_farm_connection_score,
    -- Temporal features
    review_timing_randomness,
    seasonal_adjustment_needed,
    -- Final scores
    manipulation_probability_score,
    model_version
)
```

## Key Relationships and Indexes

### Important Relationships:
- Users ←→ Reviews (one-to-many)
- Businesses ←→ Reviews (one-to-many)
- Users ←→ User Behavior Metrics (one-to-many, time series)
- Reviews ←→ Review Content Features (one-to-one)
- Reviewer Networks ←→ Users (many-to-many)

### Critical Indexes:
- Reviews: (user_id, created_date)
- Reviews: (business_id, created_date)
- Reviews: (created_date, rating)
- User Behavior: (user_id, calculation_date)
- Fraud Indicators: (entity_type, entity_id, detection_date)

## Detection Use Cases

### 1. Fake Reviewer Detection
Query patterns that identify:
- Users with unusual review bursts
- Accounts with low profile completion but high review activity
- Users reviewing businesses in geographically impossible patterns
- Accounts with similar writing styles or device fingerprints

### 2. Business Manipulation Detection
Query patterns that identify:
- Businesses with sudden rating improvements
- High percentage of reviews from new or low-activity accounts
- Coordinated review timing patterns
- Geographic anomalies in reviewer locations

### 3. Network Analysis
- Identify clusters of users reviewing the same businesses
- Detect coordinated campaigns across multiple businesses
- Find review farms operating across different categories

This model enables data scientists to build comprehensive detection algorithms using behavioral analysis, network effects, content analysis, and temporal patterns to identify both individual fake reviewers and businesses engaging in review manipulation.
