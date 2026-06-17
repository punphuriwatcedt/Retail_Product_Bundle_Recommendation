# AI Product Bundle Recommendation for SME Retail

## 1. Project Overview
This project proposes a Data Science / AI solution for SME retail businesses to increase revenue by identifying products that are frequently purchased together. The result can be used to design bundle promotions, improve product placement, and increase basket size.

## 2. Business Problem
Retailers often create promotions based on experience or intuition. Without analyzing transaction-level purchase patterns, they may miss cross-selling opportunities that could increase Average Order Value (AOV) and revenue per transaction.

## 3. Proposed Solution
Use **Market Basket Analysis** and **Association Rule Mining** to recommend product bundles based on historical sales transactions.

Example output:

| Product A | Recommended Product B | Business Action |
|---|---|---|
| Coffee | Cookie | Create bundle promotion |
| Bread | Milk | Place products nearby |
| Shampoo | Conditioner | Cross-sell as a set |

## 4. Data Used
- Sales Transaction
- Product Master
- Customer Master
- Promotion Master
- Store Master

A mock column, `transaction_id`, is added to identify products purchased in the same basket.

## 5. Methodology
1. Understand business problem and KPI.
2. Prepare transaction-level mock data.
3. Group products by `transaction_id`.
4. Apply Market Basket Analysis.
5. Calculate Support, Confidence, and Lift.
6. Recommend product bundles.
7. Validate recommendations with business metrics.

## 6. Metrics

### Technical Metrics
- Support
- Confidence
- Lift

### Business Metrics
- Average Order Value (AOV)
- Revenue per Transaction
- Bundle Promotion Conversion Rate

## 7. Repository Structure

```text
retail-product-bundle-recommendation/
├── data/
├── notebooks/
├── docs/
├── diagrams/
├── mock_output/
└── presentation/
```

## 8. Expected Deliverables
- Proposal slide deck
- Mock data
- Data dictionary
- Simple EDA notebook
- Market Basket Analysis notebook
- Dashboard mockup
- Recommendation table
- Validation plan

## 9. Future Roadmap
- Phase 1: Product bundle recommendation
- Phase 2: Customer segmentation
- Phase 3: Personalized recommendations
- Phase 4: Real-time promotion recommendation
