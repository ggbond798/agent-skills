# Loon Config Review

## Preserve the original and protect secrets

- Treat every shared config file as sensitive because it can hold subscription links and certificate private keys.

- Leave the original file untouched and write each cleaned version as a new file so the user can revert.

- Mask subscription links and private keys in any excerpt or diff you show and warn the user against posting the full file publicly.

- List every change you made in the new file in plain language before you hand it over.

## Audit rules, groups, and certificates

- Compare rule sets service by service and flag duplicate sets from different template sources for the same service.

- Keep the rule set that is actually in effect because rules match in order and a later duplicate for the same service never runs.

- Check that every rule and plugin points at a group that still exists after any deletion.

- Check certificate settings for a duplicate pair where one pair is empty and remove the empty pair because it can break the certificate and dependent plugins.

- Remove or disable a plugin line that fails to parse and fix a mistyped tag only when the fix is cosmetic and safe.

- Check that each service the user cares about has its own rule because an uncovered service falls back to the fallback group and that group may point at the wrong region.

- Ask the user which region an uncovered service should use instead of guessing from the fallback default.

## Simplify groups and tune latency tests

- Offer to replace manual select groups the user rarely touches with latency tested groups and keep only a fallback group for the rest.

- Offer a true automatic fallback conversion once and leave the group manual if the user declines it.

- Check latency test settings for interval, switch tolerance, timeout, and duplicate test addresses.

- Lengthen the test interval when frequent tests waste data and power and rely on failure based switching for a dead node.

- Widen the switch tolerance when small latency gaps cause frequent exit changes near accounts that are sensitive to address changes.

- Lengthen the test timeout when a tight timeout drops slow but usable nodes.

- Remove a test address that duplicates the global test address for one group.

- Write the intended default region first in a manual fallback group and put direct connection last so a reset still lands on a safe default.

## Diagnose a selection that will not stick

- Diff an exported file against the delivered file before you explain the selection again.

- Treat the first member in an exported policy group as the current selection because an export was observed to write the selected member first.

- Explain that importing a new file resets manual selections to the first member so a selection made before the import does not carry over.

- Check that the user selected inside the policy group itself because selecting a node elsewhere does not change the group.

- Check whether direct connection sits at the end of the list where it is easy to tap by accident and then becomes the effective selection.

- Flag remote rules that are present in the delivered file but missing from the export and ask before restoring them.

- Deliver the fix as a regenerated file with the intended region first and direct connection last.

## Diagnose a setting that reappears after deletion

- Ask the user to export the current file from Loon and compare it with the file they edited before you explain the setting again.

- Treat a line that is absent from the edited file but present in the export as overwritten by something else, not as an edit that failed.

- Do not repeat a diagnosis the user already reported as wrong, and name the diagnosis you are dropping before you offer the next one.

- Check the enabled plugins for one that writes the setting back, such as a plugin that manages DNS, and test it by disabling it alone.

- Check whether a remote subscription overwrites the local file, and ask the user to test with that subscription paused before you edit the line again.

- Test one suspected source at a time and ask the user to export again after each test, so the export shows which source wrote the line back.

- Tell the user plainly when the cause is still unproven and list the sources you have ruled out, instead of offering another guess as a fix.

## Deliver tested nodes in Loon native format

- Ask the user whether they want Loon native lines, single node links, or a subscription link before you choose a delivery format.

- Deliver nodes for Loon as Loon native [Proxy] lines, not as a bare Clash YAML file that holds only a proxies list.

- Give each node as a vless link when the user asks for the same form as a working node link, so they can paste one link at a time.

- Do not present a bare Clash YAML file as importable by Loon, because the Loon importer was observed to reject it as invalid even when the nodes inside it were valid.

- Treat a Sub-Store filter pass as proof for Sub-Store only, because it does not prove that Loon will import the same file.

- Label a bare Clash YAML file as Clash or Sub-Store only when you hand one over, and pair it with the Loon native lines when the user needs Loon.

- Check the first import result before you offer more nodes, and switch to Loon native lines at once when the user reports the nodes as invalid.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to name one default region before you regenerate a fallback order.

- Keep a known good delivered file as the reference for later diffs.

- Test one service at a time after an import instead of rebuilding the whole file again.

- Add a single rule for one misrouted service when the user reports only that service.
