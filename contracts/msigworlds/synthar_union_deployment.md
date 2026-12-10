# Synthar union — manual deployment steps

Turning `synthar.dac` into a union DAC whose MSIGs need **4 of the 6 union DAOs**, each of which
needs **3 of its 5 custodians**.

Everything here is a manual, one-off change to WAX mainnet. The contract change that accompanies it
is in `msigworlds.cpp` / `msigworlds.hpp` and is covered by the `union dac` context in
`msigworlds.test.ts`.

## 0. Status

Checked against WAX mainnet on 2026-12-09 (read-only table and account queries), on branch
`feat/synthar-union-msig` (PR 178). Update as steps land, and re-check on chain before each one.

**Steps 3 and 4 landed before step 2, out of the order below.** The union is still inert, so
nothing is exposed by that: the deployed contract validates a `synthar` proposer against
`token.worlds` members in scope `synthar`, and that table and `memberterms` are both empty (on
mainnet only `token.worlds` itself can create member terms). Nothing can be proposed for `synthar`
until the new contract is deployed.

**Step 2 is next.** The deployed `msig.worlds` binary (code hash
`9252b11713132c37d4430236f13f418e4f3c98cb9d5ed3d8a934e4890ed2e070`) predates this branch. The
update applies to every dac on `msig.worlds`, not just the union, and does not depend on the rest
of this runbook, so it can be deployed on its own.

### Pre-flight (section 3)

- [ ] 1 — no pending proposal relies on the planet-based `synthar.dac@active`. Moot now that step 1
  has landed; not verified on chain.
- [ ] 2 — the move to the union DAOs is agreed governance. Off chain; not verifiable here.
- [x] 3 — all six `*.unn.dac@high` are threshold 3 over 5 seated custodians plus
  `msig.worlds@active` at weight 3.
- [x] 4 — `SYNTHAR` is registered to `synthar` (step 4), so it can no longer clash.

### Steps

- [x] **Step 1 — `synthar.dac@active`.** Threshold 4 over the six `*.unn.dac@high` at weight 1,
  plus `msig.worlds@active` at weight 4. Owner is `federation@devteam`. Matches section 4 exactly.
- [ ] **Step 2 — deploy `msigworlds`.** Not done: the deployed wasm contains none of the union error
  strings. Deploy the **current** branch binary and confirm with the `strings` check in section 5.
- [x] **Step 3, scope 1 — `synthar`.** Blocks `eosio::updateauth`, `eosio::linkauth`,
  `dao.worlds::votecust`.
- [x] **Step 3, scope 2 — the six union DAOs.** Each blocks the same three actions. The agreement of
  those six DAOs that section 6 asks for is off chain and not verified here.
- [x] **Step 4 — register `synthar`.** In `index.worlds` with owner `synthar.dac`, accounts
  `MSIGOWNED`=`synthar.dac` only, no `CUSTODIAN`, `dac_state` 0. No proposals in the `synthar`
  scope yet.

### `testa` exercise (section 10)

- [x] `testa` custodians and `testadacdacc@high` match section 10 (3 of 5 plus `msig.worlds@active`
  at weight 3).
- [x] Setup 2 — `landboosting@active` set: threshold 1 over `testadacdacc@high` plus
  `msig.worlds@active`. Differs from section 10 in two ways: the existing key was **not** kept (the
  account stays recoverable through its `owner` key), and the member is `@high` rather than
  `@active`, which is the safer of the two.
- [ ] Setup 1 — contract deployed (step 2).
- [ ] Setup 3 — `testaunn` registered. Not in `index.worlds`; its blocklist is empty.
- [ ] Exercises 1–6 and 8. Need step 2 and setup 3.

### Verification (section 8)

- [x] 1 — directory entry exists with no custodian account.
- [x] 2 — `synthar.dac@active` is as intended.
- [ ] 3–6 — proposer, approver, threshold and a first dry-run spend. Need step 2.

### Follow-up — remove the `ref.worlds` permissions

- [ ] **Remove `ref.worlds@eosio.code` from each DAO's `@active`** once `msig.worlds` and
  `ref.worlds` are deployed from this branch. The entry existed so the referendum contract could act
  for the DAO through msigworlds (semi-binding referenda, and `eosio.code` approvals). Both are gone,
  so it grants nothing that is used and can be
  removed.
  - Known to be present in all six `*.unn.dac@active` (threshold 1 over
    `{<x>.unn.dac@high, prop.worlds@eosio.code, ref.worlds@eosio.code}`). Check the planet DACs'
    `@active` and the treasury and other directory accounts too, rather than assuming only these six.
  - `dao.worlds` rebuilds only `@high`, `@med`, `@low` and `@one`
    (`daccustodian::add_auth_to_account`), never `@active`, so a removal sticks and nothing re-adds it.
  - Each is an `updateauth` on the DAO's own account. **It cannot go through `msig.worlds`:** step 3
    blocks `eosio::updateauth` in all six union DAO scopes (and the planet DACs block it too), so
    their custodians cannot propose it there. It needs the account's `owner` authority, or a
    `eosio.msig` proposal against `@active`. For the union DAOs that is their governance, not
    ours — agree it with them.
  - Rebuild the authority without the entry; keep `<x>.unn.dac@high` and keep accounts sorted.
  - Not in scope here: `prop.worlds@eosio.code`, which sits beside it. Confirm what `dacproposals`
    still needs before touching it.

