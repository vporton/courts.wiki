# Attack vectors

* bugs in the core contract (need to be security reviewed)
* bugs in the Aragon wrapper (voting contract) or in Aragon itself, we can only rely on Aragon programmers
* bugs in MetaMask or similar browser extensions, we can only rely on their developers
* voting proposals with wrong recipients or enormously big sums
* In the previous versions of the core contract, there was a vulnerability of “limit courts” that a hacker could transfer money back and forth (if there is a circular trust between courts) multiple times to exceed the limit of limit courts and so block them from normal functioning. Limit court functionality was removed.

# High level architectural overview of the solution

The solution consists of:

* The core contract RewardCourts.sol– accomplishes actual money transfers and administrativia (specifying which court trusts which, for example).
* The wrapper contract CourtWrapper.sol – accomplishes voting and other UI tasks
* The React JS app interacting with CourtWrapper.sol

System requirements consist of access to an Aragon server (provided to anybody connected to Internet) and a browser with MetaMask or similar software. It requires a future version of Aragon, as there was a certain bug in @aragon/api 2.0.0-beta.9.

Automated contract testing is included.

# Users flow

First someone creates a court specifying a token, an initial list of voters.

Then it is necessary to vote on specifying certain core contracts addresses.

After this it is possible to vote for sending money and for administrative tasks such as giving human readable names to courts and tokens.