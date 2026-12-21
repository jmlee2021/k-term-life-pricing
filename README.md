# Korean Term Life Pricing

## Purpose
I am rebuilding the price of a Korean term life product, comparing it with the insurer's published premium, and explaining the difference.

## Planned steps
| Step | What I will do |
|---|---|
| 1. Mortality | Prepare the death rate at each age |
| 2. Premium | Calculate the net and gross premium using those rates |
| 3. Check | Compare my premium with the published premium |
| 4. Reserve (준비금) | Calculate how much to set aside each year for future claims |
| 5. IFRS17 BEL | Calculate today's value of the expected future cash flows |
| 6. Experience study | Compare actual deaths with expected deaths |

## Data
| Part | Data | Why |
|---|---|---|
| Pricing | KIDI 9th 경험생명표 (Korea) | The product is sold in Korea |
| Experience study | SOA ILEC (US) | Free and detailed public data |

## Limitations
- **Pricing method:** the insurer's actual pricing method is not public.
- **Older table:** I use the 9th 경험생명표 because I could not get the 10th for free. Death rates have since improved, so my price may be too high.
- **5-year ages:** the table gives rates only every 5 years of age, so I estimate the ages in between.
- **Industry average:** the table is an average of many insurers, so this insurer's customers may be different.
- **Lapse:** I assume nobody cancels the policy, which may make my price different from the insurer's.
