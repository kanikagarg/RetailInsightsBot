# Design Document: Retail Intelligence Assistant

## Overview

The Retail Intelligence Assistant is an AI-powered analytics platform that transforms raw retail sales data into actionable business insights. The system employs a modular architecture with specialized analysis engines that work together to provide comprehensive retail intelligence.

The core design philosophy emphasizes:
- **Autonomous Operation**: The system runs scheduled analyses without manual intervention
- **Real-time Responsiveness**: Fast data processing and dashboard updates for timely decisions
- **Actionable Insights**: Every analysis produces concrete recommendations with estimated business impact
- **Scalability**: Efficient algorithms that handle growing transaction volumes

The system processes sales data through multiple specialized analyzers (sales metrics, trend detection, customer intelligence) and synthesizes results into a unified dashboard with prioritized recommendations.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Data Ingestion Layer"
        CSV[CSV Upload]
        API[JSON API]
        Validator[Data Validator]
    end
    
    subgraph "Analysis Engine Layer"
        SA[Sales Analyzer]
        TT[Trend Tracker]
        CIE[Customer Intelligence Engine]
        PO[Pricing Optimizer]
    end
    
    subgraph "Intelligence Layer"
        RS[Recommendation Synthesizer]
        PS[Pattern Store]
    end
    
    subgraph "Presentation Layer"
        Dashboard[Insight Dashboard]
        API_Out[API Endpoints]
    end
    
    CSV --> Validator
    API --> Validator
    Validator --> SA
    Validator --> TT
    Validator --> CIE
    Validator --> PO
    
    SA --> PS
    TT --> PS
    CIE --> PS
    PO --> PS
    
    PS --> RS
    RS --> Dashboard
    RS --> API_Out
```

### Component Responsibilities

**Data Ingestion Layer**:
- Accepts sales data from multiple sources (CSV, JSON API)
- Validates data structure and field types
- Handles authentication for API connections
- Manages incremental updates and deduplication

**Analysis Engine Layer**:
- **Sales Analyzer**: Computes aggregate metrics (revenue, units, transaction values) across time periods
- **Trend Tracker**: Identifies trending and slow-moving products using velocity analysis
- **Customer Intelligence Engine**: Segments customers and calculates lifetime value
- **Pricing Optimizer**: Analyzes price elasticity and generates pricing recommendations

**Intelligence Layer**:
- **Pattern Store**: Centralized repository for analysis results and historical patterns
- **Recommendation Synthesizer**: Combines insights from all analyzers to generate prioritized action recommendations

**Presentation Layer**:
- **Insight Dashboard**: Visual interface displaying metrics, trends, and recommendations
- **API Endpoints**: Programmatic access to insights and recommendations

## Components and Interfaces

### Data Models

#### SalesTransaction
```typescript
interface SalesTransaction {
  transaction_id: string;
  timestamp: Date;
  product_id: string;
  product_name: string;
  category: string;
  quantity: number;
  unit_price: number;
  total_amount: number;
  customer_id?: string;
  payment_method?: string;
}
```

#### SalesMetrics
```typescript
interface SalesMetrics {
  period_start: Date;
  period_end: Date;
  period_type: 'daily' | 'weekly' | 'monthly';
  total_revenue: number;
  units_sold: number;
  transaction_count: number;
  average_transaction_value: number;
  unique_customers: number;
}
```

#### ProductTrend
```typescript
interface ProductTrend {
  product_id: string;
  product_name: string;
  trend_type: 'trending' | 'slow_moving';
  trend_strength_score: number;  // 0-100
  velocity_change_percent: number;
  current_velocity: number;  // units per day
  days_of_inventory?: number;
  capital_tied_up?: number;
  recommendation_priority: number;
}
```

#### CustomerSegment
```typescript
interface CustomerSegment {
  customer_id: string;
  segment: 'high_value' | 'regular' | 'at_risk';
  lifetime_value: number;
  purchase_frequency: number;  // purchases per month
  recency_days: number;  // days since last purchase
  average_order_value: number;
  risk_score?: number;  // 0-100, higher = more at risk
}
```

#### ActionRecommendation
```typescript
interface ActionRecommendation {
  recommendation_id: string;
  type: 'inventory' | 'pricing' | 'marketing' | 'promotion';
  priority: number;  // 1-10, higher = more urgent
  title: string;
  description: string;
  estimated_revenue_impact: number;
  confidence_score: number;  // 0-100
  action_items: string[];
  affected_products?: string[];
  affected_customers?: string[];
  created_at: Date;
}
```

### Core Interfaces

#### IDataValidator
```typescript
interface IDataValidator {
  validateTransaction(data: any): ValidationResult;
  validateBatch(data: any[]): BatchValidationResult;
}

