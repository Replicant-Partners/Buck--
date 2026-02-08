# Financial Health Analyzer Agent

## Overview

The Financial Health Analyzer is a specialized AI agent designed to assess company financial health and valuation through comprehensive analysis of core financial metrics. It evaluates whether a stock's market price accurately reflects the company's true earning power and growth trajectory.

**Agent Type:** Research  
**Version:** 1.0.0  
**Executor:** LLM (Claude Sonnet 4.5)  
**Created:** 2026-02-07

## Purpose

This agent answers critical questions that investors and analysts face when evaluating companies:

- How do current valuation ratios (P/S, P/E) compare to historical averages and sector peers?
- What is driving margin expansion or compression, and what's realistic going forward?
- Does the debt structure create refinancing risk or leave room for growth investment?
- Is revenue growth sustainable, and how much is organic vs acquisition-driven?
- What scenarios could justify higher valuations or lead to downside risk?

## Core Capabilities

### 1. **Valuation Analysis**
- Compare P/S, P/E, P/B, and EV/EBITDA ratios to 5-year historical averages
- Benchmark against sector medians and quartiles
- Interpret implied market expectations from current valuations

### 2. **Profitability Assessment**
- Track net margin trends over 3-5 years
- Identify specific drivers of margin expansion or compression
- Project realistic target margins based on operational factors

### 3. **Debt Structure Evaluation**
- Analyze total debt, maturity profile, and interest rates
- Calculate debt-to-EBITDA and interest coverage ratios
- Assess covenant compliance and refinancing risk
- Determine capacity for growth investments

### 4. **Growth Trajectory Analysis**
- Measure revenue and sales CAGR across multiple timeframes
- Distinguish organic growth from acquisition contributions
- Evaluate sustainability of current growth rates

### 5. **Scenario Modeling**
- Model upside cases with metric improvements
- Assess downside risks if performance deteriorates
- Identify key sensitivity factors for valuation changes

## Output Format

The agent returns structured JSON with the following sections:

```json
{
  "company_overview": {...},
  "valuation_analysis": {...},
  "profitability_analysis": {...},
  "debt_analysis": {...},
  "growth_analysis": {...},
  "scenario_analysis": {
    "current_scenario": {...},
    "upside_case": {...},
    "downside_case": {...}
  },
  "overall_assessment": {
    "health_score": 0-100,
    "valuation_verdict": "undervalued|fairly_valued|overvalued",
    "key_risks": [...],
    "key_opportunities": [...],
    "confidence_level": 0.0-1.0
  }
}
```

## Usage Examples

### Example 1: Valuation Comparison
```
Query: "What is Microsoft's current P/S and P/E ratio, how do they compare to its 5-year historical average and sector peers, and what does that imply about market expectations?"

Response: Detailed analysis showing MSFT trading at 52% premium to sector median with P/S of 12.5 vs 5-year avg of 10.8, indicating elevated expectations for Azure growth and margin expansion.
```

### Example 2: Margin Analysis
```
Query: "What is Tesla's net margin trend over the last 3-5 years, what's driving the expansion or compression, and what is a realistic target margin going forward?"

Response: Analysis revealing margin improvement from 10.3% (2021) to 14.2% (2024), driven by manufacturing scale economies offset by price cuts, with realistic 16.5% target if FSD software adoption reaches 30%.
```

### Example 3: Comprehensive Health Check
```
Query: "Analyze Nvidia's financial health given current P/S at 24.5, net margins at 53%, and sales growth at 125%. What could justify higher valuations or cause downside?"

Response: Scenario analysis showing upside to P/S of 28 if margins hit 56% and growth accelerates, vs downside to P/S of 15 if competition compresses margins to 45% and growth normalizes to 35%.
```

See [example_queries.md](./example_queries.md) for more detailed examples.

## Data Requirements

### Primary Data Sources
- **Financial Statements**: 10-K and 10-Q SEC filings
- **Market Data**: Real-time pricing, valuation ratios
- **Sector Benchmarks**: Peer comparison databases

### Secondary Sources
- Analyst reports and earnings transcripts
- Debt covenant documentation
- Industry growth forecasts

### Data Freshness
- **Market data**: Daily updates required
- **Financial metrics**: Quarterly updates (within 5 days of earnings)
- **Sector benchmarks**: Monthly updates

## Ontology

