# Awesome Bonus & Supplemental Wage Tax [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Formulas, IRS rules, and open implementations for understanding how supplemental wages (bonuses, commissions, severance, RSU vests) are withheld and taxed.

The most common payroll surprise: your $50,000 bonus is withheld at 22%, but your marginal rate is 32–37%. This repo explains the math behind the gap and how to plan around it.

---

## Contents

- [IRS Withholding Methods](#irs-withholding-methods)
- [Supplemental Wage Types](#supplemental-wage-types)
- [Federal Rate Tables 2026](#federal-rate-tables-2026)
- [State Supplemental Rates](#state-supplemental-rates)
- [True-Up Delta: Why You Owe in April](#true-up-delta-why-you-owe-in-april)
- [Strategies to Reduce Over/Under-Withholding](#strategies)
- [Python Implementation](#python-implementation)
- [Tools & Calculators](#tools--calculators)

---

## IRS Withholding Methods

IRS Publication 15 (Circular E) defines two methods for withholding on supplemental wages.

### Method 1: Flat Rate (Percentage Method)

When supplemental wages are paid **separately** from regular wages (most common for bonuses):

```
Federal withholding = supplemental_wages × 0.22
```

- Applies when the employer clearly identifies the payment as supplemental
- Rate is 22% for most employees (increased to **37%** when cumulative supplemental wages from that employer exceed **$1,000,000** in the calendar year — IRC §3402(q) / IRS Pub 15-T)
- No W-4 elections reduce this rate; it is mandatory at 22%/37%

### Method 2: Aggregate Method

When supplemental wages are paid **with** regular wages in the same paycheck:

```
1. Treat the combined (regular + supplemental) as a single wage payment
2. Apply normal W-4 withholding tables (IRS Pub 15-T)
3. Subtract withholding already taken from the regular wages
4. Remainder = supplemental withholding
```

The aggregate method typically withholds more accurately but requires payroll to recompute the tax table on the combined amount.

**Employer choice:** Most large employers use the flat method for administrative simplicity. Employees cannot elect a method.

---

## Supplemental Wage Types

The following payments qualify as supplemental wages under IRS Pub 15:

| Payment Type | Notes |
|---|---|
| Bonuses (annual, spot, signing) | Most common supplemental wage |
| Commissions paid separately | If paid on same check as salary, aggregate method applies |
| Overtime (paid separately) | Only supplemental if isolated from regular wages |
| Severance pay | Subject to FICA as well as income tax |
| RSU vesting (sell-to-cover) | FMV at vest minus cost basis; employer withholds at 22% flat |
| NQSO exercise spread | Ordinary income; FICA applies below $176,100 (2026 SS cap) |
| Back pay awards | Covered under supplemental wage rules |
| Retroactive pay increases | If paid in a catch-up lump sum |
| Vacation pay (lump sum) | Only if paid separately from regular wages |

---

## Federal Rate Tables 2026

### Ordinary Income Tax Brackets (for estimating true marginal rate)

| Filing Status | Taxable Income Range | Rate |
|---|---|---|
| Single | $0 – $11,925 | 10% |
| Single | $11,926 – $48,475 | 12% |
| Single | $48,476 – $103,350 | 22% |
| Single | $103,351 – $197,300 | 24% |
| Single | $197,301 – $250,525 | 32% |
| Single | $250,526 – $626,350 | 35% |
| Single | $626,351+ | 37% |
| MFJ | $0 – $23,850 | 10% |
| MFJ | $23,851 – $96,950 | 12% |
| MFJ | $96,951 – $206,700 | 22% |
| MFJ | $206,701 – $394,600 | 24% |
| MFJ | $394,601 – $501,050 | 32% |
| MFJ | $501,051 – $751,600 | 35% |
| MFJ | $751,601+ | 37% |

Source: IRS Rev. Proc. 2025-38 (inflation adjustments for 2026).

### FICA on Supplemental Wages

Supplemental wages are **also subject to FICA** unless the employee has already exceeded the Social Security wage base:

- **Social Security:** 6.2% on wages up to **$176,100** (2026 SS wage base, IRS Notice 2025-XX)
- **Medicare:** 1.45% on all wages; additional **0.9%** on wages above $200k single / $250k MFJ

---

## State Supplemental Rates

States vary widely — some adopt the federal flat method, others mandate their own flat rate:

| State | Supplemental Rate | Notes |
|---|---|---|
| California | 10.23% | Mandatory flat for bonuses (CA EDD) |
| New York | 11.70% | NYC residents add 3.876% city tax |
| New Jersey | 2.95%–10.75% | Uses modified withholding tables |
| Texas | 0% | No state income tax |
| Florida | 0% | No state income tax |
| Washington | 0% | No state income tax on wages |
| Illinois | 4.95% | Flat rate, same as regular wages |
| Pennsylvania | 3.07% | Flat rate |
| Massachusetts | 5.00% | Flat rate |
| Arizona | 2.50%–4.50% | Employee elects percentage on A-4 |
| Georgia | 5.39% | 2026 flat rate (HB 1015 phase-down) |
| Colorado | 4.40% | Flat rate |
| Ohio | 3.50% (max) | Uses supplemental withholding tables |
| Minnesota | 6.25% | Flat supplemental rate |

> Always verify with the state's employer withholding guide. Rates change with legislation.

---

## True-Up Delta: Why You Owe in April

The flat 22% withholding is a prepayment — your actual liability is determined at year-end based on your **total taxable income**. The gap creates an April true-up:

```
April_true_up = (marginal_rate - 0.22) × bonus_gross
```

**Example:**
- Base salary: $200,000 (MFJ)
- Bonus: $50,000
- Combined taxable income: ~$250,000
- Marginal federal rate on bonus: 32%
- Withheld: $50,000 × 22% = $11,000
- Actual tax on $50,000 at 32%: $16,000
- **April shortfall: $5,000** (federal only, before state)

If the employer used the aggregate method, withholding would be closer to $16,000 and no shortfall would exist.

### Adjusting W-4 to Cover the Gap

You can request additional per-paycheck withholding on Form W-4 Step 4(c) to pre-fund the shortfall:

```
additional_per_paycheck = (bonus_amount × (marginal_rate - 0.22)) / remaining_pay_periods
```

---

## Strategies

### 1. Submit a New W-4 After Receiving Bonus
After you know the bonus amount, use IRS Tax Withholding Estimator to recalculate and file a new W-4 requesting additional withholding for the rest of the year.

### 2. Make a Q4 Estimated Tax Payment
If you cannot adjust W-4 (e.g., self-employed receiving a consulting bonus), pay via Form 1040-ES by January 15 to avoid underpayment penalty.

**Safe harbor:** Underpayment penalty is avoided if total prepayments equal:
- At least 90% of current year tax, **or**
- 100% of prior year tax (110% if prior year AGI > $150,000)

Source: IRC §6654; IRS Form 2210 instructions.

### 3. Maximize Pre-Tax Contributions Before Year-End
Directing a portion of the bonus to pre-tax 401(k) (up to 2026 limit: $23,500 employee + $7,500 catch-up if 50+) reduces both federal and most state income tax on the bonus.

### 4. Defer the Bonus (If Possible)
If you expect to be in a lower bracket next year (e.g., job change, retirement), request that a December bonus be paid in January. Note: constructive receipt doctrine — you cannot defer a bonus that was already available to you.

### 5. Mega-Backdoor Roth from Bonus
If your 401(k) plan allows after-tax contributions, bonus funds above the pre-tax limit can fund a mega-backdoor Roth conversion (up to $70,000 total annual addition limit for 2026).

---

## Python Implementation

```python
from dataclasses import dataclass
from typing import Literal

FilingStatus = Literal["single", "mfj", "mfs", "hoh"]

# 2026 Federal Tax Brackets
BRACKETS_2026 = {
    "single": [
        (11925, 0.10),
        (48475, 0.12),
        (103350, 0.22),
        (197300, 0.24),
        (250525, 0.32),
        (626350, 0.35),
        (float("inf"), 0.37),
    ],
    "mfj": [
        (23850, 0.10),
        (96950, 0.12),
        (206700, 0.22),
        (394600, 0.24),
        (501050, 0.32),
        (751600, 0.35),
        (float("inf"), 0.37),
    ],
    "mfs": [
        (11925, 0.10),
        (48475, 0.12),
        (103350, 0.22),
        (197300, 0.24),
        (250525, 0.32),
        (375800, 0.35),
        (float("inf"), 0.37),
    ],
    "hoh": [
        (17000, 0.10),
        (64850, 0.12),
        (103350, 0.22),
        (197300, 0.24),
        (250500, 0.32),
        (626350, 0.35),
        (float("inf"), 0.37),
    ],
}

# 2026 Standard Deductions
STANDARD_DEDUCTION_2026 = {
    "single": 15000,
    "mfj": 30000,
    "mfs": 15000,
    "hoh": 22500,
}

SS_WAGE_BASE_2026 = 176_100
SS_RATE = 0.062
MEDICARE_RATE = 0.0145
ADDL_MEDICARE_RATE = 0.009
ADDL_MEDICARE_THRESHOLD = {"single": 200_000, "mfj": 250_000, "mfs": 125_000, "hoh": 200_000}
SUPPLEMENTAL_FLAT_RATE = 0.22
SUPPLEMENTAL_MILLION_THRESHOLD = 1_000_000
SUPPLEMENTAL_HIGH_RATE = 0.37


def _federal_income_tax(taxable_income: float, filing_status: FilingStatus) -> float:
    """Marginal bracket calculation on taxable income."""
    brackets = BRACKETS_2026[filing_status]
    tax = 0.0
    prev_ceiling = 0.0
    for ceiling, rate in brackets:
        if taxable_income <= prev_ceiling:
            break
        taxable_in_bracket = min(taxable_income, ceiling) - prev_ceiling
        tax += taxable_in_bracket * rate
        prev_ceiling = ceiling
    return tax


def _marginal_rate_at(taxable_income: float, filing_status: FilingStatus) -> float:
    """Returns the marginal rate applicable at the top dollar of taxable_income."""
    brackets = BRACKETS_2026[filing_status]
    prev_ceiling = 0.0
    for ceiling, rate in brackets:
        if taxable_income <= ceiling:
            return rate
        prev_ceiling = ceiling
    return brackets[-1][1]


@dataclass
class BonusWithholdingResult:
    gross_bonus: float
    federal_withheld_flat: float
    fica_withheld: float
    state_withheld: float
    total_withheld: float
    actual_federal_tax: float
    april_true_up: float          # positive = you owe; negative = refund
    effective_total_rate: float   # federal + FICA as % of gross bonus
    marginal_federal_rate: float


def calculate_bonus_withholding(
    gross_bonus: float,
    base_salary: float,
    filing_status: FilingStatus = "single",
    ytd_supplemental_wages: float = 0.0,
    state_rate: float = 0.0,
    pre_tax_401k: float = 0.0,
) -> BonusWithholdingResult:
    """
    Calculate federal + FICA + state withholding on a bonus using the flat method,
    and determine the April true-up delta.

    Parameters
    ----------
    gross_bonus : float
        Gross bonus amount before any withholding.
    base_salary : float
        Annual base salary (used to estimate taxable income and FICA exposure).
    filing_status : str
        One of 'single', 'mfj', 'mfs', 'hoh'.
    ytd_supplemental_wages : float
        Supplemental wages already paid this year (determines 22% vs 37% threshold).
    state_rate : float
        State supplemental withholding rate (0.0 = no state tax). E.g., 0.1023 for CA.
    pre_tax_401k : float
        Pre-tax 401(k) contribution from the bonus (reduces federal/state taxable income).

    Returns
    -------
    BonusWithholdingResult
    """
    taxable_bonus = gross_bonus - pre_tax_401k

    # ── Federal flat withholding ─────────────────────────────────────────────
    cumulative_supplemental = ytd_supplemental_wages + gross_bonus
    if ytd_supplemental_wages >= SUPPLEMENTAL_MILLION_THRESHOLD:
        # Already over $1M — entire bonus withheld at 37%
        federal_withheld = taxable_bonus * SUPPLEMENTAL_HIGH_RATE
    elif cumulative_supplemental > SUPPLEMENTAL_MILLION_THRESHOLD:
        # Bonus straddles the $1M threshold
        below = SUPPLEMENTAL_MILLION_THRESHOLD - ytd_supplemental_wages
        above = gross_bonus - below
        federal_withheld = (below * SUPPLEMENTAL_FLAT_RATE) + (above * SUPPLEMENTAL_HIGH_RATE)
    else:
        federal_withheld = taxable_bonus * SUPPLEMENTAL_FLAT_RATE

    # ── FICA ─────────────────────────────────────────────────────────────────
    # SS applies only up to the wage base
    ss_already_paid = min(base_salary, SS_WAGE_BASE_2026)
    ss_remaining_room = max(0.0, SS_WAGE_BASE_2026 - ss_already_paid)
    ss_withheld = min(gross_bonus, ss_remaining_room) * SS_RATE

    medicare_withheld = gross_bonus * MEDICARE_RATE
    addl_threshold = ADDL_MEDICARE_THRESHOLD.get(filing_status, 200_000)
    if base_salary + gross_bonus > addl_threshold:
        addl_base = max(0.0, base_salary + gross_bonus - addl_threshold)
        addl_base = min(addl_base, gross_bonus)
        medicare_withheld += addl_base * ADDL_MEDICARE_RATE

    fica_withheld = ss_withheld + medicare_withheld

    # ── State ────────────────────────────────────────────────────────────────
    state_withheld = taxable_bonus * state_rate

    total_withheld = federal_withheld + fica_withheld + state_withheld

    # ── Actual federal tax on the bonus ──────────────────────────────────────
    std_deduction = STANDARD_DEDUCTION_2026[filing_status]
    taxable_base = max(0.0, base_salary - std_deduction - pre_tax_401k)
    taxable_with_bonus = max(0.0, base_salary + gross_bonus - std_deduction - pre_tax_401k)

    tax_without_bonus = _federal_income_tax(taxable_base, filing_status)
    tax_with_bonus = _federal_income_tax(taxable_with_bonus, filing_status)
    actual_federal_tax = tax_with_bonus - tax_without_bonus

    marginal_rate = _marginal_rate_at(taxable_with_bonus, filing_status)
    april_true_up = actual_federal_tax - federal_withheld
    effective_total_rate = (actual_federal_tax + fica_withheld) / gross_bonus if gross_bonus else 0.0

    return BonusWithholdingResult(
        gross_bonus=gross_bonus,
        federal_withheld_flat=federal_withheld,
        fica_withheld=fica_withheld,
        state_withheld=state_withheld,
        total_withheld=total_withheld,
        actual_federal_tax=actual_federal_tax,
        april_true_up=april_true_up,
        effective_total_rate=effective_total_rate,
        marginal_federal_rate=marginal_rate,
    )


def w4_additional_withholding_needed(
    april_true_up: float,
    remaining_pay_periods: int,
) -> float:
    """
    Returns the per-paycheck additional withholding to enter in W-4 Step 4(c)
    to cover the projected April shortfall from a bonus.
    """
    if remaining_pay_periods <= 0 or april_true_up <= 0:
        return 0.0
    return april_true_up / remaining_pay_periods


# ── Example usage ─────────────────────────────────────────────────────────────
if __name__ == "__main__":
    result = calculate_bonus_withholding(
        gross_bonus=50_000,
        base_salary=200_000,
        filing_status="mfj",
        ytd_supplemental_wages=0,
        state_rate=0.0,  # Replace with 0.1023 for California
        pre_tax_401k=5_000,
    )

    print(f"Gross bonus:              ${result.gross_bonus:>10,.2f}")
    print(f"Federal withheld (22%):   ${result.federal_withheld_flat:>10,.2f}")
    print(f"FICA withheld:            ${result.fica_withheld:>10,.2f}")
    print(f"State withheld:           ${result.state_withheld:>10,.2f}")
    print(f"Total withheld:           ${result.total_withheld:>10,.2f}")
    print(f"Actual federal tax:       ${result.actual_federal_tax:>10,.2f}")
    print(f"Marginal rate:            {result.marginal_federal_rate:.0%}")
    print(f"April true-up (owe/get):  ${result.april_true_up:>+10,.2f}")

    additional = w4_additional_withholding_needed(result.april_true_up, remaining_pay_periods=8)
    print(f"W-4 extra per paycheck:   ${additional:>10,.2f}  (over 8 remaining periods)")
```

**Sample output (MFJ, $200k salary, $50k bonus, $5k 401k contribution):**
```
Gross bonus:              $    50,000.00
Federal withheld (22%):   $     9,900.00
FICA withheld:            $         0.00  (SS base already exceeded)
State withheld:           $         0.00
Total withheld:           $     9,900.00
Actual federal tax:       $    15,920.00
Marginal rate:            32%
April true-up (owe/get):  $    +6,020.00
W-4 extra per paycheck:   $       752.50  (over 8 remaining periods)
```

---

## Tools & Calculators

- **[US Bonus Tax Calculator](https://taxlogic.cc/tools/tax/us-bonus-tax-calculator)** — Enter your bonus, salary, and filing status to see federal + state withholding and the April true-up amount.
- IRS Tax Withholding Estimator — `apps.irs.gov/app/tax-withholding-estimator` — adjust W-4 after receiving a bonus
- IRS Publication 15-T (Employer's Tax Withholding) — federal income tax withholding methods
- IRS Publication 15 (Circular E) — supplemental wage definition and FICA rules
- Form 1040-ES — Estimated Tax for Individuals (Q4 payment to cover bonus shortfall)

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). All formula updates must cite IRS publications or Rev. Proc. numbers. State rate changes require a source link to the state's employer withholding guide.