interface ValidationResult {
  is_valid: boolean;
  errors: string[];
  sanitized_data?: SalesTransaction;
}

interface BatchValidationResult {
  valid_count: number;
  invalid_count: number;
  errors: ValidationError[];
  valid_transactions: SalesTransaction[];
}
```

#### ISalesAnalyzer
```typescript
interface ISalesAnalyzer {
  computeMetrics(
    transactions: SalesTransaction[],
    period_type: 'daily' | 'weekly' | 'monthly'
  ): SalesMetrics[];
  
  identifyPeakPeriods(
    transactions: SalesTransaction[]
  ): PeakPeriodAnalysis;
  
  detectDemandPatterns(
    transactions: SalesTransaction[]
  ): DemandPattern[];
}

interface PeakPeriodAnalysis {
  peak_hours: number[];  // hours of day (0-23)
  peak_days: string[];   // day names
  seasonal_patterns: SeasonalPattern[];
}

interface DemandPattern {
  pattern_type: 'hourly' | 'daily' | 'weekly' | 'seasonal';
  description: string;
  magnitude: number;
  statistical_significance: number;  // p-value
}
```

#### ITrendTracker
```typescript
interface ITrendTracker {
  identifyTrendingProducts(
    transactions: SalesTransaction[],
    lookback_days: number
  ): ProductTrend[];
  
  identifySlowMovingProducts(
    transactions: SalesTransaction[],
    inventory_levels: Map<string, number>
  ): ProductTrend[];
  
  calculateTrendStrength(
    product_id: string,
    velocity_change: number,
    consistency: number
  ): number;
}
```

#### ICustomerIntelligenceEngine
```typescript
interface ICustomerIntelligenceEngine {
  segmentCustomers(
    transactions: SalesTransaction[]
  ): CustomerSegment[];
  
  calculateLifetimeValue(
    customer_id: string,
    transactions: SalesTransaction[]
  ): number;
  
  identifyAtRiskCustomers(
    segments: CustomerSegment[]
  ): CustomerSegment[];
}
```

#### IPricingOptimizer
```typescript
interface IPricingOptimizer {
  calculatePriceElasticity(
    product_id: string,
    historical_data: SalesTransaction[]
  ): PriceElasticity;
  
  recommendPriceAdjustment(
    product_id: string,
    elasticity: PriceElasticity,
    current_price: number
  ): PriceRecommendation;
}

interface PriceElasticity {
  product_id: string;
  elasticity_coefficient: number;  // % change in demand / % change in price
  confidence_interval: [number, number];
}

interface PriceRecommendation {
  product_id: string;
  current_price: number;
  recommended_price: number;
  estimated_volume_change: number;
  estimated_revenue_impact: number;
  confidence_score: number;
}
```

#### IRecommendationSynthesizer
```typescript
interface IRecommendationSynthesizer {
  generateRecommendations(
    sales_metrics: SalesMetrics[],
    trends: ProductTrend[],
    customer_segments: CustomerSegment[],
    pricing_insights: PriceRecommendation[]
  ): ActionRecommendation[];
  
