# Indian Payroll Calculator (Excel)

I built this Excel workbook to learn how Indian payroll works, from salary structure to the final settlement. It uses made-up employees and the rules in force in December 2026.

## What it does
- Splits gross salary into basic, HRA and special allowance, and cuts pay for loss of pay (LOP) days
- Works out PF, ESI, professional tax (Karnataka) and TDS, and then net pay
- Shows what each employee costs the company, including the employer's PF and ESI
- Flags bad inputs, like more LOP days than the month has, or net pay below zero
- Makes a payslip for any employee picked from a dropdown
- Works out a full and final settlement: pay for the last month, leave encashment, notice recovery and gratuity, with their due dates

## Screenshots
![Payroll sheet](screenshots/payroll.png)
![Payslip](screenshots/payslip.png)
![Full and final settlement](screenshots/fnf.png)
![Assumptions](screenshots/assumptions.png)

## How the workbook is set up
- **Assumptions** holds every rate, limit and slab, with its source and the date I checked it. When a rule changes, I change one cell.
- **Payroll** has one row per employee, with all the calculations.
- **Payslip** shows one employee at a time.
- **FnF** works out the settlement when someone leaves.

## Rules used (as of December 2026)
- PF is 12% for the employee and 12% for the employer, on basic pay up to a ceiling of ₹25,000 (raised from ₹15,000 on 17 September 2026).
- ESI is 0.75% from the employee and 3.25% from the employer. It applies only if gross is ₹21,000 or less.
- Karnataka professional tax is ₹200 a month for gross of ₹25,000 and above.
- TDS follows the new tax regime: a ₹75,000 standard deduction, slabs from 5% to 30%, no tax up to ₹12 lakh taxable income, marginal relief just above it, and 4% cess.
- Gratuity is 15/26 of last basic for each year of service, for people with five or more years, capped at ₹20 lakh. More than six months counts as a full year.
- Wages are due within two working days of leaving, and gratuity within 30 days.

## Tests I ran
- Gross of exactly ₹21,000 with 3 LOP days. ESI still applies, calculated on the reduced pay, and net pay is ₹17,624.
- Gross of ₹21,001. No ESI.
- 35 LOP days in a 30-day month. The Check column shows ERROR.
- Monthly gross of ₹1,06,500. This lands just above the ₹12 lakh tax limit, so marginal relief applies and TDS is about ₹260 a month.
- Someone with 4 years and 11 months of service. No gratuity, because they are a month short.
- 7 years and 6 months, plus 8 days of service. Gratuity is paid for 8 years.

## What it does not cover
- The old tax regime, surcharge on very high incomes, and overtime or variable pay
- Karnataka's ₹300 professional tax in February. I used ₹200 for every month.
- PF, ESI and TDS on the final month in the settlement. I enter any such amount by hand.
- A 30-day month is fixed for LOP calculations.

## About
All employees and figures are made up. I built this as a learning project. Rates come from official notifications and are listed on the Assumptions sheet. Check them again before using this for anything real.

Megha Gowda
