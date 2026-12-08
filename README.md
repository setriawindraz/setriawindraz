### iset | smart contract security

independent smart contract security researcher based in batam, indonesia. 
focus on defi protocol testing, mathematical invariants, and smart contract edge cases via foundry.

> no noise. just proof of work.

#### core focus
- defi protocol testing (amms, lending markets, yield aggregators)
- mathematical invariants (stateful fuzzing with echidna, symbolic execution with halmos)
- smart contract edge cases (proxy storage collisions, signature replay, access control bypasses)

#### tech stack
`solidity` `foundry` `slither` `halmos` `echidna` `mythril`

#### core workflow
```text
[1] recon & environment setup  ->  [2] terminal execution (foundry)
                                        |
[4] findings documentation     <-  [3] bug isolation (poc)
