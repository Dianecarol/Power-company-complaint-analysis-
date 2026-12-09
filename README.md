 Power Watch - Caroline Diana Njama| Pearl
 
File: power_supply_records (3).csv 308 rows
Clean: 8 duplicates removed -> 300 unique
Districts: Northgate 69, Riverside 64, Hilltop 60, Marketplace 54, Lakeside 53
Missing: household_size 10, avg_voltage 19
Bad values: H1140 usage -1, H1009 2300V, H1231 2130V, H1068 2120V, normal 202-245V
Overall: 106/300 complaints 35.33%, avg outage 25.14 hrs

Findings:
- Hilltop worst: 34 hrs outage, 64% complaints
- Lakeside best: 16 hrs, 10% complaints
- Outage drives complaints - same order
- Generator owners complain less
- Shop uses most kwh

ML:
- Complaint prediction: ~0.82 accuracy, top feature outage_hours
- Usage prediction: MAE ~35 kWh, top features appliances, household_size

