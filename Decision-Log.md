## Project Scope
### Dev purposes only, no functionality, hardcoded
- ID
    - Reputation (only after everything works)
- Townsquare
    - Specifications of shared goals
- Product Management
    - Committee

### Functional Components
- Idea Incubator
    - Create Proposals (final)
- Consensus
    - Quadratic Voting
- DAO Treasury (optional)
    - Quadratic Funding of Proposals


---
## User Segements
Exisiting Community members:
- COCO Fachschaft (testing)
- Trinkgenossix (possibly)

Later implementations:
- New community building based on shared interests/ goals
- bottom-up product development
  1. community states interest in yet non-existing product
  2. DAO consens mechanism to define level of interest of the product
  3. Treasury is used to build a team of experts to build the product


---
## What's out of scope...
- Oversized Slices
- Marketplace
    - Team Matchmaking
    - Job/Tasks
- Quality Assurance
- Product Management
- Dispute resolution
- ID
    - Domain Expertise
    - Personality Traits


***


### Initial System Architecture

API

	- users
		- id
		- username
		- password
		- tokenAmount
	- proposals
		- id
		- title
		- description
		- predictedCost*
		- upvotes
		- downvotes
		- current hash
	- productManagers
		- userId
	- versionHistory
		- id
		- proposalId
		- hash
	- proposalFlags
		- id
		- proposalId
		- flagMessage
		- flagAuthor*
		

Arweave

- 	Data
  - JSON of proposal versions including hash
		
Ethereum

  - Smart Contracts
    - Quadratic Funding Algorithm
  - Data
    - Hashes of final proposals
  - Ethereum Sidechain
    - Smart Contracts
      - Quadratic Voting



***

### Initial Tech Stack

- Client
  - React
  - TailwindCSS
  - TypeScript
  - Drizzle (?)
- Server
  - Node
  - TypeScript
- Blockchain Data Storage
  - Arweave
  - Ethereum
- Smart Contracts
  - Solidity
- Dev Env
  - Ganache
  - Truffle
  - Metamask
  - Arweave TestNet 