### Note on signer concentration

The six union DAOs' custodian lists overlap heavily. As of this check, `5thba.wam`,
`1zcq4.c.wam` and `fgaqa.c.wam` are each custodians of `kavianunn`, `naronunn`, `neriunn` and
`velesunn`, so those three accounts alone meet 3 of 5 in four DAOs and satisfy the 4 of 6 on
`synthar.dac`. The permission reads as roughly twelve independent signers; on the current
elections it is three.

**Accepted (2026-12-09).** This is an election outcome, not a contract issue: the same players
are expected to serve across the union DAOs, and the union is not meant to require distinct
signers per DAO. No contract or permission change will be made for it. The overlap changes every
period.

### Contract changes made in review of PR 178 (affect the steps below)

These contract changes landed after the first draft of this runbook. They alter what the steps
guarantee:

- **`msigworlds` accepts no `eosio.code` approval from any contract, for any DAO**
  (`ERR::INVALID_APPROVER`). Its own `eosio.code`, `ref.worlds`, `prop.worlds` — none can record an
  approval, whether sent directly or as an inline action from an executing proposal. Every approval
  must be a custodian signing with `require_auth`. This replaces two earlier, narrower rules (the
  contract's own `eosio.code`, and any `eosio.code` on a union proposal).
- **`ref.worlds` is detached from `msig.worlds`.** The referendum contract no longer proposes into
  msigworlds: semi-binding referenda are refused (`ERR::TYPE_NOT_SUPPORTED`) and `proposeMsig` is
  gone. On the msigworlds side the DAO's `REFERENDUM` account has lost its exemptions from the
  member and custodian checks on `propose` and `approve`. Never used on chain. **This is a
  `ref.worlds` deploy as well as a `msig.worlds` one** — deploy `ref.worlds` alongside, or a
  passing semi-binding referendum's `exec` would fail when its inline `propose` is refused.
- **A union proposer and approver must be a custodian of one of the union's member dacs**
  (`assertValidUnionCustodian`, `ERR::MUST_BE_UNION_CUSTODIAN`), the same rule as an ordinary dac,
  where only custodians may propose or approve. Previously any account could record an approval on
  a union proposal, and any registered member of a member dac could propose. The missing
  `CUSTODIAN` account in step 4 is still required, but it no longer means "anyone may approve".
- Keep the `@high` choice in step 1 regardless — it does not depend on the
  contract version deployed — and never rebuild `synthar.dac@active` over the members' `@active`.
- **Blocked actions are checked against the proposal's own scope only** — member dacs' blocklists
  are **no longer consulted** for a union proposal. This makes step 3 scope 1 (blocking on
  `synthar` itself) the *sole* protection, not a redundant one, and removes the automatic coverage
  that blocking the six member DAOs used to give `synthar`. Rewritten in step 3.
- **Every DAO's proposals may only act as that DAO's `MSIGOWNED` account**
  (`ERR::INVALID_AUTHORIZER`, checked at both `propose` and `exec`; a DAO with no `MSIGOWNED`
  registered gets `ERR::NO_MSIGOWNED_ACCOUNT`). This applies to every DAO on `msig.worlds`, not
  only the union. It ties each proposal to its own
  DAO's blocklist. Before adopting it the retained `proposals` of all 15 DAOs (5,857 on
  2026-12-09) were surveyed: 24 actions authorised as some other account, none ever executed (all
  cancelled or long-expired pending — including `veles` proposals acting as `ner.unn.dac`,
  `kav.unn.dac` and `vel.unn.dac`). The `exec` check also stops any such pre-upgrade proposal from
  executing, and stops a proposal executing as an account the DAO has since re-registered away from.
  A DAO that later needs proposals to act as a second account needs a contract upgrade.

## Tooling

`cleos` is not available here. Every transaction below is pushed with the scripts in
`../../chain-utilities/dacoco-transaction-helpers`. Conventions from that repo's `CLAUDE.md`:

- **pnpm only**, Node 20.20.2. `src/config.ts` is not committed and holds the endpoints and keys;
  nothing runs without it.
- Scripts default to **dry run**. `-s` / `--submit_to_blockchain` is what actually broadcasts.
  Run every step once without `-s`, read the printed transaction, then repeat with `-s`.
- **The scripts hit mainnet by default.** Confirm `config.eos.endpoint` before passing `-s`.
- Invoke from anywhere with `pnpm exec ts-node <path>`, or `cd` into the script's directory and
  run it directly. Do not wrap the direct form in `timeout` — the relative shebang fails to
  resolve and the file gets parsed as shell.
