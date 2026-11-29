<p align="center"><img src="https://agoracash.xyz/agora-logo-transparent.png" alt="Agora" width="112"></p>

# Agora

Launch on Elysium. Share creator fees with the people behind the work.

[Website](https://agoracash.xyz) · [X](https://x.com/agoracashxyz) · [Launch guide](https://agoracash.xyz/#docs)

Agora connects Montra launches to creator-fee recipients identified by their X or GitHub accounts. A recipient does not need to be the launcher or already have an Agora account.

## Project status

The website is available. The fee-vault contracts and account-verification flow are implemented and have passed isolated tests. Production contract deployment and a complete live launch-and-claim verification remain pending. This repository describes the implemented design; it is not a claim that live payouts are enabled or that the contracts have been independently audited.

## How a launch works

1. The launcher uploads the coin image and enters its name, ticker and description.
2. They select X or GitHub recipients. Agora resolves each account to its permanent provider ID and displays the allocation for review.
3. The connected wallet approves creation of a dedicated Agora vault and then the Montra launch.
4. Montra's creator-fee recipient is that vault. Agora checks the confirmed launch, token metadata and vault configuration before listing the coin as live.

The two transactions are separate. A wallet rejection or network interruption can leave a vault created without a coin launch; that is not a successful launch. Confirmation recovery checks the reserved token and actual chain events rather than trusting a name or browser success message.

## Fixed allocations

| Destination | Share of the creator-fee allocation |
| --- | ---: |
| Assigned recipients, combined | 80% |
| Agora platform | 20% |

These percentages apply to the creator-fee allocation, not the entire trading volume. Montra's selected fee tier determines the underlying trading fees. Up to eight recipients may share the 80%; their combined allocation must equal 80%.

Each vault fixes its token, Montra factory, hook, recipient identities, shares, identity attestor and platform destination at deployment. It has no owner withdrawal or function to edit those allocations.

## Account verification and claiming

A username is a display label; it is not proof of account ownership. Agora stores an identity derived from the provider and its permanent numeric account ID. The launcher assigns fees to that identity. When the recipient signs in with X or GitHub, Agora verifies the returned ID and finds its allocations.

Recipients connect a destination wallet and sign a single-use challenge. Agora then prepares a short-lived claim authorization bound to that identity, wallet, vault, chain and nonce. The wallet submits the claim. The contract verifies the authorization, records the payout and transfers the available HYPE to the authorized destination.

Changing a display name does not transfer an allocation. Reusing a paid claim authorization fails because its nonce has already been consumed.

## Fees awaiting collection

Creator fees may first accumulate in Montra's hook. The vault's collection function pulls the relevant pool's fees into the vault. A recipient claim can collect and pay in the same transaction. The platform allocation is separately accounted for and can only be paid to its fixed destination.

Available recipient fees are calculated as:

```
(total received by the vault × recipient share) − already claimed
```

Amounts use integer arithmetic. Small rounding dust may remain. The website distinguishes indexed balances from confirmed payment receipts; an estimate or pending transaction is not a completed payout.

## Contracts and trust

- **AgoraVaultFactory** creates a deterministic vault for a launcher and launch plan.
- **AgoraVault** holds the fixed allocation and verifies destination-bound claim authorizations.
- **Montra** creates the token and pool and accounts for the creator fees.
- **Agora's identity service** verifies the social login and signs claim authorizations.

The social-identity service is a trust dependency. A blockchain cannot itself determine who owns an X or GitHub account. A compromised attestor could authorize a recipient allocation to the wrong wallet, although it cannot change the fixed shares or platform destination. The current design has no attestor rotation mechanism.

Provider outages, compromised social accounts, insufficient gas, RPC limits and chain delays can prevent or delay claims. Never share a wallet seed phrase, private key, provider password or verification code with Agora support.

## Elysium transactions

Elysium transactions can be posted through its inbox on HyperEVM. Agora's optional transaction relay accepts only supported launch and claim transactions, stores signed submissions before broadcasting, and retries the same signed bytes after uncertainty. It uses bounded queues and explicit posting budgets. A relay does not remove gas costs or guarantee instant chain confirmation.

A separate vault is derived for each launch; there is no finite reserve of pre-generated treasury wallets to exhaust. Actual creation still requires a successful on-chain transaction.

## Public data

Coin pages are designed to show the contract address, assigned account tags, market data, creator-fee balances and payment receipts. Lightweight line charts are loaded on coin pages rather than loading full charts for every listing. Cached figures include update times and must not be treated as real-time guarantees.

## Official links

- Website: https://agoracash.xyz
- X: https://x.com/agoracashxyz
- Montra documentation: https://montramarkets.xyz/docs

Contract addresses will be published only after deployment and verification. This repository does not contain server credentials, OAuth secrets, signing keys or user data.
