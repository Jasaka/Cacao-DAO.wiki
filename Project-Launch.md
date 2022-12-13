# Scope (Pre-Project)

## Already accomplished during Project Make 2
- Tried out Ganache as Ethereum testenv provider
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

Landing Page
- Funnel Main Page (if signed out)
  - Sign Up (Using a Wallet / Help setting up a wallet)
  - Sign In (via existing Wallet)
  - Interesting/Current projects
- Town Square (if signed in)
  - Current Votings in session
  - Current Proposals
  - Recent Flags for personal proposals

User
- User Auth Management
  - Auth for Client
  - Proof of Personhood*
  - API/Wallet interface
- User profile settings*
  - Profile Picture
  - Bio
  - Display Name
  - Deletion


Proposal
- saved on arweave including a way to access the arweave proposal
- editing of proposals
  - versioning of proposals on edit
- flagging of proposals
  - flag review*
    - users can vote-out proposals which are flagged if a sufficient amount of users agree
	
Voting
- a way to start voting rounds 
  - Time-bound (fixed-length) & phased
- smart contract to handle trustless voting
- a way to end voting
  - time/percentage of users

Funding*
- start funding round
- smart contract for funding

### Documentation
- For End User (in App)
- For Developer (Docs)
- Defined USP
- Click-Dummy of FULL workflow including fully out of scope future options*
~~~
* = scope extra, might not be reached