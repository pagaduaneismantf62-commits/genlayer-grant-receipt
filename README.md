# GrantReceipt

![logo](logo.svg)

Judge whether public evidence shows a promised grant deliverable was delivered — a GenLayer Intelligent Contract. The contract fetches the
live public page(s) itself (`gl.nondet.web.get`), asks validators to judge
with an LLM (`gl.nondet.exec_prompt`), and only stores a **closed-label**
verdict: **DELIVERED / PARTIAL / NOT_DELIVERED / UNRESOLVED**. Leader and validators each re-fetch and
re-judge; consensus requires the exact same label
(`gl.vm.run_nondet_unsafe` custom validator). Fetched page text is fenced
as untrusted data in the prompt (prompt-injection defence); storage writes
happen only after consensus.

## Contract

- Source: `contracts/grant_receipt.py` (pinned runner header, no `latest`/`test`)
- Network: GenLayer Studio Next / Studio-dev, chain ID **61997**, RPC `https://studio-dev.genlayer.com/api` (alias `https://studio-next.genlayer.com/api`), test GEN only
- Contract address: `0xbF79437914302d1317c23eDd4F415E7F69CacdCB` (fill after deployment; see deployment log in the BP summary)
- Write: `judge_delivery(record_id, promise_url, deliverable, evidence_url) -> str` (the verdict label; `record_id` must be unique)
- Views: `get_record(record_id) -> str` (JSON), `get_count() -> u256`, `list_ids() -> str` (JSON array)

## Use it

1. Deploy in GenLayer Studio (paste the contract, Deploy) or with genlayer-js `deployContract` on `studioDevnet`, funding the wallet with free test GEN from the Studio faucet (`sim_fundAccount`).
2. Call the write method, e.g. `judge_delivery("demo-1", "https://example.org/grant", "Publish an open dataset of 10k labelled images", "https://example.org/results")`.
3. Wait for the transaction to be ACCEPTED/FINALIZED and check `txExecutionResult` is success — finalization alone does not prove execution succeeded.
4. Read back with `get_record("demo-1")`.

## Expected verification result

DELIVERED only with concrete artefacts on the evidence page; PARTIAL for smaller scope; NOT_DELIVERED if abandoned; UNRESOLVED if evidence is thin. Replace example.org URLs with real public pages.

## Trust model & limits

No oracle and no trusted relayer: validators fetch the same public source
and must converge on one label. The verdict is only as good as the source
page; a page that changes later does not rewrite the stored record, which
is the point — it is a timestamped receipt of what the source showed.