  prioritizeRecommendations(
    recommendations: ActionRecommendation[]
  ): ActionRecommendation[];
}
```

### Key Algorithms

#### Trend Detection Algorithm

The trend detection uses a velocity-based approach with statistical validation:

1. **Calculate Base Velocity**: For each product, compute average daily sales over the baseline period (days 8-14 of lookback window)
2. **Calculate Current Velocity**: Compute average daily sales over the recent period (days 1-7)
3. **Compute Velocity Change**: `velocity_change = (current_velocity - base_velocity) / base_velocity * 100`
4. **Assess Consistency**: Calculate coefficient of variation for daily sales in recent period
5. **Calculate Trend Strength**: 
   ```
   trend_strength = velocity_change * (1 - coefficient_of_variation) * log(absolute_sales_volume)
   ```
6. **Filter by Threshold**: Products with velocity_change >= 20% are classified as trending

This approach balances velocity change magnitude with consistency and absolute volume to avoid false positives from low-volume products.

#### Customer Segmentation Algorithm

The system uses RFM (Recency, Frequency, Monetary) analysis with percentile-based segmentation:

1. **Calculate RFM Metrics**:
   - Recency: Days since last purchase
   - Frequency: Number of purchases in analysis period
   - Monetary: Total lifetime value

2. **Score Each Dimension**: Assign quintile scores (1-5) for each metric
   - Recency: Lower days = higher score
   - Frequency: Higher count = higher score
   - Monetary: Higher value = higher score

3. **Compute Composite Score**: `rfm_score = (R_score * 0.3) + (F_score * 0.3) + (M_score * 0.4)`

4. **Segment Assignment**:
   - High Value: rfm_score >= 4.0 (top 20%)
   - Regular: 2.5 <= rfm_score < 4.0
   - At Risk: rfm_score < 2.5 OR (recency > 60 days AND frequency declining)

#### Slow-Moving Inventory Detection

1. **Calculate Category Averages**: For each product category, compute average sales velocity
2. **Compute Relative Velocity**: `relative_velocity = product_velocity / category_average_velocity`
3. **Identify Slow Movers**: Products with relative_velocity < 0.10 (10% of category average)
4. **Exclude New Products**: Filter out products introduced less than 30 days ago
5. **Calculate Days of Inventory**: `days_remaining = current_inventory / current_velocity`
6. **Prioritize**: Flag products with days_remaining > 90 as high priority

#### Price Elasticity Estimation

Uses linear regression on log-transformed price and quantity data:

1. **Collect Historical Data**: Gather price points and corresponding sales volumes
2. **Log Transform**: Apply natural log to both price and quantity
3. **Linear Regression**: Fit model `log(quantity) = β₀ + β₁ * log(price) + ε`
4. **Extract Elasticity**: The coefficient β₁ represents price elasticity
5. **Validate**: Ensure sufficient data points (minimum 10) and acceptable R² (> 0.3)
6. **Interpret**:
   - |elasticity| < 1: Inelastic (price increase recommended)
   - |elasticity| > 1: Elastic (price decrease may increase revenue)


## Error Handling

### Data Validation Errors

**Invalid Transaction Records**:
- **Detection**: Check for missing required fields, invalid data types, negative quantities/prices
- **Handling**: Log specific validation errors with transaction_id and field name, continue processing valid records
- **User Feedback**: Provide validation summary showing valid_count, invalid_count, and sample errors

**Malformed Data Files**:
- **Detection**: CSV parsing errors, JSON schema violations, encoding issues
- **Handling**: Return detailed error message indicating line number (CSV) or path (JSON) of failure
- **Recovery**: Suggest data format corrections and provide example of expected format

### Analysis Errors

**Insufficient Data**:
- **Detection**: Dataset too small for statistical analysis (< 30 transactions for trends, < 10 price points for elasticity)
- **Handling**: Return error indicating minimum data requirements not met
- **User Feedback**: Display message explaining data requirements and current data volume

**Statistical Anomalies**:
- **Detection**: Extreme outliers, data quality issues affecting analysis reliability
- **Handling**: Apply outlier detection (IQR method), flag suspicious data points
- **User Feedback**: Show warnings about data quality issues and their potential impact on insights

**Computation Failures**:
- **Detection**: Division by zero, numerical overflow, convergence failures in optimization
- **Handling**: Use defensive programming (check denominators, use safe math operations)
- **Fallback**: Return partial results with warnings when complete analysis fails

### Integration Errors

**API Connection Failures**:
- **Detection**: Network timeouts, authentication failures, rate limiting
- **Handling**: Implement exponential backoff retry logic (3 attempts with 1s, 2s, 4s delays)
- **User Feedback**: Display connection status and last successful sync timestamp

**Data Import Failures**:
- **Detection**: File upload errors, permission issues, storage failures
- **Handling**: Validate file before processing, use transactional imports (all-or-nothing)
- **Recovery**: Preserve previous valid dataset, allow retry with corrected data

### Dashboard Errors

**Rendering Failures**:
- **Detection**: Missing data for visualizations, chart library errors
- **Handling**: Display placeholder with error message, log error details
- **Graceful Degradation**: Show available visualizations even if some fail

**Performance Issues**:
- **Detection**: Dashboard refresh taking > 2 seconds
- **Handling**: Implement data pagination, lazy loading for large datasets
- **User Feedback**: Show loading indicators and progress for long operations

### Error Logging and Monitoring

All errors should be logged with:
- Timestamp
- Error type and severity (warning, error, critical)
- Component/function where error occurred
- Contextual data (transaction_id, product_id, customer_id)
- Stack trace for unexpected errors

Critical errors (data loss, security issues) should trigger alerts for system administrators.


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Data Validation and Parsing Properties

**Property 1: Sales data round-trip consistency**
*For any* valid SalesTransaction object, serializing it to CSV or JSON format and then parsing it back should produce an equivalent transaction object with all fields preserved.
**Validates: Requirements 1.1, 8.1, 8.2**

**Property 2: Invalid data handling preserves valid records**
*For any* batch of sales data containing both valid and invalid records, the validation process should successfully process all valid records and log specific errors for each invalid record without failing the entire batch.
**Validates: Requirements 1.2, 8.4**

**Property 3: Authentication validation rejects invalid credentials**
*For any* set of authentication credentials, the system should grant access only when credentials are valid and reject all invalid credentials with specific error messages.
**Validates: Requirements 8.3**

### Metric Calculation Properties

**Property 4: Sales metrics aggregation invariant**
*For any* set of transactions, the sum of daily sales metrics (revenue, units sold) over a month should equal the monthly aggregate metrics for the same period.
**Validates: Requirements 1.3**

**Property 5: Lifetime value calculation correctness**
*For any* customer's purchase history, the calculated lifetime value should equal the sum of all transaction amounts for that customer.
**Validates: Requirements 4.1**

**Property 6: Purchase frequency and recency calculation**
*For any* customer with transaction history, the calculated purchase frequency should equal the count of transactions divided by the time period, and recency should equal the days since the most recent transaction.
**Validates: Requirements 4.3**

### Trend Detection Properties

**Property 7: Trending product identification**
*For any* product with sales data over a 14-day period, if the average daily sales in days 1-7 exceeds the average daily sales in days 8-14 by 20% or more, the product should be identified as trending.
**Validates: Requirements 2.1**

**Property 8: Trend strength score calculation**
*For any* trending product, the trend strength score should increase with higher velocity change, higher consistency (lower coefficient of variation), and higher absolute sales volume.
**Validates: Requirements 2.2**

**Property 9: Trending products sorted by strength**
*For any* list of trending products, the products should be ordered in descending order by trend strength score, with ties broken by absolute sales volume (higher volume first).
**Validates: Requirements 2.3, 2.4**

**Property 10: Slow-moving product identification**
*For any* product that has been in the catalog for at least 30 days, if its sales velocity is below 10% of its category's average velocity, it should be identified as slow-moving.
**Validates: Requirements 3.1, 3.5**

**Property 11: Days of inventory calculation**
*For any* slow-moving product with known inventory level and current velocity, the calculated days of inventory remaining should equal the inventory level divided by the daily velocity.
**Validates: Requirements 3.2**

**Property 12: High-priority slow mover flagging**
*For any* slow-moving product, if its calculated days of inventory remaining exceeds 90 days, it should be flagged as high-priority.
**Validates: Requirements 3.3**

**Property 13: Capital tied up calculation**
*For any* set of slow-moving products with inventory levels and unit costs, the total capital tied up should equal the sum of (inventory_level × unit_cost) for all slow-moving items.
**Validates: Requirements 3.4**

### Customer Segmentation Properties

**Property 14: High-value customer identification**
*For any* set of customers with calculated lifetime values, the customers identified as high-value should be exactly those in the top 20% by lifetime value.
**Validates: Requirements 4.2**

**Property 15: Customer segment assignment completeness**
*For any* customer with purchase history, the customer should be assigned to exactly one segment (high-value, regular, or at-risk), and no customer should be unassigned or assigned to multiple segments.
**Validates: Requirements 4.4**

**Property 16: At-risk customer detection**
*For any* customer showing declining purchase frequency (current period frequency < previous period frequency) or with recency > 60 days, the customer should be flagged as at-risk.
**Validates: Requirements 4.5**

### Demand Pattern Recognition Properties

**Property 17: Peak period identification**
*For any* sales dataset with sufficient temporal coverage, identified peak hours/days should have average sales volumes significantly higher (p-value < 0.05) than non-peak periods.
**Validates: Requirements 5.1, 5.2**

**Property 18: Seasonal variation quantification**
*For any* detected seasonal pattern, the magnitude of seasonal variation should be calculated as the ratio of peak season sales to off-season sales.
**Validates: Requirements 5.3**

**Property 19: Category preference by segment**
*For any* customer segment and product category, the preference score should reflect the proportion of that segment's purchases in that category relative to overall category sales.
**Validates: Requirements 5.4**

**Property 20: Pattern shift alert generation**
*For any* demand pattern that changes significantly (statistical test p-value < 0.05) between consecutive time periods, an alert should be generated.
**Validates: Requirements 5.5**

### Dashboard and Visualization Properties

**Property 21: Dashboard data completeness**
*For any* dashboard rendering, the output should contain all required elements: current sales metrics (revenue, units, growth), trending products with indicators and scores, customer segments with size and value, and slow-moving inventory with days remaining and capital impact.
**Validates: Requirements 6.1, 6.2, 6.3, 6.4**

### Recommendation Generation Properties

**Property 22: Trending product recommendations**
*For any* detected trending product, the system should generate an action recommendation of type 'inventory' suggesting increased stock levels with estimated revenue impact.
**Validates: Requirements 7.1**

**Property 23: Slow-moving item recommendations**
*For any* identified slow-moving item, the system should generate an action recommendation of type 'pricing' or 'promotion' suggesting price adjustments or promotional strategies.
**Validates: Requirements 7.2**

**Property 24: At-risk customer retention recommendations**
*For any* customer flagged as at-risk, the system should generate an action recommendation of type 'marketing' suggesting retention campaigns with the specific customer included in the affected_customers list.
**Validates: Requirements 7.3**

**Property 25: Demand-based stocking recommendations**
*For any* identified demand pattern with significant variation by time period, the system should generate action recommendations for optimal stocking levels specific to those time periods.
**Validates: Requirements 7.4**

**Property 26: Recommendation prioritization by revenue impact**
*For any* set of action recommendations, they should be ordered in descending order by estimated_revenue_impact, with higher impact recommendations having higher priority scores.
**Validates: Requirements 7.5**

### Data Integration Properties

**Property 27: Incremental update correctness**
*For any* initial dataset and subsequent incremental update, applying the update should produce the same final state as if all transactions were loaded together, with no duplicates or missing records.
**Validates: Requirements 8.5**

### Pricing Optimization Properties

**Property 28: Price elasticity calculation**
*For any* product with sufficient historical price and volume data (minimum 10 data points), the calculated price elasticity should represent the percentage change in demand per percentage change in price, derived from log-log regression.
**Validates: Requirements 9.1**

**Property 29: Price increase recommendations for inelastic products**
*For any* product with price elasticity coefficient less than 1.0 (inelastic demand), the system should recommend a price increase with estimated positive revenue impact.
**Validates: Requirements 9.2**

**Property 30: Market price comparison**
*For any* product with available competitor pricing data, the system should calculate the difference between store price and market average, expressed as a percentage.
**Validates: Requirements 9.3**

**Property 31: Dynamic pricing for slow movers**
*For any* product identified as both slow-moving and having calculated price elasticity, the system should generate a dynamic pricing recommendation that considers both the slow-moving status and elasticity.
**Validates: Requirements 9.4**

**Property 32: Price change impact estimation**
*For any* recommended price change, the system should estimate both the expected change in sales volume (using elasticity) and the resulting change in total revenue (new_price × new_volume - old_price × old_volume).
**Validates: Requirements 9.5**


## Testing Strategy

### Overview

The testing strategy employs a dual approach combining property-based testing for universal correctness guarantees with unit testing for specific examples and edge cases. This comprehensive approach ensures both broad coverage through randomized testing and targeted validation of critical scenarios.

### Property-Based Testing

**Framework Selection**: 
- **Python**: Use Hypothesis library
- **TypeScript/JavaScript**: Use fast-check library
- **Java**: Use jqwik library

**Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `Feature: retail-intelligence-assistant, Property {number}: {property_text}`

**Property Test Implementation Guidelines**:

1. **Data Generation**: Create generators for all core data types (SalesTransaction, CustomerSegment, ProductTrend)
2. **Invariant Testing**: Focus on properties that should hold regardless of input values
3. **Round-Trip Testing**: Validate serialization/deserialization for all data formats
4. **Calculation Verification**: Test mathematical properties (aggregation, percentiles, elasticity)
5. **Sorting and Ranking**: Verify ordering properties are maintained

**Example Property Test Structure**:
```python
from hypothesis import given, strategies as st

