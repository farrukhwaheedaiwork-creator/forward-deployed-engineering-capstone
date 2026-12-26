Associate FDE Certification — CFS Customs Clearance Capstone

Fictional case: Crescent Freight Services (CFS), its people, systems, and data are fictional and created for the Associate Forward Deployed Engineering (FDE) course.

Problem & Findings
Sponsor ask: An AI tracker for customs status.
Real cause: 40.0% of shipments arrive incomplete, complete files wait 1.8 days in an oldest-first queue, and 28.3% are rejected first time (HS code, weight, value, missing certificate), costing CFS $29,025/month in demurrage.
Solution: Triage incoming mailbox packets, extract fields via an in-country model (model-B v1), enforce deterministic code hard checks (lb→kg, gross weight rule, active HS tariff lookup), and route flagged cases to clerks before manual entry in ClearTrack and TradeGate.
