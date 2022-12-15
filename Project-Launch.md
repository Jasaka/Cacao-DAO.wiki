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
~~~


***


# Scope (post Project)

## Abstract
A platform for a single DAO in which users can reach consensus via Quadratic Voting.
User have the ability to submit proposals and allocate votes towards existing ones by spending a fix amount of "Credits" that's allocated to each user each Voting Cycle.

A _Voting Cycle_ bundles multiple proposals together and has 2 active phases which periodically cycle based on user-defined inputs: 
1. _Collecting Proposals_: This phase is automatically triggered when a new proposal is submitted with the absence of an active cycle. It enables proposal submissions from authenticated users. This length of this phase is extended until a minimum threshold of proposal is reached.
2. _Active voting_: Proposal submissions are disabled and user are allowed to cast votes towards all proposals within the current cycle. 

Check our [FAQ](https://github.com/Jasaka/Cacao-DAO/wiki/FAQ-Quadratic-Voting) for further information on Quadratic Voting.

## Technical Setup
- Client/Server built with Next.js
- Dockerized:
  - Hardhat local development network
  - database with migrations
  - Arweave

For further details check the documentation on the Dev Environment.

***

# Next Steps
Optimise smart contract **fees**:
 - Bundle all votes casted by a user into a single transaction
 - Migrate Smart contract on a Sidechain or a Layer 2 solution

Enable login for multiple **teams**
- Allow multiple cycles to be run in parallel
 - Enables the bundling of proposals based on aspects like responsibility, domain, team, topic, etc.

**DAO 2.0**
 - Integrate a Fail-safe mode to defend against cyberattacks and prevent funds from leaking
 - Integrate a treasury to manage community funds
 - Create a modular DAO architecture
 - Allow users to create subdivision within the DAO with custom governance modules & management processes

Create an **Ecosystem** for DAOs
 - Allow users to create Blueprints for different use-cases for DAOs (+ integrate into a community marketplace=
 - Integrate Grant pools and crowdfund DAOs with Quadratic Funding
 - Integrate a marketplace for DAOs to find talent & contributors
 - Integrate collective sensemaking modules

**User Quantification**
 - KYC for regulatory compliance
 - Identity authentication: enable One-person-one-Vote & Sybil-resistance
 - Generate context-driven believability-weighted voting (Reputation, Domain-expertise, Loyalty)
 - Feedback Tool & self-assessment
 - Matchmaking: User -> User for team building & User -> DAO/Bounty/Job

**Misc**
- Further decentralisation of dApp