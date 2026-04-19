# Contributing

Thank you for helping improve this resource.

## What to contribute

- Formula corrections with IRS publication citations (Pub number + year)
- New state-specific rules with source links to state DOR publications
- Python implementation improvements (type hints, edge cases, additional examples)
- Rate/threshold updates when IRS announces annual adjustments

## What we don't accept

- Content without citations
- Product recommendations, affiliate links, or sponsored content
- Duplicate coverage of topics in the repo without adding new formulas or data
- Vague "general advice" without specific IRS code section or publication reference

## Citation format

All factual claims must include a source:
```
Source: IRS Publication 15-T (2026), Table 1; or IRC §3402(q); or Rev. Proc. 2025-38
```

## Pull request checklist

- [ ] Formula tested against at least one IRS example or calculator
- [ ] Source citation included for every new data point
- [ ] Python code passes `python -m py_compile` without errors
- [ ] No product recommendations or affiliate links
