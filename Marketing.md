# Marketing Material
## Pitchdeck
You can find the current [Pitchdeck here](https://pitch.com/public/dcb88274-57b4-443c-bb08-1dfc415512c5/6a440cc2-0089-469c-894f-e069742cd908).

## Identity & Logos
### CacaoDAO
CacaoDAO will be the easiest and most satisfying way to get involved. 

Anyone anywhere is a stakeholder and co-designs the change of how public goods are coordinated. 

One place, transparent, inclusive, trustless, and dynamic – the protocol for the people by the people.

Currently CacaoDAO are the people building the vision.

### dOrg
dOrg is a platform that enables any distributed organization in collecting user or member proposals and reaching consensus. 

<img src="https://raw.githubusercontent.com/Jasaka/Cacao-DAO/b1aaec96b88f90faacaba44523c729d2c1cc97ef/next/public/img/logo.svg" alt="dOrg Logo" width="100">

The current platform Logo for dOrg

## Demo Instructions

Start the demo either by using our [Pitchdeck](https://pitch.com/public/dcb88274-57b4-443c-bb08-1dfc415512c5/6a440cc2-0089-469c-894f-e069742cd908) or not if the audience knows what to expect.

### For technical audience

> Add these steps if you want to demo a whole set-up process from deployment to usage
> - For this demo you will need an Alchemy API key, An Ethereum Wallet on any Net you want to deploy to, and an Arweave Wallet, optimally a Railway.app account
> - Prefill the hardhat .env variables

1. Start with an opened terminal in the `hardhat` directory. Deploy the contract.
2. Explain how we can use the returned adress to connect to our contract.
3. Switch context into the root directory `README` and click on the one click deployment button. Mention how extensive our documentation is.
4. Fill in all relevant variables for the deployment, go over env variables. Make note of the displayed project name for use in opening the platform later.
5. Once deployment has started, move to the cloned, linked github repository and add the Cronjob secrets. This can be done while the buildprocess for deployment runs.
6. Go to the railway domain and show the working platform. Generally the link is `https://<project-name>-production.up.railway.app/`.

### For non-technical audience

> This is the usage demo.
> - For this demo you will need a working deployment of the dOrg Platform (optionally with demo data). You will also need a MetaMask Account, optimally one that wasn't signed in yet, and/or one that has admin access.
> - Optional: you can can use the AppSettings beforehand to customize the platform to the audiences CI.

1. Start by opening the dOrg Platform.
2. Show off the marketing funnel, explain about customization features for the frontend.
3. Show off the FAQ, mention how it is also preconfigured to adapt via the `AppSettings`.
4. Click on the sign up or login link.
5. Sign up using MetaMask. Note to the audience how easy connecting feels.
6. You will be sent to the townsquare. Explain about different parts of the page:
   - Your Flags: If a proposal you submitted was flagged, you will be shown the corresponding flag
   - Your Proposals: All proposals you submitted in the current cycle
   - Past Cycles: All proposals you have ever submitted with vote results
7. As you have a new account you can show how to create a new proposal via the empty state button. Create a new proposal by clicking on the big plus.
8. Fill in your dummy proposal Data, eg: Title: "Create automatic, interactive demo", Description: "It would be great to have an interactive, automatic demo, let's create one!", Estimated Cost: 2000
9. Click submit. Explain how the proposal now gets versioned, saved on arweave and the current version is saved in our db for easy retrieval.
10. You will be sent to the proposals overview, show how the proposals are displayed. Talk about how, if there wouldn't be a proposal, we'd have the same button as on the dashboard to add one.
11. Explain and show how editing works only for the creator of a proposal. Demonstrate by editing the just created proposal, switching the words "automatic" and "interactive" either in the title or in the description.
12. Click on the proposal, show how in the details now 2 versions are displayed.
13. Finalize your proposal. Explain how it now gets sent to the smart contract. (If your audience is technical you can show the contract call in Alchemy)
13. Show how flagging a proposal works, by either flagging the just created proposal or one from the demo data.
14. Click on the flagged proposal and demonstrate how flags are displayed.
15. Log in with an admin account (if you aren't already) and move to the admin panel and start the voting phase. Talk about the admin panel options.
16. Show that proposals can not be proposed anymore (Proposals Overview), now that voting has started, then move to the voting page.
17. Explain how quadratic voting works. Show by moving the slider for a proposal.
18. Show how clicking on proposals gives more information
19. Vote and submit your votes.
20. Show how you can still change your votes while voting phase is active.
21. Move to the admin panel and end the voting phase. Explain how proposals now get their votes tallied.
22. Show how Voting and proposal submission are currently restricted. The Decisions Tab now shows that votes are being tallied.
23. After the votes are tallied, the frontend will refresh with new Data. Wait for it and explain how now, the organization can act on the votes by their users. Also tease the audience with how we will be adding automatic actions to be added to decisions in the future. Explain how past cycle results are also displayed here.
24. Move to the Admin Panel and start a new Cycle. Talk about how any action you just did is normally completed by an hourly cronjob, based on the contract parameters on the initial deployment.
25. Invite the audience to try out the platform themselves while you answer any questions they still have. Change cycle states as they ask for it.