- Every script self-documents: `--help` lists its flags.

Four purpose-built scripts live in `src/dao/synthar/`, written for this deployment because no
existing helper fit:

| Script | Step | Push path |
|---|---|---|
| `SyntharSetUnionAuth.ts` | 1 | devteam msig for `synthar.dac`, direct for `landboosting` |
| `BlockUnionActions.ts` | 3 | devteam msig |
| `SyntharRegDac.ts` | 4 | devteam msig |
| `CheckUnionAuth.ts` | verification | direct, any account |

Step 2 is the contract deploy and uses `src/contracts/FedDevTeamMSIGSetContract.ts`.

Which of those is right is a property of the account, not a choice. `synthar.dac@owner`,
`index.worlds@active` and `msig.worlds@owner` are all `federation@devteam`, which cannot sign
directly, so those go through a devteam msig. `landboosting@owner` is a plain key that federation
has no authority over, so a msig for it could never execute and it must be signed directly.
`msigworlds::checkauth` takes no auth at all and always throws, so it can never be a msig either.
Each script enforces its own path and refuses the wrong one.

> **`RegDAC.ts` cannot be used for a union.** `regdac()` in
> `src/lib/contract_wrappers/dac_directory.ts` hardcodes
> `{ key: Account_type.CUSTODIAN, value: 'dao.worlds' }` into its accounts list. Registering a
> union that way would silently set the one account that must be absent, and the union would not
> work. See step 4.

All on-chain values below were read from mainnet on 2026-10-27 and should be re-checked immediately
before execution — particularly the custodian lists, which rotate every period.

---

---

---

## 1. Why anything is needed

The threshold itself is *not* implemented in the contract. `msigworlds::exec` and
`msigworlds::checkauth` both delegate to `check_transaction_authorization`, so the chain resolves
the permission tree. 4-of-6-of-(3-of-5) is therefore a permission, not code.

What the contract change adds is narrower: it teaches `msigworlds` which dacs a union's approvers
actually belong to, so that

- a union proposer must be a registered member of a member dac, and both proposers and approvers
  must be a **custodian** of a member dac (a union has no member register or custodian table of its
  own), and
- an `invalidate` call made by a custodian in their **own** dac's scope also discounts their
  approvals on the union's proposals.

Blocked actions are **not** inherited from the member dacs: a union proposal's actions are checked
against the union's own `blockedactns` scope only. The union is expected to carry its own blocklist
(step 3). See `UNION_DACS` in `msigworlds.hpp`.

---

## 2. Current state on mainnet

### `synthar.dac`

The account already exists (created 2023-11-02) and already carries a 4-of-6, but over the
**planet** DACs, not the union DAOs:

```
synthar.dac@active   threshold 4, parent owner
    eyeke.dac@active 1, kavian.dac@active 1, magor.dac@active 1,
    naron.dac@active 1, neri.dac@active 1, veles.dac@active 1
synthar.dac@owner    threshold 1 — federation@devteam
```

It is **not** registered in `index.worlds`, and `msig.worlds@active` is **not** in its authority.

### The six union DAOs

| dac_id | MSIGOWNED account | custodian auth |
|---|---|---|
| `eyekeunn` | `eye.unn.dac` | `eye.unn.dac@high` |
| `kavianunn` | `kav.unn.dac` | `kav.unn.dac@high` |
| `magorunn` | `mag.unn.dac` | `mag.unn.dac@high` |
| `naronunn` | `nar.unn.dac` | `nar.unn.dac@high` |
| `neriunn` | `ner.unn.dac` | `ner.unn.dac@high` |
| `velesunn` | `vel.unn.dac` | `vel.unn.dac@high` |

Each is already 3-of-5. Verified on `magorunn`: `dacglobals` has `numelected: 5`,
`auth_threshold_high: 3`, and `mag.unn.dac@high` is threshold 3 over its five custodians plus
`msig.worlds@active` at weight 3. `dao.worlds` rebuilds these every period, so they need no manual
change and **must not be edited by hand**.

### Who can sign what

| Account | Permission needed | Satisfied by |
|---|---|---|
| `synthar.dac` | `owner` | `federation@devteam` |
| `index.worlds` | `active` | `federation@devteam` |
| `msig.worlds` | `owner` (for `setcode`/`setabi`) | `federation@devteam` |

`msig.worlds@active` is only `msig.worlds@eosio.code`, so a code deploy needs `owner`.

---

## 3. Pre-flight checks

1. **Look for anything that currently relies on the planet-based authority.** Step 1 replaces
   `synthar.dac@active` outright, so any pending multisig whose transaction is authorised by
   `synthar.dac@active` stops being satisfiable by planet signatures. Check pending proposals in
   `msig.worlds` and `eosio.msig` for actions carrying a `synthar.dac` authorization before
   proceeding.

2. **Confirm this is agreed governance.** The change moves control of `synthar.dac` from the six
   planet DACs to the six union DAOs. The planets lose their authority over it.