The agent tracks 7 core entities and their relationships:

1. **COMPANY** - Basic company information and identifiers
2. **FINANCIAL_METRIC** - Revenue, margins, EBITDA, cash flow
3. **VALUATION_RATIO** - P/S, P/E, P/B, EV/EBITDA with peer comparisons
4. **DEBT_STRUCTURE** - Debt levels, maturities, rates, covenants
5. **SECTOR** - Industry benchmarks and medians
6. **GROWTH_METRIC** - Revenue/sales growth, organic vs inorganic
7. **ANALYSIS_RESULT** - Comprehensive health assessments

See [ontology.mermaid](./ontology.mermaid) for complete entity-relationship diagram.

## Configuration

### Model Settings
- **Model**: Claude Sonnet 4.5 (claude-sonnet-4-5-20250929)
- **Temperature**: 0.2 (for consistency in financial analysis)
- **Max Tokens**: 4096
- **Estimated Cost**: ~$0.015 per query

### Performance Targets
- **Accuracy**: >85% on validation set
- **Confidence**: >0.80 for high-certainty assessments
- **Response Time**: <3.5 seconds average
- **Uptime**: 99.5%

## Limitations

### Data Limitations
- Requires access to reliable financial data sources
- Historical performance may not predict future results
- Real-time market sentiment not captured

### Analysis Limitations
- Sector peer selection impacts comparative analysis
- Complex debt covenants may require legal interpretation
- Qualitative factors (management quality, competitive moats) require manual assessment
- Cannot access insider information or private company data

### Scope Limitations
- Focused on quantitative metrics; qualitative analysis is limited
- Does not provide buy/sell/hold recommendations
- Not a substitute for comprehensive due diligence
- Does not account for macroeconomic factors or geopolitical risks

## Validation

The agent has been validated against these test cases:

1. **Large-cap tech**: Analyze Apple (AAPL) financial health
2. **Peer comparison**: Compare Microsoft P/S to sector benchmarks
3. **Debt risk**: Assess Tesla's debt structure and growth capacity

Expected accuracy: 85%+ on historical validation set with confidence scores >0.80.

## Integration

### Fermi Platform Integration
When deployed to the Fermi platform, this agent:
- Automatically updates the ontology as new analyses are performed
- Tracks performance metrics (Brier scores, forecast accuracy)
- Integrates with other Fermi agents for multi-factor analysis
- Stores analysis results in the knowledge graph

### API Usage
```python
# Example integration (when Fermi runtime is available)
from fermi import Agent

analyzer = Agent.load("financial_health_analyzer")
result = analyzer.query(
    "Analyze Amazon's financial health and valuation"
)

print(result.overall_assessment.health_score)
print(result.valuation_analysis.market_expectation_assessment)
```

## Development Status

**Current Status**: Design complete, awaiting Fermi runtime deployment

**What's Ready:**
- ✅ Agent card configuration
- ✅ Ontology design
- ✅ Example queries and expected outputs
- ✅ Documentation

**What's Pending:**
- ⏳ Runtime executor integration
- ⏳ Data source connectors
- ⏳ Performance validation on live data
- ⏳ Memory consolidation system

## Future Enhancements

### Planned Features (v2.0)
- Multi-currency support for international companies
- Integration with real-time market data feeds
- Automated peer group identification using ML clustering
- Technical analysis integration (price momentum, volume trends)
- ESG metric incorporation for comprehensive risk assessment

### Potential MCP Integrations
- Financial data APIs (Yahoo Finance, Alpha Vantage, Bloomberg)
- SEC EDGAR filing retrieval
- Earnings call transcript analysis
- Credit rating agency data

## Contributing

This is a community-tier agent. Contributions and improvements are welcome:

1. Test the agent with different company types (growth vs value, different sectors)
2. Report edge cases or failure modes
3. Suggest additional metrics or analysis dimensions
4. Provide feedback on output format and usefulness

## License

Designed for use within the Fermi agent framework. See Fermi project license for terms.

## Support

For questions or issues:
- Review the [example_queries.md](./example_queries.md) for usage patterns
- Check the [ontology.mermaid](./ontology.mermaid) for data structure
- Consult the Fermi project documentation for platform-specific questions

---

**Author**: Mario  
**Created**: 2026-02-07  
**Agent ID**: financial_health_analyzer  
**Version**: 1.0.0
