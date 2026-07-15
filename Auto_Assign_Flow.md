# Record Triggered Flow

Trigger: On create of Support_Ticket__c

Logic:
1. If Priority = Critical -> Assign Tier-2 Queue
2. Else Assign Tier-1 Queue
3. Notify assigned owner