3. **Re-read the six `*.unn.dac@high` permissions** and confirm each is threshold 3 and includes
   `msig.worlds@active` at weight 3. If a union DAO has fewer than 3 seated custodians its slot is
   unsatisfiable and the union's effective bar rises.

4. **Confirm the symbol `SYNTHAR` is unused.** `index.worlds` rejects a second dac with the same
   symbol code. As of the snapshot the 14 registered dacs use `EYE, EYEUNN, KAV, KAVUNN, MAG,
   MAGUNN, NAR, NARUNN, NER, NERUNN, TESTA, TESTB, VEL, VELUNN`.

---

## 4. Step 1 — replace `synthar.dac@active`

Threshold 4 over the six union DAO custodian auths, plus `msig.worlds` at full weight.

```json
{
  "account": "synthar.dac",
  "permission": "active",
  "parent": "owner",
  "auth": {
    "threshold": 4,
    "keys": [],
    "waits": [],
    "accounts": [
      { "permission": { "actor": "eye.unn.dac", "permission": "high" }, "weight": 1 },
      { "permission": { "actor": "kav.unn.dac", "permission": "high" }, "weight": 1 },
      { "permission": { "actor": "mag.unn.dac", "permission": "high" }, "weight": 1 },
      { "permission": { "actor": "msig.worlds", "permission": "active" }, "weight": 4 },
      { "permission": { "actor": "nar.unn.dac", "permission": "high" }, "weight": 1 },
      { "permission": { "actor": "ner.unn.dac", "permission": "high" }, "weight": 1 },
      { "permission": { "actor": "vel.unn.dac", "permission": "high" }, "weight": 1 }
    ]
  }
}
```

Pushed with `src/dao/synthar/SyntharSetUnionAuth.ts`. The member accounts and the push path are
held in its `UNIONS` map, so the only things to pass are the account and the threshold.

```bash
cd ../../chain-utilities/dacoco-transaction-helpers
pnpm exec ts-node src/dao/synthar/SyntharSetUnionAuth.ts -u synthar.dac -t 4 -p <proposal-name>
pnpm exec ts-node src/dao/synthar/SyntharSetUnionAuth.ts -u synthar.dac -t 4 -p <proposal-name> -s
```

It prints the authority it built before pushing anything — check that against the table above on
the dry run. `synthar.dac@owner` is `federation@devteam`, so `-p` is required here and the script
refuses to run without it.

Three things about this authority that are easy to get wrong. The script enforces all three, so
they cannot be passed by mistake — they are recorded here because anyone rebuilding this
permission by hand later will have to get them right without it:

- **`msig.worlds@active` at weight 4 is mandatory.** `exec` dispatches the proposed actions with
  `act.send()`, and those actions carry `synthar.dac` authorization. Without this entry the
  approvals all land, `checkauth` reports Approved, and `exec` fails at dispatch. Every other dac
  has the equivalent entry, placed there automatically by `daccustodian::add_auth_to_account`.
  `synthar.dac` is not managed by `dao.worlds`, so nothing will ever re-add it — if this permission
  is rebuilt later, it must be re-added by hand.

- **Use `@high`, not `@active`.** This is the difference between a 4 of 6 and no threshold at
  all. All six union accounts have `@active` as threshold **1** over
  `{<x>.unn.dac@high, prop.worlds@eosio.code, ref.worlds@eosio.code}`, so only a member's
  `@high` carries its custodians' 3 of 5. Keep `@high` regardless of the contract version
  deployed.

  The deployed planet-based tree uses `<planet>.dac@active` and is safe, which makes `@active`
  look like the established pattern. It is not transferable: a planet's `@active` is a pure
  pass-through, threshold 1 over `<planet>.dac@high` and nothing else, whereas a union's carries
  the two contract entries. Same permission name, materially different authority.

- **`accounts` must be sorted** by actor (as a `name`, i.e. by its uint64 value) or `eosio` rejects
  the authority. The order above is already correct.

---

## 5. Step 2 — deploy the updated `msigworlds` contract

**This is the step with the widest blast radius**, since it replaces the contract for every dac
that uses `msig.worlds`, not just the union. Step 1 is inert without it, so the union's permission
can be put in place and inspected first; if it looks wrong, you abort having touched nothing
shared.

It is not the switch-on. `union_for_dac()` only matches `synthar` and `testaunn`, so for every
other dac the new lookups are no-ops, and `synthar` itself stays unusable until it is registered
in step 4.

**Test on `testa` next — section 10 — before going on to steps 3 and 4.** That exercise needs this
contract deployed, because `testaunn` exists only in the new binary, and it is why the remaining
steps come after this one rather than before it.

The deploy needs `msig.worlds@owner`, held by `federation@devteam`, so it goes through
`src/contracts/FedDevTeamMSIGSetContract.ts`.

