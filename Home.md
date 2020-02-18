Reward Courts is an Ethereum blockchain ("crypto") project allowing anybody to create a "court" that could reward anybody other (or himself) with an arbitrary amount of crypto.

The purpose of the project is to reduce world monetary injustice in its various kinds: The courts a intended to give money to someone who has less money than he should.

Users of crypto choose currencies of which of courts they use, so courts making bad decisions would be demoted and making good decisions would become influential.

[Read more about the idea and some of its applications.](https://crypto4ngo.org/blog/2019/10/a-really-brilliant-idea-make-a-system-of-democratic-crypto-courts/)

It is expected that successful courts follow some principles ("laws"). Which laws the courts should follow? Victor Porton thinks we should not try to limit the choice of laws for different courts (because we can't anyway and it's better not to resist irresistible), but to from the beginning of the project create several different courts that judge based on different laws:

* give money accordingly to supposed importance of their future use
* give money accordingly how much a certain person or organization already accomplished
* give money accordingly on the degree of injustice to a certain person or organization in the past
  * either give money accordingly to the absolute harm: if one beats a beggar and a billionaire they receive the same compensation
  * either give more compensation to the same kind of harm to richer persons to preserve the relative quantity of the harm
* give money in such a way to spread them equally between different recepients

Also, we should create alternative courts or alternative tokens that would give money either to the leader personally or to his organization if he or she leads an organization

Some particular projects:

* [Reward of open source products and ideas](Open_source)
* Give crypto for everybody in the world
* [Money to poor countries](Money_to_poor_countries)
* Anti-war funds
* Money to advertise/SEO good sites/pages, support journalism (in a wide sense), PRs
* Money to school/colleges, especially nonprofit ones, and to students
* Disaster recovery funds
* [Reward for donations](Donations_reward)
* [Victims](Victims)
* Rewarding actions protecting the environment (such as against climate change)

Work already done and to be done:

* The main Ethereum smart contract (ERC-1155) was already created. It needs some improvements: better variable names, more documentation comments, and testing.
* We need an Ethereum smart contract (that would call the above mentioned contract) for voting. It can be done using Aragon.
* We need dApp around that voting contract to allow to use it easily.
* Finally we need to advertise the project.

# TODO #

We should update this specification.

See `FIXME` and `TODO` comments in [the contract source](https://github.com/vporton/courts/blob/7b629fc218e35dbaf0837b01eb06451143213113/contracts/RewardCourts.sol).

# References #

* [Discussion of the project at Aragon](https://forum.aragon.org/t/funding-proposal-reward-courts/1438)
* [Courts contract specification](Court_contract)