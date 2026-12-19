# Feasibility Analysis

TITLE: Development of a Web-based Community Hazard and Road Condition Reporting Platform using React, TypeScript, and Supabase for VSU Students and Baybay City Residents
TEAM: Ctrl Alt Delight

## Items

```csv
# Best tolerance: Conservative; NPV PHP -3386288; cumulative payback is not reached by Year 10 under full salaries.
# Best explored funding benchmark: Conventional Tech; NPV PHP -2747043; no payback, with reduced founder compensation.
# Higher tolerances add a Software Tester, then Operations/Marketing, then executive/finance roles; NPVs are PHP -4914837, -11149698 and -49349174.
# Sensitivity: 25% slower adoption NPV PHP -3479285; 20% lower sponsor amount PHP -3460686; one-year-later launch PHP -3447292.
# The result depends most on a hypothetical, uncommitted local sponsor; business logic v1.1 sets no payer or price.
# Base assumes one Technical Lead founder because v1.1 omits headcount and role allocation; Baybay has 111848 residents (PSA 2020).
# VSU welcomed 2399 first-year students at its main campus in 2024-2025; this is a market proxy, not a paying-user count.
# Keep access free; use static hosting and bank-transfer sponsorship, Supabase Pro for backups, remote work, and existing devices.
Type,Category,Item,Description,Value per Year,From Year,Thru Year,Stable,Staff
Inflow,Enterprise Sales,Others,"One VSU/Baybay public-service sponsor; PHP 50,000 in Y1, growing 5% annually with reach",50000,1,10,No,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","One-person company incorporation and SEC registration reserve; one-time estimate",5000,0,0,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Initial Baybay barangay clearance and mayor's permit reserve; quote pending",5000,0,0,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Annual Baybay local business tax, barangay clearance and mayor's permit reserve",5000,1,10,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Annual SEC filing and BIR returns; founders self-file",2000,1,10,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Income-tax provision is zero while the base case remains loss-making",0,1,10,Yes,
Outflow,Professional Services,Legal,"Privacy notice and terms review by local counsel; one-time estimate",15000,0,0,Yes,
Outflow,Personnel Services,Honoraria,"Technical founder honorarium at 20% of PHP 54,000 monthly salary",129600,0,2,Yes,
Outflow,Labor and Wages,Labor and wages [salary item: list its Staff; leave Value per Year empty],"Technical Lead at PHP 54,000 monthly salary from Year 3",,3,10,Yes,Technical Lead
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Employer SSS, PhilHealth and Pag-IBIG estimated at PHP 5,080 monthly",60960,3,10,Yes,
Outflow,Operating Expenses,Others,"Supabase Pro backend and storage at PHP 1,500 monthly after FX buffer; daily backups",18000,1,10,Yes,
Outflow,Operating Expenses,Others,"Custom .com domain and DNS renewal; PHP 1,500 yearly",1500,0,10,Yes,
Outflow,Operating Expenses,Advertising,"PHP 500 monthly targeted Facebook and campus/community-group promotion",6000,1,10,Yes,
Outflow,Equipment and Machinery,ICT equipment,"Replace one founder laptop every four years; PHP 45,000",45000,4,4,Yes,
Outflow,Equipment and Machinery,ICT equipment,"Replace one founder laptop every four years; PHP 45,000",45000,8,8,Yes,
```
