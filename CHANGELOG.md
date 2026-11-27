# Changelog

## Unreleased: test networks for polkadot-sdk stable2603-8

The peaq node moves from polkadot-sdk stable2503-4 to stable2603-8. These configs let the local and CI
test networks run that node.

- All four peaq configs use the relay image `parity/polkadot:stable2506-2`. stable2506-4 is not used:
  its `build-spec` prints a line before the JSON, so the generate step cannot parse the chain spec.
- The sibling parachain 3000 uses `peaq_para_node:latest`, the image CI builds from the node under
  test, so XCMP is tested between two stable2603 nodes.
- The agung fork config (`scripts/config.parachain.peaq-dev.forked.v0.0.109.yml`) and the peaq mainnet
  fork config (`scripts/config.parachain.peaq.forked.v0.0.113.yml`) are changed in place, because
  simple-ci-poc picks the fork config by the live chain's spec version.

| AC | How it was checked | Result |
|---|---|---|
| AC-42 | `git ls-files` and `grep -n 'image:'` on the four configs, then `generate` once for each | AC-42: all four configs are tracked; each relay image is `parity/polkadot:stable2506-2`; sibling 3000 is `peaq_para_node:latest`; generate wrote a docker-compose.yml for each of the four. |
| AC-43 | agung forked (spec 109 state), runtime upgraded to the stable2603-8 peaq-dev runtime, then `xcm_transfer_test` (8 tests, without `test_from_relay_to_peaq`), `xcm_send_test` (3) and `bridge_xtokens_test` (7) from peaq-bc-test | AC-43: 18 passed in 7207 s on node 4.0.1-polkadot-stable2603-8-ef7ed7d2d58 with sibling 3000 on the same build; no xcmp-queue ERROR in any collator or relay log; no expected value in `xcm_send_test` was changed. |

`xcm_transfer_test` has 8 tests here, one more than the 7 the plan counted, because
`test_relay_token_from_relay_to_peaq_is_stuck` was added later. It runs between the relay and peaq, not
sibling 3000, so the extra test does not change what AC-43 checks.
