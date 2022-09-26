## Project Make 2 Scope
### Dev purposes only, no functionality, hardcoded
- ~~ID~~
    - ~~Reputation (only after everything works)~~
- ~~Townsquare~~
    - ~~Specifications of shared goals~~
- ~~Product Management~~
    - ~~Committee~~

### Functional Components
- Idea Incubator
    - Create Proposals (final)
- Consensus
    - Quadratic Voting
- ~~DAO Treasury (optional)~~
    - ~~Quadratic Funding of Proposals~~


---
## User Segements
Exisiting Community members:
- ~~COCO Fachschaft (testing)~~
- Trinkgenossix (possibly)

> During development, we realized that coco's community structure differs from the core target group of ours: crowdfunded & decentralized governed structures. Judicial legislation and university rules turned out to be unsuitable to serve as testing grounds. 

We had to make large design and technical trade-offs while trying to tailor to this target group. Mainly for scalability and accessibility. User Authentication without wallets. This would have meant that the treasury has to be centralized behind an API. A maximalist approach to minimizing on-boarding effort from the user sides started accumulating technical debt quickly. So we dropped this approach and moved on with searching for early-adopters for a better penetrate this newly emerging field of DeGov.


Due to pragmatic reasons, we decided to refactor the user authentication of the API so we don't commit to our errors for too long. This is why we'll deprecate the API routes in the upcoming iterations and utilize web3's native client-side authentication methods with the [Metamask wallet](https://metamask.io/). This sets the first step to moving towards proper tustlessness in a controlled way.


Later implementations:
- New community building based on shared interests/ goals
- bottom-up product development
  1. community states interest in yet non-existing product
  2. DAO consensus-mechanism to define level of interest of the product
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

- ~~users~~
	- ~~id~~
	- ~~username~~
	- ~~password~~
	- ~~tokenAmount~~
- proposals
	- id
	- title
	- description
	- predictedCost*
	- upvotes
	- downvotes
	- current hash
- ~~productManagers~~
	- ~~userId~~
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

> Coming in the next iteration

- 	Data
  - ~JSON of proposal versions including hash
		
Ethereum

  - Smart Contracts
    - ~~Quadratic Funding Algorithm~~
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
  - ~~Drizzle (?)~~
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