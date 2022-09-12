> If you got stuck setting up a local development environment then this small guide is here for the rescue!

# Getting Started

Since gas fees on ethereum can pile up pretty quickly, locally-run development networks like [ganache](https://trufflesuite.com/ganache/) can be a more prototyping friendly way to locally compile and test smart contracts before deploying them for staging to testnets and eventually a release to the Mainnet.

## Setting up Ganache
[Quick-start Documentation](https://trufflesuite.com/docs/ganache/quickstart/)

1. Install and download `ganache` 
2. Create a new workspace
3. Link this projects `truffle-config.js` file.
4. Save Workspace

> With this current project setup ganache's standard settings and the `truffle-config.js` file should be linked out of the box. If the connection doesn't work, check for the Hostname and Port number of you ganache instance and adapt the `development` network in `truffle-config.js` accordingly.

