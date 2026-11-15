# Telecom Churn: AI-Generated Insights & Recommendations
*Generated on 2026-11-15 from the verified results of Notebooks 01-03.*

## Executive Summary
In Q2 2022, 28.4% of customers with a known outcome left the company. That is 1,869 customers and $139,113 of monthly revenue (31.9%). Churn is concentrated, not random: month-to-month customers churn at 51.7%, customers in their first 6 months at 77.2%, and month-to-month fiber customers at 61.6%. Competitors are the main reason customers leave (45.0% of churn), with San Diego as a hotspot (66.5%). A Random Forest model predicts churn with 86.9% accuracy and identifies 143 active high-risk customers to contact now. The biggest levers are longer contracts, a strong first 6 months, a better fiber offer and bundled protection services.

## Key Insights (automatic insight engine)
1. Customers with contract = Month-to-Month churn at 51.7%, 1.8x the 28.4% average: 1,655 of 3,202 left, about 747 more than expected, taking $120,829 of monthly revenue.
2. Customers with tenure = 0-6 months churn at 77.2%, 2.7x the 28.4% average: 784 of 1,016 left, about 496 more than expected, taking $49,891 of monthly revenue.
3. Customers with internet type = Fiber Optic churn at 42.1%, 1.5x the 28.4% average: 1,236 of 2,934 left, about 404 more than expected, taking $108,804 of monthly revenue.
4. Customers with monthly charge = High (>70) churn at 36.4%, 1.3x the 28.4% average: 1,266 of 3,481 left, about 279 more than expected, taking $112,409 of monthly revenue.
5. Customers with payment method = Bank Withdrawal churn at 35.6%, 1.3x the 28.4% average: 1,329 of 3,728 left, about 272 more than expected, taking $104,366 of monthly revenue.
6. Customers with marital status = No churn at 36.7%, 1.3x the 28.4% average: 1,200 of 3,271 left, about 272 more than expected, taking $85,730 of monthly revenue.
7. Customers with offer = Offer E churn at 67.6%, 2.4x the 28.4% average: 426 of 630 left, about 247 more than expected, taking $27,185 of monthly revenue.
8. Customers with age group = 60-80 churn at 36.9%, 1.3x the 28.4% average: 631 of 1,710 left, about 146 more than expected, taking $49,542 of monthly revenue.

**Loyal segments:**
- Customers with contract = Two Year are loyal: only 2.6% churn (0.1x the average), about 480 fewer churners than expected among 1,861 customers.
- Customers with tenure = 49-72 months are loyal: only 9.5% churn (0.3x the average), about 422 fewer churners than expected among 2,239 customers.
- Customers with dependents = Yes are loyal: only 6.9% churn (0.2x the average), about 333 fewer churners than expected among 1,547 customers.
- Customers with payment method = Credit Card are loyal: only 15.8% churn (0.6x the average), about 316 fewer churners than expected among 2,518 customers.
- Customers with internet type = No Internet are loyal: only 8.4% churn (0.3x the average), about 268 fewer churners than expected among 1,344 customers.

**More facts:**
- **Monthly revenue lost to churn:** $139,113 (31.9% of monthly revenue)
- **Competitor share of churn:** 45.0%
- **Top 3 reasons:** Competitor had better devices (313); Competitor made better offer (311); Attitude of support person (220)
- **San Diego:** 66.5% churn (185 of 278), 152 left for a competitor
- **Month-to-Month + Fiber:** 61.6% churn among 1,796 customers
- **Online Security (without vs with):** 44.7% vs 15.0%
- **Premium Tech Support (without vs with):** 44.5% vs 15.5%
- **Referrals (0-1 vs 2+):** 38.8% vs 5.7%
- **Active customers at HIGH risk:** 143 worth $12,360 per month

## What the Predictive Models Tell Us
Five models were trained to predict churn and tested on 1,318 customers they had never seen. All five beat the 71.6% baseline (always guessing 'Stayed'). The best is Random Forest with 86.9% accuracy and a ROC-AUC of 0.924, confirmed by 5-fold cross-validation (87.5%). It catches 66% of churners, and 84% of the customers it flags really leave. The strongest predictors are tenure in months, contract Month-to-Month and number of referrals capped, the same drivers found in the analysis. Caveat: no customer with 1-3 months of tenure is labelled 'Stayed', which makes short tenure an easy rule and inflates accuracy. On customers with 4+ months the model still reaches 86.2% vs a 78.8% baseline, so it has learned real patterns. In practice, the model scores every customer, and the 143 active customers in the High-risk band ($12,360 per month) form the retention call list.

