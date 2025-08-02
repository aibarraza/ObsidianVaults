# RevShare
- as of 2024.08.02

Our goal is to pay out 50% of the total company dollar, known as the *Revenue Share Pool*, to our agents on a monthly basis in the form of Revenue Share. 

This is complicated by the fact that we do not want to pay OVER our monthly Revenue Share Pool. However, given the current parameters, we typically are well UNDER our 50% goal each month. Because of this, Finance produces an adjustment bonus amount every month that we apply to all those receiving RevShare from Levels 1-3 to top us off at our 50% goal.  

The RevShare Process:
1. We need to tag all Qualifying Agents, *FLQA*.
	1. This occurs when PS staff run the FotM scripts on the First of the Month.
2. We need to tag all *Qualifying Transactions*.
	1. This occurs in real-time as transactions are settled in TRX and sent to IRSS (Benchmark Cache). 
3. Calculate the payouts.
	1. RevShare Payouts
	2. Adjustment Bonuses

## Agents  
##### FLA - *Front Line Agent*  
-  All agents are an FLA of their sponsor (Level 1) and their upline (Levels 2-7).

##### FLQA - *Front Line Qualifying Agent*  
- An FLA that meets the GCI requirement of $5,000 (US) earned in a rolling 6-month period ending the month before the FoftM. This dollar amount varies by *country*.  
- Revenue Share earning potential is driven by the number of FLQA agents an agent has in levels 4-7.


###### FLQA eligibility for an agent is twofold.  
1. Their FLQA status makes them eligible to pay RevShare to their *upline*.  
2. Having FLQA in their *downline* makes them eligible to receive RevShare.

## Transactions

### Transaction RevShare Eligibility
- When a *qualifying transaction* is settled in TRX a few things can happen.
	- Oracle, via IMS, creates an invoice for payments due to the agent, if any, for commissions.
	- IRSS receives the agent's *GCI* to be added to the agent's Benchmark Cache for this giving agent's FLQA calculation.
	- IRSS receives the *Company Dollar* amount for the Revenue Share Pool and Payout calculations.

#### Qualifying transactions  
- Sale/Listing files that are not *Personal Transactions*.  
- RRBPOs with GCI greater than $1,000.  
- Sale/Listing that is generating Company Dollar.  

#### Non-Qualifying transactions
- Personal Transactions.  
- RRBPOs with less than $1,000 GCI.  
- Settled transactions for Capped Agents.

### Transaction Settlement in TRX
- We must always differentiate clearly between *Close Date* and *Settlement Date*.

#### Close Date  
- The date a transaction closes escrow that is noted in the Closing Documents from the Closing Entity. 
- Determines an agent's eligibility as an *FLQA*.
- Dictates which month the RevShare for this transaction will be paid out.  
- Transactions that close *this* month, will be paid out *next* month.

#### Settlement Date  
- The date after the Close Date when the file is settled in TRX by our Transactions staff.  
- Can be the same date as the Close Date but will never be before.  
- The Settlement will trigger a RevShare calculation in IRSS and create any AP invoices if eXp is disbursing commission to our agent(s) (not RevShare).

## Payout Calculations
The current RevShare calculation does not allow us to disburse over 50% of Company Dollar collected, therefore we pay out an additional *Adjustment Bonus* with the payout so that we reach 50%. 

### Monthly Payout

#### Expansion Share 
- The percentage of Company Dollar that an FQLA pays out at any level.

#### Exponential Share
- The additional percentage of Company Dollar that an FQLA pays out if the agent accumulates the minimum number of FLQA to unlock that level. 

### Adjustment Bonus
Finance calculates the country-specific Adjustment Bonus for us and is applied to the production of level 1-3 downline agents.

### Pay Now
- Process for an agent to receive their current calculated RevShare immediately.
- The tile in My eXp > Earnings is toggled off a few days before the Monthly RevShare Payment Batch.

## RevShare Data Flow

![[Untitled-1.png]]

## RevShare Up/Down Lines

![[Untitled-2.png]]

![[CleanShot 2024-09-06 at 12.33.20@2x.png]]

test