## [Local MSP](https://hyperledger-fabric.readthedocs.io/en/release-2.2/membership/membership.html?highlight=Local%20MSPs#local-msps)
- peer admins will not necessarily be channel admins, and vice versa
- This allows for authenticating member messages outside the context of a channel and to define the permissions over a particular node (who has the ability to install chaincode on a peer, for example)
- `init_required` is required in `approve`, `checkCommitReadiness` and `commit` action, but not in chaincode package install