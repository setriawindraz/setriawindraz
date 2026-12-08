### iset | smart contract security

independent smart contract security researcher based in batam, indonesia. 
focus on defi protocol testing, mathematical invariants, and smart contract edge cases via foundry.

> no noise. just proof of work.

#### core focus
- defi protocol testing (amms, lending markets, yield aggregators)
- mathematical invariants (stateful fuzzing with echidna, symbolic execution with halmos)
- smart contract edge cases (proxy storage collisions, signature replay, access control bypasses)

#### tech stack
![solidity](https://img.shields.io/badge/solidity-black?style=flat-square&logo=solidity&logoColor=white)
![foundry](https://img.shields.io/badge/foundry-orange?style=flat-square&logo=rust&logoColor=white)
![slither](https://img.shields.io/badge/slither-blueviolet?style=flat-square&logo=python&logoColor=white)
![halmos](https://img.shields.io/badge/halmos-blue?style=flat-square)
![echidna](https://img.shields.io/badge/echidna-red?style=flat-square)
![mythril](https://img.shields.io/badge/mythril-black?style=flat-square)

#### core workflow
```text
[1] recon & environment setup  ->  [2] terminal execution (foundry)
                                        |
[4] findings documentation     <-  [3] bug isolation (poc)
