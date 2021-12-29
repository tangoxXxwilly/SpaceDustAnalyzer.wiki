ABI's: What are they and how they will be used in Space!

ABI stand for **A**pplication **B**inary **I**nterface. 
A smart contract is stored as bytecode (binary data) into the blockchain under a specific address known as a contract address.
**The ABI is needed to access the byte code.**
The ABI defines which function you can invoke as well as get a guarantee that the function will return data in the format  you are expecting.

If a web application wants to interact with a smart contract on the blockchain, it needs:
* The Contract Address
* The ABI

More info: https://docs.soliditylang.org/en/develop/abi-spec.html

Tools that may help in the building process:
* https://trufflesuite.com/docs/index.html


Web3 instance Creates > Contract instance that interacts with > Smart Contract



"Call a Smart Contract Function(read data from Blockchain"

`const result = await contract.methods.getData().call()
 console.log(result);`