# Bond Tokenization Daml Reference Implementation

A minimal Daml reference model for tokenizing a fixed income instrument (e.g. a treasury bond) on Canton. It shows a full lifecycle issuance, KYC onboarding, transfer, coupon payments, maturity redemption, and regulator visible audit events using idiomatic Daml patterns (propose-accept, contract locking, split/merge)that are common building blocks across most tokenized asset use cases on Canton.

## Lifecycle diagram

<img width="766" height="650" alt="image" src="https://github.com/user-attachments/assets/c0334c7c-cb10-425d-9bf5-e06ab49ded6b" />


## Repository structure

```
daml/TreasuryBond/
  Types.daml        # BondTerms, AuditKind — shared data types
  Compliance.daml    # KycApproval, AuditEvent
  Core.daml          # BondInstrument, IssuanceProposal, Holding,
```

## Key design patterns used

- **Propose accept**: `IssuanceProposal` and `TransferInstruction` separate the issuer's intent from the counterparty's consent, so no one party can unilaterally create obligations on another.

- **KYC onboarding**: both acceptance choices  require fetching `KycApproval` contract matching the issuer and the accepting party before a `Holding` is minted or transferred.

- **Locking**: `Holding_Lock` / `Holding_Unlock` let a holding be reserved (e.g. for a pending settlement) without transferring ownership `locker` must equal `owner` before transfer or redemption is allowed.

- **Split / merge**: `Holding_Split` and `Holding_Merge` let owners manage face value denominations without going through the issuer.

- **Regulator visibility**: the `regulator` party is an observer on every template, and every state change writes an `AuditEvent`, giving a regulator read access to the full lifecycle without granting them any control rights.
