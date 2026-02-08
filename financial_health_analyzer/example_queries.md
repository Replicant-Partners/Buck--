# Example Queries for Financial Health Analyzer

## Query 1: Comprehensive Valuation Analysis

**Input:**
```
Analyze Microsoft (MSFT) - what is the company's current P/S and P/E ratio, how do they compare to its 5-year historical average and sector peers, and what does that imply about market expectations?
```

**Expected Output:**
```json
{
  "company_overview": {
    "ticker": "MSFT",
    "sector": "Technology - Software",
    "market_cap": 3100000000000
  },
  "valuation_analysis": {
    "current_ps": 12.5,
    "current_pe": 35.2,
    "five_year_avg_ps": 10.8,
    "five_year_avg_pe": 28.4,
    "sector_median_ps": 8.2,
    "sector_median_pe": 24.6,
    "valuation_premium_discount_pct": 52.4,
    "market_expectation_assessment": "Trading at 52% premium to sector median, reflecting market's confidence in cloud growth acceleration and AI integration. Current P/S of 12.5 is 16% above 5-year average, suggesting elevated expectations for margin expansion and sustained revenue growth in Azure and Microsoft 365."
  },
  "overall_assessment": {
    "confidence_level": 0.87
  }
}
```

---

## Query 2: Margin Trend Deep Dive

**Input:**
```
What is Tesla's (TSLA) net margin trend over the last 3-5 years, what's driving the expansion or compression, and what is a realistic target margin going forward?
```

**Expected Output:**
```json
{
  "company_overview": {
    "ticker": "TSLA",
    "sector": "Automotive - Electric Vehicles"
  },
  "profitability_analysis": {
    "current_net_margin": 0.142,
    "net_margin_3yr_trend": [
      {"period": "2021", "margin": 0.103},
      {"period": "2022", "margin": 0.151},
      {"period": "2023", "margin": 0.154},
      {"period": "2024", "margin": 0.142}
    ],
    "margin_drivers": [
      {
        "factor": "Scale economies in manufacturing",
        "impact": "positive",
        "contribution_estimate": "+4.2%"
      },
      {
        "factor": "Price cuts to maintain market share",
        "impact": "negative",
        "contribution_estimate": "-2.8%"
      },
      {
        "factor": "Regulatory credit sales declining",
        "impact": "negative",
        "contribution_estimate": "-1.5%"
      },
      {
        "factor": "Energy storage margin improvement",
        "impact": "positive",
        "contribution_estimate": "+0.9%"
      }
    ],
    "target_margin": 0.165,
    "margin_trajectory": "Realistic target of 16.5% achievable by 2026 if: (1) manufacturing scale continues with Gigafactory expansion, (2) full self-driving software adoption reaches 30%+ of fleet (high-margin recurring revenue), (3) energy storage maintains 20%+ margins and grows to 15% of revenue. Downside risk to 12% if price war intensifies."
  },
  "overall_assessment": {
    "confidence_level": 0.78
  }
}
```

---

## Query 3: Debt Structure and Risk Assessment

**Input:**
```
How is AT&T's (T) debt structured — maturity, interest rates, covenants — and does the debt-to-EBITDA ratio leave room for growth investment or create refinancing risk?
```

**Expected Output:**
```json
{
  "company_overview": {
    "ticker": "T",
    "sector": "Telecommunications"
  },
  "debt_analysis": {
    "total_debt": 132400000000,
    "debt_to_ebitda": 2.8,
    "interest_coverage": 4.2,
    "maturity_profile": {
      "near_term_0_3yrs": 24800000000,
      "mid_term_3_7yrs": 48600000000,
      "long_term_7plus_yrs": 59000000000,
      "weighted_avg_maturity_years": 6.8
    },
    "weighted_avg_interest_rate": 0.043,
    "covenant_status": "compliant",
    "key_covenants": [
      {
        "type": "Debt-to-EBITDA cap",
        "threshold": 3.5,
        "current": 2.8,
        "headroom": "20%"
      },
      {
        "type": "Interest coverage floor",
        "threshold": 2.0,
        "current": 4.2,
        "headroom": "110%"
      }
    ],
    "refinancing_risk": "moderate",
    "growth_capacity_assessment": "Debt-to-EBITDA of 2.8x provides modest room for growth investment. With $24.8B maturing in next 3 years and likely higher refinancing rates, free cash flow will be constrained. Current interest coverage of 4.2x is healthy but declining. Can support ~$15-20B in strategic capex annually for 5G/fiber buildout without breaching covenants, but M&A capacity is limited. Dividend commitment (~$8B annually) further reduces flexibility."
  },
  "overall_assessment": {
    "key_risks": [
      "Rising interest rates increase refinancing costs on $24.8B near-term maturities",
      "Slow 5G monetization could pressure EBITDA and tighten covenant headroom",
      "Dividend commitment limits deleveraging speed"
    ],
    "confidence_level": 0.82
  }
}
```

---

## Query 4: Growth Trajectory Sustainability

**Input:**
```
What has been Shopify's (SHOP) revenue and sales growth trajectory, is it organic or acquisition-driven, and how sustainable is the current growth rate?
```

