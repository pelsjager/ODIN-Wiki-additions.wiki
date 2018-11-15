# Masternode Proposals: How to submit a proposal to the ODIN Blockchain through the GUI console

### Important notes
1. The network requires time to finalize the budgets. As such, any proposal must be submitted at least 48 hours before the next superblock. To ensure you are compliant with the time restrictions, simply calculate the amount of time left.
> Find the next superblock by entering  `mnbudget nextblock` or `getnextsuperblock` into the console. Deduct 2880 (which roughly corresponds to 48 hours) from the next superblock, and check if the current block height is below that. If it is, you are well on time to submit.

2. Make sure the wallet you are utilizing has 50 ODIN, as well as small transaction fee amount in it. Preferably, these should all be in one single address.

3. There is no roll-over for coins. The budget consists off of the amount that is set aside as per the wiki

4. You can vote on a proposal from the time it is submitted, up until the budget finalization window (which is two days before the next superblock). To get the exact block number where proposals are finalized, find the next superblock and deduct 2880 blocks from that block height

5. In order for a proposal to be considered valid and accept votes, it must be submitted to the system at least 24 hours (or 1440 blocks)

6. Therefore, proposals must be forwarded at least three days before the next superblock (or 4320 blocks before the superblock)

We’ll start from the beginning, and end up with breaking down the proposal as it is shown when entering `getbudgetinfo` into the console.

# Preparing your Proposal
1: Preparing your proposal
Go to the console and enter

`preparebudget`

This will give you a short breakdown in the console already. We will break down the individual elements required here.

Arguments:

`1. proposal-name`
> (string, required) Desired proposal name (20 character limit)

`2. url` > 
> (string, required) URL of proposal details (64 character limit)

`3. payment-count`
> (numeric, required) Total number of monthly payments

`4. block-start`
> (numeric, required) Starting super block height

`5. odin-address`
> (string, required) ODIN address to send payments to

`6. monthly-payment`
> (numeric, required) Monthly payment amount

Result:
`xxxx`
> (string) proposal fee hash (if successful) or error message (if failed)

### Explanation on Variables

`Proposal-name`
> Each proposal must have a name, which is limited to 20 characters. This provides an easy identifier later on and helps in finding the correct proposal.

`Url`
> Each proposal must be written down somewhere, explaining:
> - What the goal is
> - How the goal will be achieved
> - Why the funds are required in achieving this goal

> Note: The urls have a 64 character limit. If this poses a problem in submitting the proposal, please send @Pelsjager a message to get your URL shrunk through odin.ly

`Payment-count`
> This is the number of payments you wish to receive. These payments will be created to your address each month, for the entire duration of your proposal.
Let’s say, for example, you would like to receive a total of 12,000 ODIN over 3 months. This number would then simple be 3.

`Block-Start`
> This is the block at which the proposal will start paying out. This should be a Superblock. To find the height of the next Superblock, enter `mnbudget nextblock` or `getnextsuperblock` into the console. This will give you the exact number.
Each block lasts roughly one minute, so it’s easy to get a good estimate of when the next superblock happens. Simply subtract the current block height from the next superblock, and you have the amount in minutes.

`Odin-Address`
> This will be the account where the payment goes to. It is best to have this as a standalone wallet, with a single address. It should have a small amount of ODIN; enough to cover the fees.

`Monthly-Payment`
> This is the amount of ODIN you will receive for each month the proposal lasts.
Let’s say, for example, you would like to receive a total of 12,000 ODIN over 3 months. This number would then be 12,000/3=4000.

The example shown in the console shows the following:

`preparebudget "test-proposal" "https://www.reddit.com/r/OdinBlockchain/" 2 820800 "o9oc6C3dttUbv8zd7zGNq1qKBGf4ZQ1XEE" 500`

So, here we have:
```
1. name (test-proposal)
2. the proposal url (Reddit link)
3. monthly payment (2)
4. start block
> (note: Our superblocks take place in increments of 43200, so the next one will be at 86400 at the time of writing. Here it is visualized as 820800)
5. the address
6. the amount (500)
```

Once this preparation is successful, you will receive a proposal fee hash. This will be required in the next step.

# Submitting your proposal
Now that we have prepared our masternode proposal, we have received a proposal fee hash. We will need this in the next step.

You can see the following information in the console if you type `submitbudget`:

`submitbudget "proposal-name" "url" payment-count block-start "odin-address" monthly-payment "fee-tx"`

# Submiting Your Proposal to the Network

Arguments:

`1. proposal-name`
> (string, required) Desired proposal name (20 character limit)

`2. url` > 
> (string, required) URL of proposal details (64 character limit)

`3. payment-count`
> (numeric, required) Total number of monthly payments

`4. block-start`
> (numeric, required) Starting super block height

`5. odin-address`
> (string, required) ODIN address to send payments to

`6. monthly-payment`
> (numeric, required) Monthly payment amount

`7. fee-tx`
> (string, required) Transaction hash from preparebudget command

Result:
`xxxx`
> (string) proposal hash (if successful) or error message (if failed)

This is an exact copy of the prepare section, but with one addition! You will note point #7: the `fee-tx`. This is the proposal fee hash we received after preparing this proposal.

So, utilizing the previous example, our actual proposal will look like this:

`preparebudget "test-proposal" "https://www.reddit.com/r/OdinBlockchain/" 2 820800 "o9oc6C3dttUbv8zd7zGNq1qKBGf4ZQ1XEE" 500 “b426abf5683307c67c64ab300f521ac5267934c848c953d46103de0d974aacb8”`

This is the same as the previous, except for the addition of the proposal fee hash.
So, here we have again: 

```
1. name (test-proposal)
2. the proposal url (Reddit link)
3. monthly payment (2)
4. start block
> (note: Our superblocks take place in increments of 43200, so the next one will be at 86400 at the time of writing. Here it is visualized as 820800)
5. the address
6. the amount (500)
7. Fee-tx: The transaction fee received after preparing the proposal, visualized as “b426abf5683307c67c64ab300f521ac5267934c848c953d46103de0d974aacb8”
```

# Preparing the Receiving Wallet
Now that we have created the proposal and submitted it to the network, it’s time to prepare the wallet that is to receive the payments once the proposals pass. If the wallet is not prepared, the network will not know where the coins need to go. In this event, the coins will never be minted, as there is no proper destination for them to go to.

In the ODIN install folder is a file called `odin.conf`.

This file needs to be opened with a text editor, and the following text must be entered:
`budgetvotemode=suggest`

The next step is to unlock the wallet. This will allow the wallet to take the budget transaction finalization fee. Once this has happened, the masternodes automatically vote on the finalized budget.

The finalized budget can be viewed in the console through the following command:
`mnfinalbudget show`

If all went well, you should see your proposal as finalized as well as how many votes you received.

# Summary

All the steps in quick succession to create a proposal:
```
1. Create a wallet with 51 ODIN in a single address
2. preparebudget "proposal-name" "url" payment-count block-start "odin-address" monthly-payment
3. submitbudget "proposal-name" "url" payment-count block-start "odin-address" monthly-payment "fee-tx" ← the fee-tx is the result from the preparebudget command
4. Add like “budgetvotemode=suggest” to odin.cfg
```

Confirm successful submission through

`mnfinalbudgetshow`

in the console