```bash
cd ../../chain-utilities/dacoco-transaction-helpers

pnpm exec ts-node src/contracts/FedDevTeamMSIGSetContract.ts \
  --account msig.worlds --permission owner \
  -f <path-to>/artifacts/compiled_contracts/msigworlds \
  -p <proposer> -n <proposal-name>          # dry run

pnpm exec ts-node src/contracts/FedDevTeamMSIGSetContract.ts \
  --account msig.worlds --permission owner \
  -f <path-to>/artifacts/compiled_contracts/msigworlds \
  -p <proposer> -n <proposal-name> -s       # submit
```

`--permission` defaults to `active`, which will not satisfy `setcode` here — pass `owner`
explicitly. `src/contracts/CheckCodeHash.ts` compares the deployed hash afterwards.

Verify the deployed binary really contains the change rather than trusting the build — the local
toolchain has been observed serving a stale wasm after header-only edits:

```bash
strings artifacts/compiled_contracts/msigworlds/msigworlds.wasm | grep INVALID_AUTHORIZER
```

`UNION_DACS` must read exactly:

```cpp
{"synthar"_n, {"eyekeunn"_n, "kavianunn"_n, "magorunn"_n, "naronunn"_n, "neriunn"_n, "velesunn"_n}},
{"testaunn"_n, {"testa"_n}},
```

The second entry is the test union from section 10 and ships in the same binary. It is inert until
`testaunn` is registered in the directory.

