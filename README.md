# Joy-Farm-Dairy-Analysis
Dairy Farm Contract Analysis: Current vs Proposed Milk Supply Contract

A bookkeeping-to-insight project: using five years of a dairy farm's delivery records to compare its current milk supply contract against a proposed one, ahead of contract negotiations.

Confidentiality note: The farm is referred to as "Joy Farm" and the buyer as a "Kenyan milk processor". The raw delivery data is client-confidential and is not included in this repository.
<img width="1599" height="1099" alt="Joy Farm Dairy Analysis" src="https://github.com/user-attachments/assets/8a360229-8be3-4034-a17c-6745b55e7a61" />
<img width="2600" height="1200" alt="Joy Farm Contract Comparison" src="https://github.com/user-attachments/assets/c2d3970b-2b2e-4878-ba98-7cab14ecdb3f" />



Current vs proposed contract

Background

I was engaged as the bookkeeper for Joy Farm from 2022 onwards, maintaining monthly revenue workbooks (one per month, January 2022 to October 2026, 58 files in total).

Joy Farm supplies milk to a Kenyan milk processor under a contract that pays a base price plus bonuses across several parameters. The processor has proposed new terms, and the farm's Directors needed evidence to decide how to approach the next round of negotiations.

Scope: four farm-specific parameters

This analysis deliberately focuses on only four parameters that are specific to the farm and vary from farm to farm:

Parameter	What it measures
Quantity	Volume of milk delivered
Butterfat (BFT)	Fat content of the milk
Total Plate Count (TPC)	Bacterial load; an indicator of hygiene and cooling
Aflatoxin (AFM)	Mycotoxin contamination, linked to feed quality

These four are driven by the farm's own herd, feed and handling practices, so they determine the quality premiums and revenue the farm actually earns. The contracts contain other items as well, but those are not covered here. The conclusions apply only to these four parameters and should not be read as a full valuation of either contract. Results will differ from farm to farm.

Workflow
1. Source data

Fifty-eight monthly Excel workbooks, each recording daily deliveries with the quantity and quality readings. Layouts varied from file to file: column positions moved, some dates were stored as text or serial numbers, and some workbooks carried weekly tabs and summary rows.

2. Extraction and cleaning with Claude

I uploaded the workbooks to Claude and asked it to extract date, quantity, FAT, AFM and TPC into one running sheet. The steps were:

Convert all dates to long date format (e.g. Monday, January 03, 2022).
Detect month inconsistencies: a May workbook should only contain May dates. Where it did not, the day and month had been entered the wrong way round, so they were swapped back. About 115 dates were corrected this way.
Fix a small number of year typos (for example 2027 or 2016 in a 2026 file) and mistyped months where a day/month swap was not possible.
Read columns by header name rather than position, to cope with the changing layouts.
Exclude blank or all-zero rows, and keep text entries such as <50 as entered rather than inventing a number.
Log every change in a "Date corrections" sheet so the cleaning is fully traceable.

The result was a single sheet of 743 delivery records from January 2022 to October 2026.

3. Further cleaning in Excel and outlier confirmation

The extracted sheet was cleaned further in Excel. Extreme values were reviewed and confirmed against the farm's records. One record was confirmed as an outlier and deleted; all other unusual values were verified as genuine and kept.

4. Visualisation in Tableau

The cleaned sheet was loaded into Tableau to chart each parameter over time and to produce summary tiles (average TPC, butterfat and aflatoxin) and a milk quantity trend.

5. Contract comparison using averages

The averages of the four parameters were applied to each contract's terms to estimate revenue per average delivery:

	Current contract	Proposed contract
Average quantity	2,245	2,245
Average aflatoxin	55.56	55.56
Average TPC	77,508	77,508
Average butterfat	3.781	3.781
Base price	46	50
Aflatoxin bonus	+3	-1
TPC bonus	+3	+3
Butterfat bonus	+2	0
Total price per litre (KES)	54	52
Revenue at average delivery (KES)	121,230	116,740

Total price = base price + the three bonuses. Revenue = total price × average quantity.

Findings
The proposed contract pays less on these four parameters. Revenue per average delivery falls from KES 121,230 to KES 116,740, a reduction of KES 4,490 (about 3.7%).
The higher base price does not make up for the lost bonuses. The base price rises by KES 4, but the aflatoxin bonus swings from +3 to -1 (a KES 4 swing) and the butterfat bonus drops from +2 to 0, leaving a net change of -KES 2 per litre.
Aflatoxin terms are the biggest change. The proposed contract is more punitive on aflatoxin, removing a bonus the farm currently earns and replacing it with a penalty.
Quantity has grown over the five years and aflatoxin readings have improved.
Butterfat is flat. This is consistent with the herd being mainly Holstein-Friesian, a breed known for high volume rather than high butterfat. A butterfat-based bonus is therefore harder for this farm to earn.
TPC is variable across the period rather than steadily improving, and is worth monitoring.
Why data analysis matters in contract negotiations

Contract terms can look attractive on the surface. Here, the proposed contract offers a higher base price (KES 50 against KES 46), which reads as an improvement. It was only by applying the farm's own delivery records to both sets of terms that the real effect became clear: after the bonus changes, the farm earns less.

Data analysis helps in situations like this in several ways:

It replaces impressions with evidence. The Directors can negotiate from the farm's actual performance over five years rather than from memory or from the headline price.
It shows the real effect of each clause. Breaking the price into base price and bonuses revealed that the aflatoxin and butterfat terms drive the shortfall, so negotiation can be aimed at those clauses.
It quantifies the stakes. A difference of KES 2 per litre is easy to overlook, but at the farm's average delivery it is KES 4,490.
It reveals trends and strengths. Rising milk quantity and improving aflatoxin readings give the farm leverage, while the flat butterfat result explains why a butterfat bonus is hard for this herd to earn.
It makes the farm's position credible. Figures drawn from cleaned, traceable records are harder for the other side to dispute.
It prepares the farm for what comes next. The same records can be used to track whether quality parameters hold up under whichever terms are agreed.

It also shows why good record keeping matters. The analysis was possible because the farm's monthly records had been kept consistently since 2022, and because the data was then cleaned and checked before any conclusions were drawn.

Limitations
Only four parameters are compared; other contract terms are excluded.
The comparison uses averages. If bonuses are paid on thresholds or per-delivery readings, day-to-day variation could change the result.
Revenue is shown per average delivery, not annualised.
One outlier record was removed, and a small number of source rows were blank or incomplete.
Tools
Microsoft Excel: monthly record keeping, further data cleaning and the contract comparison model.
Tableau: time-series visualisations and summary tiles for quantity, butterfat, TPC and aflatoxin.
Claude: extracting and standardising data from the monthly workbooks.
Python (matplotlib): the summary chart for the Directors' presentation.
Repository contents
File	Description
README.md	This document
Joy Farm Contract Comparison.png	Summary chart for the Directors' presentation

Raw data and the Tableau workbook are excluded for client confidentiality.
