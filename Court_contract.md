This is an ERC-1155 contract (with some API extensions).

The standard ERC-1155 operations do in the usual way (that is simple money transfers without any fees or restrictions, except not allowing to transfer more tokens that the sender has).

There are the following objects:
* courts (each has a 256 bit ID)
  - regular courts
  - limit courts
* tokens (each has a 256 bit ID)
* intercourt tokens (each has a random-looking but deterministic 256 bit ID)
* wallets (regular or contract), each has a random address

A limit courts is a "special" court that is based on another (regular or limit) court but limits the amount of token transfers to other courts to certain values. As a limit court may be based on another limit court, there may be chains of several limit courts ultimately ending with a regular court. In such a chain the strictest limits apply.

Every token ID is a function _f(c, i)_ where _c_ is a token ID and _i_ is an intercourt token ID. This function is calculated by the formula `uint256(keccak256(abi.encodePacked(_court, _intercourtToken)))`.

Intercourt tokens is essentially a set of "the same" tokens but for different courts. Because for different courts the tokens are always different, an ERC-1155 token transfer can be made only for a token for a fixed court. To transfer from a token of one court to a token of another court, it is necessary to call our custom API function, providing an array of one or more courts through which the transfer is performed. This essentially performs a (free) 1 to 1 conversion from one token to another token (with the same intercourt token).

An intercourt transfer can be performed only when each court in the array "trusts" the next court in the array. The relationship of trust is a directed multigraph whose nodes are courts. Only a regular court can trust another court.

Each court has exactly one owner. An owner can mint (produce out of nowhere) an arbitrary amount of tokens (money) for any wallet. It is expected that court owners will usually be some voting machines, like Aragon DAOs.