@given(st.lists(sales_transaction_strategy(), min_size=1))
def test_property_4_sales_metrics_aggregation(transactions):
    """
    Feature: retail-intelligence-assistant, Property 4: Sales metrics aggregation invariant
    For any set of transactions, sum of daily metrics should equal monthly aggregate
    """
    daily_metrics = sales_analyzer.compute_metrics(transactions, 'daily')
    monthly_metrics = sales_analyzer.compute_metrics(transactions, 'monthly')
    
    daily_revenue_sum = sum(m.total_revenue for m in daily_metrics)
    monthly_revenue = monthly_metrics[0].total_revenue
    
    assert abs(daily_revenue_sum - monthly_revenue) < 0.01  # floating point tolerance
```

### Unit Testing

**Focus Areas**:
- Specific examples demonstrating correct behavior
- Edge cases (empty datasets, single-item lists, boundary values)
- Error conditions (invalid data, missing fields, authentication failures)
- Integration points between components

**Critical Unit Tests**:

1. **Data Validation Edge Cases**:
   - Empty transaction list
   - Transaction with missing optional fields
   - Transaction with negative values
   - Malformed CSV/JSON data

2. **Calculation Edge Cases**:
   - Division by zero scenarios (zero velocity, zero sales)
   - Single transaction for a customer (LTV calculation)
   - All products in same category (relative velocity)
   - Insufficient data for statistical analysis

3. **Segmentation Edge Cases**:
   - Customer with single purchase
   - All customers with identical metrics
   - Empty customer list
   - Customer with purchases on same day (recency = 0)

4. **Recommendation Edge Cases**:
   - No trending products detected
   - All products are slow-moving
   - Recommendations with equal revenue impact
   - Empty recommendation list

5. **Integration Tests**:
   - End-to-end flow: CSV upload → analysis → recommendations → dashboard
   - Multiple analysis engines running on same dataset
   - Incremental updates followed by full analysis
   - Dashboard rendering with partial data availability

**Example Unit Test**:
```python
def test_empty_transaction_list_returns_empty_metrics():
    """Test that empty input produces empty output without errors"""
    transactions = []
    metrics = sales_analyzer.compute_metrics(transactions, 'daily')
    assert metrics == []