Those are dac **ids** from `index.worlds`, not the `*.unn.dac` account names. They scope the
member-dac reads the contract makes for a union: the `invals` table (checked across the member
scopes so a custodian's `invalidate` in their own dac counts) and the member-dac custodian tables
(for the approver check). The `blockedactns` table is **not** read across member scopes — a union
proposal's blocklist check uses the union's own scope only.

---

## 6. Step 3 — block the actions that could subvert the union

### Why

The six planet DACs each block three actions in their own scope:

```
eosio::updateauth       rewriting the dac's own permissions
eosio::linkauth         re-pointing an action at a weaker permission
dao.worlds::votecust    stuffing custodian elections
```

The six union DAOs block **nothing**, and `synthar` will block nothing. Verified on mainnet
2026-10-27: `blockedactns` has three rows for each of `eyeke, kavian, magor, naron, nerix, veles`
and zero rows for each of `eyekeunn, kavianunn, magorunn, naronunn, neriunn, velesunn` and for
`synthar`.

Concretely, without this step: once `synthar.dac@active` is 4-of-6, those four union DAOs can
propose `eosio::updateauth` on `synthar.dac` and rewrite its own authority — lower the threshold
to 1, drop the other two unions, or hand the account to a single signer. On a planet DAC that is
blocked precisely to prevent it.

**Scope 1 is the only thing that protects `synthar`.** The contract checks a union proposal's
actions against the proposal's own scope only — it does not consult the member dacs' blocklists —
so blocking `updateauth`/`linkauth`/`votecust` on `synthar` itself is what stops them, and nothing
else does. This is load-bearing, not redundant: skip it, or populate it incompletely, and a union
proposal can carry those actions.

The converse is handled by the contract, not by this step: a `synthar` proposal can only act as
`synthar.dac` (`ERR::INVALID_AUTHORIZER`), so it cannot be used to act as a member DAO's account
and slip past that DAO's own blocklist. Each DAO's blocklist therefore governs exactly the
proposals that act as that DAO.

Two things that size this correctly. `federation@devteam` holds `synthar.dac@owner` and can
rewrite the permission regardless, so this is not the last line of defence. And `blockaction` only
refuses the action at `propose` time within that dac's scope — it is not a chain-level
restriction. It is, however, the guard every other DAC in the system has and the union side does
not.

This step comes after the deploy, and after the `testa` exercise, because it is the one change
here with no way back. Nothing about it depends on the new contract — `blockaction` is unchanged
and has no directory check — so the only reason to run it earlier would be to have the guard in
place sooner, and that is not worth spending the irreversibility before the rest is proven.

It still precedes registration, so the guard is in place before `synthar` becomes usable.

### This is irreversible

**`msigworlds` has no `unblockaction`.** Once a row is written to `blockedactns` for a scope, the
only ways back are a contract upgrade that adds a removal action, or direct table surgery. Treat
each command below as permanent and confirm the action names character by character before
pushing — a typo'd block is harmless but permanent clutter, and a correct block on an action the
DAC later needs is a contract upgrade to undo.

### Scope 1 — `synthar` (mandatory)

This is the step that actually protects the union. Pushed with
`src/dao/synthar/BlockUnionActions.ts`, which holds the three actions and takes the scopes as a
repeatable flag:

```bash
pnpm exec ts-node src/dao/synthar/BlockUnionActions.ts -d synthar -p <proposal-name>
pnpm exec ts-node src/dao/synthar/BlockUnionActions.ts -d synthar -p <proposal-name> -s
```

`blockaction` requires `msig.worlds` auth (`require_auth(get_self())`). `msig.worlds@active` lists
only `msig.worlds@eosio.code`, so no ordinary signer satisfies it directly — a direct push fails
with `unsatisfied_authorization` at `get_required_keys`. It is reachable through the parent
permission, since `msig.worlds@owner` is `federation@devteam` and a permission is satisfiable by
any of its ancestors. Hence the devteam msig, and `-p` is required.

`votecust` is inert for `synthar` — it has no custodians of its own — but is included so the three
match every other DAC rather than leaving a gap for someone to reason about later.

### Scope 2 — the six union DAOs

```bash
pnpm exec ts-node src/dao/synthar/BlockUnionActions.ts \
  -d eyekeunn -d kavianunn -d magorunn -d naronunn -d neriunn -d velesunn \
  -p <proposal-name>          # dry run
pnpm exec ts-node src/dao/synthar/BlockUnionActions.ts \
  -d eyekeunn -d kavianunn -d magorunn -d naronunn -d neriunn -d velesunn \
  -p <proposal-name> -s       # submit
```

**This is a governance change for six other DAOs, not just for Synthar.** A block on `magorunn`
applies to every proposal made in the `magorunn` scope, including Magor Union's own multisigs that
have nothing to do with the union. It brings them in line with the planet DACs, which is why it is
worth doing, but it narrows what those six DAOs can do and should be agreed with them rather than
executed as a side effect of the Synthar work.

**Scope 2 does nothing for `synthar`.** The contract no longer consults member dacs' blocklists for
a union proposal, so blocking the six member DAOs protects only *their own* proposals — it gives
`synthar` no coverage. (An earlier draft of this runbook relied on that inheritance; the review
change removed it.) `synthar` is protected by scope 1 alone. Treat scope 2 purely as member-DAO
governance housekeeping, do it only if those six DAOs agree, and do not count it as part of the
union's protection.

### Verify

Read `blockedactns` for each scope. Any table read works — the helpers repo has query scripts, or
hit the endpoint directly:

```bash
for DAC in synthar eyekeunn kavianunn magorunn naronunn neriunn velesunn; do
  echo -n "$DAC: "
  curl -s -X POST "$EOS_ENDPOINT/v1/chain/get_table_rows" -H 'Content-Type: application/json' \
    -d "{\"json\":true,\"code\":\"msig.worlds\",\"scope\":\"$DAC\",\"table\":\"blockedactns\",\"limit\":100}"
  echo
done
```

Expect three rows per scope.

---

## 7. Step 4 — register `synthar` in `index.worlds`

**This is the switch-on, and the last thing to do.** Until this lands, a `propose` in `synthar`
scope fails in `assertValidMember` — `dac_for_id` throws `ERR::DAC_NOT_FOUND` — so nothing can be
proposed for the union no matter what else is in place.

Do not reach this step until the `testa` exercise in section 10 has passed. Registering before
testing means the union goes live untested.

Pushed with `src/dao/synthar/SyntharRegDac.ts`:

```bash
pnpm exec ts-node src/dao/synthar/SyntharRegDac.ts \
  -d synthar -o synthar.dac -t 'Synthar Union' --symbol '4,SYNTHAR' -p <proposal-name>
pnpm exec ts-node src/dao/synthar/SyntharRegDac.ts \
  -d synthar -o synthar.dac -t 'Synthar Union' --symbol '4,SYNTHAR' -p <proposal-name> -s
```

It builds the `regdac` action directly rather than calling the `regdac()` wrapper, and registers
`MSIGOWNED` as the only account entry. `index.worlds@active` is `federation@devteam`, so this is
always a devteam msig.

- **The directory entry must have no `CUSTODIAN` account.** Its absence is load-bearing:
  `assertValidCustodian` is guarded by `if (custodian_contract)`, so leaving it out is what stops
  the contract demanding a `synthar` custodian (there is none). Adding it later would break the
  union. Note this no longer means *anyone* may propose or approve: the review change adds
  `assertValidUnionCustodian`, which requires a `synthar` proposer or approver to be a custodian of
  one of the six member dacs (`ERR::MUST_BE_UNION_CUSTODIAN`). So the absence of `CUSTODIAN` plus
  that positive gate is what lets the member DAOs' custodians — and only them — propose and approve
  `synthar`-scoped proposals.
- On mainnet `regdac` requires `index.worlds` auth (the `require_auth(owner)` branch is `IS_DEV`
  only).
- The symbol is required by the table but is not otherwise used by the union: `synthar` has no
  token, and union proposers are validated against the **member** dacs' member registers. No token
  needs to be created for `4,SYNTHAR`.
- Leave `dac_state` at its default. All 14 existing dacs are `dac_state: 0`; no `setstatus` call is
  needed.

---

## 8. Verification

Run these in order; each should give the stated result before moving on.

1. **Directory entry exists and has no custodian account.**
   ```bash
   curl -s -X POST "$EOS_ENDPOINT/v1/chain/get_table_rows" -H 'Content-Type: application/json' \
     -d '{"json":true,"code":"index.worlds","scope":"index.worlds","table":"dacs","lower_bound":"synthar","upper_bound":"synthar"}'
   ```
   Expect one row, `accounts` containing only `{key: 3, value: "synthar.dac"}`.

2. **Permission is as intended.**
   ```bash
   curl -s -X POST "$EOS_ENDPOINT/v1/chain/get_account" -H 'Content-Type: application/json' \
     -d '{"account_name":"synthar.dac"}'
   ```
   Expect `active` threshold 4, the six `*.unn.dac@high` at weight 1, `msig.worlds@active` at 4.

3. **Only a member-dac custodian can propose.** The proposer must be a registered member of one of
   the six member dacs and a custodian of one of them, as for an ordinary dac. A proposer who is a
   member of none gets `ERR::MUST_BE_UNION_MEMBER`; a member who is not a custodian is refused with
   `ERR::MUST_BE_UNION_CUSTODIAN`.

4. **Only a member-dac custodian can approve.** An `approve` from an account that is not a custodian
   of any of the six member dacs gets `ERR::MUST_BE_UNION_CUSTODIAN`, and an `eosio.code` approval
   from any contract gets `ERR::INVALID_APPROVER`.

5. **Threshold behaves.** With three member DAOs fully approved:
   ```bash
   pnpm exec ts-node src/dao/synthar/CheckUnionAuth.ts -p <prop> -d synthar -s
   ```

   `-s` is safe here despite being the submit flag: `checkauth` takes no authorization and always
   throws, writing nothing. It needs to reach the chain to produce a verdict at all, and the
   script prints `Approved` or `Unapproved` from the assertion message.

   ```
   ```
   `checkauth` always throws; the message is the result. Expect
   `Unapproved: Transaction has insufficient to approvals to execute` at three DAOs, and
   `Approved: Transaction has sufficient approvals to execute` once the fourth crosses its own
   3-of-5.

6. **Dry-run before the first real spend.** Put a trivial, reversible action through the full
   propose → approve → exec cycle before using the union for anything that moves funds. Step 1's
   `msig.worlds` weight entry is only exercised at `exec`, so a proposal that merely reaches
   Approved does not prove the path works end to end.

---

## 9. Rollback

The order exists so that the reversible steps come first and the irreversible or wide-reaching
ones come last. Taken in order, the union is not live until the final step.

- **Step 1** (the permission): reversible. Restore the previous `synthar.dac@active` from
  section 2 with `SyntharSetUnionAuth.ts`'s underlying `updateauth`, signed by
  `synthar.dac@owner`. Note this is the one early step that is *not* inert — it removes the
  planet-based 4 of 6 immediately, which is what pre-flight check 1 is for.
- **Step 2** (the contract) can be reverted by redeploying the previous wasm. Doing so after
  step 4 leaves the union registered but drops the union logic — the cross-dac `invalidate`
  coverage and the member-custodian proposer and approver gate — the state this
  work exists to fix, and makes `synthar`-scoped proposes fail in `assertValidMember`. Revert step 4
  as well, or not at all.
- **Step 3** (the blocks) **cannot be rolled back.** There is no `unblockaction`; undoing a block
  needs a contract upgrade. It sits after the deploy and after the `testa` exercise for that
  reason — by the time you reach it, everything reversible has been proven. Be sure of the action
  names before submitting.
- **Step 4** (registration): push `index.worlds::unregdac {"dac_id":"synthar"}` — `unregdac` is
  already wrapped in `src/lib/contract_wrappers/dac_directory.ts`, and
  `src/dao/UnregDacAccount.ts` is the nearest existing script. On mainnet this needs
  `index.worlds` auth. Pending `synthar`-scoped proposals are left behind in the contract's
  tables; they become unproposable rather than disappearing, and `cleanup` can clear them after
  expiry.

---

## 10. Testing on `testa` before touching the unions

We have no signing authority over the six real union DAOs, so the union paths cannot be exercised
end to end on them. The contract therefore ships a **second** union covering a dac we do control:

```cpp
{"testaunn"_n, {"testa"_n}},
```

One member rather than six. That is deliberate and sufficient: the 4-of-6 arithmetic is the
chain's, resolved by `check_transaction_authorization`, and is not contract logic. What this
exercises is everything that *is* contract logic — the member-based proposer check, the
member-custodian approver check, the cross-scope `invalidate`, the union's own-scope blocklist, and
the handling of a union with fewer than `MAX_UNION_MEMBERS` members.

### The pieces

| Role | Account | Current state |
|---|---|---|
| Union account (`MSIGOWNED`) | `landboosting` | `active` threshold 1, one key, no accounts |
| Union dac id | `testaunn` | not registered |
| Member dac id | `testa` | registered; `MSIGOWNED` is `testadacdacc` |
| Member custodian auth | `testadacdacc@high` | threshold 3 over the 5 elected custodians, plus `msig.worlds@active` at weight 3 |
| Member custodians | `custodians1` scope `testa` | `anyo.cabal`, `awtesterooo1`, `awtesterooo2`, `awtesterooo3`, `yciky.c.wam` — **elected, subject to rotation** |

`testa` is a fully configured dac, not a shell: `dacglobals` has `numelected: 5`,
`auth_threshold_high: 3`, `periodlength: 60`, and `custodians1` holds the five elected custodians
that `testadacdacc@high` is built from. The approvers therefore **rotate** — re-read
`custodians1` immediately before a test run rather than hardcoding the five names, and expect
`dao.worlds` to rebuild `testadacdacc@high` at a period boundary.

`testa` also has 10 registered members in `token.worlds`. The proposer must be one of them or the
propose fails with `ERR::MUST_BE_UNION_MEMBER`, and must also be one of the five current custodians
or it fails with `ERR::MUST_BE_UNION_CUSTODIAN`.

### Setup

1. **Deploy the contract** (section 5). Both union entries ship together; `testaunn` stays inert
   until registered.

2. **Set `landboosting@active`.** Threshold 1 over the one member, plus `msig.worlds` for inline
   dispatch. **Keep the existing key** at weight 1 so the account stays recoverable — it does not
   weaken the test, because `check_transaction_authorization` is evaluated against the recorded
   approvals, and a key that signs nothing contributes nothing to them.

   ```bash
   pnpm exec ts-node src/dao/synthar/SyntharSetUnionAuth.ts \
     -u landboosting -t 1 --keep_key <existing landboosting active key>
   pnpm exec ts-node src/dao/synthar/SyntharSetUnionAuth.ts \
     -u landboosting -t 1 --keep_key <existing landboosting active key> -s
   ```

   **This one is signed directly, not proposed.** `landboosting@owner` is a plain key with no
   account entries, so `federation@devteam` has no authority over it and a devteam msig could
   never execute. The script rejects `-p` for this account for that reason. It follows that
   **`src/config.ts` must hold the `landboosting` key** — without it the dry run reaches the
   chain and fails with `unsatisfied_authorization` at `get_required_keys`, which means a missing
   key here rather than a wrong auth path.

   Read the current active key off chain first rather than assuming it; `landboosting@owner` is
   also a key, so a mistake here is recoverable but only via that key.

3. **Register `testaunn`**, same shape as section 7 — `MSIGOWNED` only, no `CUSTODIAN`:

   ```bash
   pnpm exec ts-node src/dao/synthar/SyntharRegDac.ts \
     -d testaunn -o landboosting -t 'Test Union' --symbol '4,TESTAUN' -p <proposal-name>
   ```

   Still a devteam msig — the authority that matters is `index.worlds@active`, not the union
   account's. Confirm `TESTAUN` is unused first; `index.worlds` rejects a duplicate symbol code.

### What to exercise

1. **Proposer accepted via member dac.** Propose in scope `testaunn` from one of `testa`'s current
   custodians. Should succeed — this is the union proposer rule.
2. **Proposer rejected.** Propose from an account registered in no member dac. Expect
   `ERR::MUST_BE_UNION_MEMBER`.
3. **Non-custodian rejected.** Have a registered `testa` member who is **not** one of its
   custodians try to `propose`, then to `approve`. Expect `ERR::MUST_BE_UNION_CUSTODIAN` for both.
4. **Threshold.** Approve from two of the five current custodians (read `custodians1` first) —
   `CheckUnionAuth.ts -d testaunn` should say Unapproved. Add the third — Approved.
5. **`exec` reaches dispatch.** Execute a trivial transfer from `landboosting`. This is the step
   that proves the `msig.worlds@active` weight entry is right, and it is the one failure mode that
   a merely Approved proposal does not reveal.
6. **Cross-scope `invalidate`.** With exactly three approvals recorded, have one of those three
   call `invalidate` in scope **`testa`** — its own dac, not the union's. `checkauth` must flip to
   Unapproved. On the old contract it would stay Approved.
7. **Own-scope blocklist.** `BlockUnionActions.ts -d testaunn` writes the three blocks into the
   **union's own** scope; then propose one of them in scope `testaunn`. Expect `proposal contains
   some blocked actions.` Blocking on the member scope (`-d testa`) instead has **no effect** on a
   `testaunn` proposal — the contract checks the union's own scope only, so that would not test
   anything. Note this is **irreversible** — pick an action the union genuinely should never carry,
   or skip it on chain and rely on the automated test, which covers the same path.
8. **Authoriser rule.** Propose in scope `testaunn` a transfer authorised as `testadacdacc@high`
   (the member DAO's account) rather than `landboosting`. Expect `ERR::INVALID_AUTHORIZER`. This is what stops a union proposal
   acting as a member DAO to get past that DAO's blocklist. Nothing is written, so it is safe to
   run on chain.

### Afterwards

The `testaunn` entry can stay in `UNION_DACS` permanently — it costs nothing and keeps the path
testable on future upgrades. If it is removed, unregister `testaunn` from the directory in the
same release, otherwise the dac remains registered with no `CUSTODIAN` and no union backing it,
and proposals in that scope would fall through to the token-based member check against a dac with
no members.