**Expected Output:**
```json
{
  "company_overview": {
    "ticker": "SHOP",
    "sector": "E-commerce Software"
  },
  "growth_analysis": {
    "revenue_growth_rate": 0.26,
    "sales_growth_cagr_3yr": 0.31,
    "sales_growth_cagr_5yr": 0.48,
    "organic_vs_acquisition_split": {
      "organic_contribution": 0.92,
      "acquisition_contribution": 0.08,
      "key_acquisitions": [
        {"name": "Deliverr", "year": 2022, "revenue_impact": "~$400M annually"}
      ]
    },
    "growth_sustainability": "Current 26% growth rate is predominantly organic (92%), driven by GMV expansion and merchant additions. However, sustainability is challenged by: (1) deceleration from 48% 5-year CAGR to 26% current - normalizing post-pandemic e-commerce boom, (2) increasing competition from BigCommerce, Wix, and enterprise solutions, (3) enterprise segment growing faster (35%) than SMB segment (20%), indicating market maturation. Realistic sustainable rate: 18-22% through 2026 as enterprise adoption accelerates but SMB growth moderates. Key upside levers: international expansion (currently 52% of GMV), B2B commerce penetration, and Shopify Payments attachment rate improvement."
  },
  "overall_assessment": {
    "confidence_level": 0.75
  }
}
```

---

## Query 5: Scenario Analysis for Valuation Changes

**Input:**
```
Given Nvidia's (NVDA) current P/S at 24.5, net margins at 53%, and sales growth at 125%, what combination of improvements would justify a higher valuation multiple, and what's the downside if metrics deteriorate?
```

**Expected Output:**
```json
{
  "company_overview": {
    "ticker": "NVDA",
    "sector": "Semiconductors - AI/Graphics"
  },
  "valuation_analysis": {
    "current_ps": 24.5,
    "sector_median_ps": 6.8,
    "valuation_premium_discount_pct": 260
  },
  "profitability_analysis": {
    "current_net_margin": 0.53
  },
  "growth_analysis": {
    "revenue_growth_rate": 1.25
  },
  "scenario_analysis": {
    "current_scenario": {
      "ps_ratio": 24.5,
      "net_margin": 0.53,
      "revenue_growth": 1.25,
      "implied_valuation": "Market pricing in sustained AI dominance with multi-year 80%+ growth runway"
    },
    "upside_case": {
      "title": "AI Infrastructure Dominance Extended",
      "assumptions": {
        "net_margin": 0.56,
        "revenue_growth": 1.40,
        "ps_ratio": 28.0
      },
      "margin_improvement_drivers": "Software/networking mix shift, Blackwell yields improve",
      "growth_acceleration_drivers": "Sovereign AI buildouts, enterprise inference deployment wave",
      "implied_stock_upside_pct": 35,
      "probability": 0.25,
      "confidence": 0.68
    },
    "downside_case": {
      "title": "Competition & Demand Normalization",
      "assumptions": {
        "net_margin": 0.45,
        "revenue_growth": 0.35,
        "ps_ratio": 15.0
      },
      "margin_compression_drivers": "AMD/custom ASIC competition forces pricing pressure, warranty/support costs rise",
      "growth_deceleration_drivers": "Hyperscaler capex normalization, H100/H200 replacement cycle lengthens, inference moves to cheaper alternatives",
      "implied_stock_downside_pct": -52,
      "probability": 0.35,
      "confidence": 0.71
    },
    "key_sensitivity_factors": [
      {
        "factor": "Gross margin sustainability",
        "impact": "1% margin change = ~4% valuation impact given current P/S"
      },
      {
        "factor": "Revenue growth trajectory",
        "impact": "Growth normalization to 35% (still strong) could compress P/S to 15-18x"
      },
      {
        "factor": "Competitive positioning",
        "impact": "Market share loss to AMD/custom silicon most critical risk - could drive 20%+ multiple compression"
      }
    ]
  },
  "overall_assessment": {
    "valuation_verdict": "Current P/S of 24.5 prices in near-perfect execution with minimal competition. Risk/reward appears asymmetric to downside unless growth re-accelerates beyond current 125% pace or margins expand to 56%+.",
    "key_risks": [
      "Valuation multiple extremely sensitive to growth deceleration",
      "Competition from AMD, custom ASICs not fully priced in",
      "Hyperscaler capex cyclicality could trigger sharp revaluation"
    ],
    "key_opportunities": [
      "Software layer monetization (CUDA, AI Enterprise) could drive margin expansion",
      "Automotive/robotics revenue streams provide diversification",
      "Sovereign AI spending wave extends growth runway"
    ],
    "confidence_level": 0.79
  }
}
```

---

## Summary of Query Types

These examples demonstrate the agent's capability across:

1. **Valuation comparison** - current vs historical vs peers
2. **Margin analysis** - trend identification and driver decomposition  
3. **Debt structure assessment** - comprehensive risk evaluation
4. **Growth sustainability** - organic vs inorganic analysis
5. **Scenario modeling** - sensitivity analysis for valuation changes

Each response includes confidence scoring and structured data suitable for further quantitative analysis or integration into forecasting models.
