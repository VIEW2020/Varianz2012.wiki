## Data Management
The initial raw VARIANZ dataset contained 3,972,777 individuals. Using the latest primary / secondary mapping provided in the NHI by MoH (August 2019), duplicate ENHIs were removed (where multiple secondary keys were mapped to a single primary key). The following steps were taken to remove cohort members deemed necessary to ensure quality. In total, 2,012,706 people were removed. The study consists of 5 years of follow-up with the end-of-study at 2017-12-31. The following removal processes were implement:

1. Remove people with missing enriched meshblocks: -379
2. Remove people outside of 30 - 74 years of age: -1850129
3. Remove people who died before time zero: -9875
4: Remove people without a valid NZDep score: -3689
5. Remove people with dispensing 28 days after death: -692
6. Remove people with a history of CVD admission: -128816 
7. Remove people with 3x loop-diuretics in last 5 years: -19090
8. Remove people with unknown gender "U": -36