## Recommendations
**1. Move month-to-month customers onto 1- and 2-year contracts**  
*Target:* Month-to-Month customers  
*Why:* They churn at 51.7% versus 2.6% on two-year contracts and cause 87% of the lost monthly revenue. Offer a loyalty discount or a free device upgrade for signing a contract.  
*Expected impact:* A 20% cut in churn here keeps about 331 customers and $24,166 per month.  
*KPI:* % of customers on 1-2 year contracts; churn rate of Month-to-Month

**2. Launch a first-6-months onboarding programme**  
*Target:* Customers in their first 6 months  
*Why:* Customers in their first 6 months churn at 77.2%. A welcome call, a 30-day check-in and early support resolution should target this window, when the decision to stay is made.  
*Expected impact:* A 20% cut in churn here keeps about 157 customers and $9,978 per month.  
*KPI:* Churn rate of customers with tenure <= 6 months

**3. Fix the Fiber Optic experience**  
*Target:* Fiber Optic customers (especially Month-to-Month)  
*Why:* The premium product churns at 42.1%, and 61.6% on month-to-month contracts. Review fiber pricing against competitors and its speed and reliability.  
*Expected impact:* A 20% cut in churn here keeps about 247 customers and $21,761 per month.  
*KPI:* Fiber churn rate; network-reliability complaints

**4. Bundle Online Security + Premium Tech Support**  
*Target:* Internet customers with neither service  
*Why:* Without Online Security churn is 44.7% (with: 15.0%); without Premium Tech Support 44.5% (with: 15.5%). Include both free for the first 3 months of every internet plan.  
*Expected impact:* A 20% cut in churn here keeps about 250 customers and $19,027 per month.  
*KPI:* Add-on adoption rate; churn of bundled vs unbundled customers

**5. Counter competitor offers, starting in San Diego**  
*Target:* San Diego customers (competitor hotspot)  
*Why:* Competitors cause 45.0% of churn (better devices and offers). In San Diego churn is 66.5% and 152 of 185 churners left for a competitor. Run a price-match and device-upgrade campaign there first.  
*Expected impact:* A 20% cut in churn here keeps about 37 customers and $2,765 per month.  
*KPI:* Competitor-related churn; San Diego churn rate

**6. Redesign or retire Offer E**  
*Target:* Customers who accepted Offer E  
*Why:* Offer E customers churn at 67.6%, the highest of any offer. It attracts customers who leave quickly. Replace it with offers tied to contract length (Offer A customers churn at 6.7%).  
*Expected impact:* A 20% cut in churn here keeps about 85 customers and $5,437 per month.  
*KPI:* Churn rate by offer

**7. Use the churn model's call list every month**  
*Target:* Active customers in the High-risk band  
*Why:* The model flags 143 active customers as High risk ($12,360 per month), 142 of them on month-to-month contracts. Contact them first with a personalised retention offer.  
*Expected impact:* Keeping a quarter of them saves about $3,090 per month.  
*KPI:* Retention rate of contacted High-risk customers

**8. Grow the referral programme**  
*Target:* Customers with 0-1 referrals  
*Why:* Customers who referred 2+ friends churn at 5.7% versus 38.8% for 0-1 referrals. Reward referrals with bill credits.  
*Expected impact:* A 20% cut in churn here keeps about 350 customers and $25,935 per month.  
*KPI:* Referrals per customer; churn of referrers

## Limitations
- One quarter of data (Q2 2022), so seasonality and long-term trends cannot be measured.
- No customer with 1-3 months of tenure is labelled 'Stayed', which inflates model accuracy; new (Joined) customers cannot be scored fairly.
- The data is fictional (Maven Analytics), so results show the method rather than a real company's numbers.
- Churn reasons are only known after customers leave, so they explain churn but cannot be used for prediction.
- The what-if scenarios assume a 20% reduction; real results depend on campaign cost and response, and the scenarios overlap.