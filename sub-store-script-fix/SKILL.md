# Sub-Store Script Fix

## Verify the environment before you rewrite

- Ask the user for the script they already run and for one script that already does network calls in that same environment.

- Read the working script for the exact call shape before you write a new network call, and do not guess the shape from documentation alone.

- State plainly what you verified in that environment and what you only inferred, and name the inference as untested until the user runs a preview.

- Test the change in preview before the user saves it, and ask for the preview result when the preview still shows the old names.

## Make failures visible instead of silent

- Log every GeoIP lookup with the host, the service tried, and the result or the error message.

- Keep a failed lookup visible in the log and do not quietly fall back to the unknown marker.

- Prefer the verified object parameter call shape, with a URL and a timeout, and read the status code and body from its result.

- Try a second GeoIP service only after logging why the first one failed, and keep the first service as the primary route when it works.

- Cache a successful lookup for the same host so repeated nodes do not repeat the same call.

- If the verified shape fails in a different environment, fall back to that environment working script shape and log the difference rather than forcing the same shape.

## Keep rename detection honest

- Check names in order, starting with the node name, then the subscription name, then the server text, and finally the server IP location as the last resort.

- Use location only when earlier sources give nothing, because a provider label is more reliable than an IP registration place for a relayed node.

- Match English region words only when they are not part of a longer word, so a name containing a region fragment does not become a false region.

- Run async lookups in a sequential loop so numbering follows node order instead of completion order.

- Generate a flag from a location code when the code is outside your region table, instead of dropping the node back to unknown.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a fixed mapping table for a small stable node list when network lookup is unreliable, and fill it from verified lookups.

- Ask the user to paste the log lines for the failing host instead of guessing a new version when a preview still fails.

- Leave a disabled old script operation off rather than running two rename operations, because two operations renumber the same nodes twice.
