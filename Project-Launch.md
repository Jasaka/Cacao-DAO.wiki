# Scope

## Already accomplished during Project Make 2
- Tried out Ganache as Ethereum testchain
- Added support for Arweave and tried out saving into a blockweave
- Added a client leveraging TypeScript, React and Tailwind
- Added a server leveraging PostgreSQL, Express, Node, Arweave
- Basic DB for proposals, votes, proposal versioning, flags, user authentication
- Basic API for proposals, flags, user authentication
- Basic Frontend for proposals, proposal creation and voting as well as stubs for profile, funding and funded project overview

## Scope for Project Launch

### Technical Setup
- Port the Client/Server architecture to Next.js
- Dockerized 
  - ethereum Testchain
  - database with migrations
  - Arweave Testchain if necessary (or 10€ in Arweave)

### Platform for one fictual dOrg

Funnel Main Page (if signed out)
- Sign in via existing Wallet / Help setting up a wallet, then sign in
- User Management (API, token, personhood)
- user profile settings*

Proposal
- saved on arweave, way to view arweave proposals
- versioning*
- flagging*
  - Flag review*
	
Voting
- start voting round 
  - Time-bound (fixed-length) & phased
- wire smart contract
- end voting (time/percentage of users)
	
Funding
- start funding*
- wire funding smart contract*

Documentation
- End User
- Developer
- Click-Dummy of FULL workflow*

Define USP

~~~
* scope extra, might not be reached