def test_single_transaction_customer_ltv():
    """Test LTV calculation for customer with single purchase"""
    transactions = [
        SalesTransaction(
            transaction_id="T1",
            timestamp=datetime(2024, 1, 1),
            product_id="P1",
            customer_id="C1",
            total_amount=100.0
        )
    ]
    ltv = customer_engine.calculate_lifetime_value("C1", transactions)
    assert ltv == 100.0
```

### Test Data Management

**Synthetic Data Generation**:
- Create realistic test datasets with known properties
- Include edge cases in generated data (outliers, missing values)
- Maintain test fixtures for regression testing

**Test Data Characteristics**:
- Small datasets (< 100 transactions) for unit tests
- Medium datasets (1,000-10,000 transactions) for integration tests
- Large datasets (100,000 transactions) for performance validation
- Datasets with known patterns (trends, seasonality) for algorithm validation

### Continuous Testing

**Test Execution**:
- Run unit tests on every code change
- Run property tests in CI/CD pipeline
- Run integration tests before deployment
- Run performance tests weekly

**Coverage Goals**:
- Line coverage: > 80%
- Branch coverage: > 75%
- Property coverage: 100% (all 32 properties implemented)

### Testing Anti-Patterns to Avoid

1. **Over-reliance on Unit Tests**: Don't write hundreds of unit tests for scenarios that property tests cover
2. **Brittle Tests**: Avoid tests that depend on exact floating-point equality; use tolerance ranges
3. **Testing Implementation Details**: Test behavior and interfaces, not internal implementation
4. **Ignoring Edge Cases**: Property tests cover general cases; unit tests must cover edges
5. **Missing Error Path Testing**: Ensure error handling paths are tested, not just happy paths

### Test Maintenance

- Review and update property tests when requirements change
- Refactor tests to maintain readability and maintainability
- Remove redundant tests identified during property reflection
- Document complex test scenarios and their rationale

