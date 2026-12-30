# Acceptance status

## 0.1.5 compatibility

The host suite covers DSH `0.2.1-rc.5`, `0.3.0-rc.4`, `0.3.0-rc.5`, `0.4.0-rc.1`, `0.4.0-rc.2` and `0.4.1-alpha.1`. It checks normal installation eligibility and dispatches status through the native registry. On DSH 0.3 and 0.4 it also exercises workspace changes and program-mode SDK dispatch with a test evaluator.

On macOS, the Desktop `0.4.0-rc.2` modules passed 14 tests. A separate integration check with Image Editor `0.2.2` used one simulated MCP session with local service schemas. Both status calls reported the same account, with 12 design tools and 11 editor tools. This run made no paid requests.

## 0.1.4 compatibility

The host suite runs against DSH `0.2.1-rc.5`, `0.3.0-rc.4` and `0.3.0-rc.5`. It checks the version gate without exemptions, display metadata, Skill registration, status dispatch, workspace access and disposal. Run `npm run test:host` with `DSH_HOST_MODULE_DIR` set as shown in the README.

A local fixture using Shenhuo's MCP tool schemas registered 12 design tools and 11 companion tools in DSH Desktop 0.3.0-rc.5 modules. Both plugins queried the same test account. No paid operation was performed in this compatibility check.

## Earlier releases

Date: 2026-10-31. Results refer to this plugin, not other Shenhuo channels.

| Boundary | Evidence | Status |
|---|---|---|
| OAuth browser callback | Local HTTP fixture: PKCE, state and issuer rejection, token persistence permissions | Passed |
| MCP protocol | Real SDK over local HTTP fixture: tools discovery, original arguments and idempotency conflict, recovery without ticket persistence | Passed |
| Original file bytes | Local fixture: upload hash, no OAuth on tickets, unique output names, workspace containment | Passed |
| Production upload | Re-uploaded the fictional delivered poster as an authorized reference; service receipt SHA-256 matches original bytes | Passed |
| DSH service integration | Published DSH 0.2.1-rc.5 Cordis tools and skills services accept this plugin | Passed |
| Localized display metadata | DSH 0.2.1-rc.5 readPluginMeta reads locale resources as 神火设计师 / Image Designer with separate Chinese and English introductions | Passed |
| Desktop language switching | Installed v0.1.1 Release tarball; actual plugin heading and introduction switch between Chinese and English in DSH General settings; restored Chinese after verification | Passed |
| Transparent brand icon | Installed and enabled v0.1.2 Release tarball on the same macOS DSH; official red flame appears in the native icon container. Source PNG is 512×512 RGBA with transparent corners | Passed |
| Public OAuth discovery | Official production discovery metadata available, no paid call | Passed |
| DSH Desktop installation | macOS DSH 0.2.1-rc.5, installed and enabled through Desktop plugin manager | Passed |
| First personal OAuth and live tool discovery | Browser consent via plugin OAuth client; DSH status and live directory tools verified | Passed |
| Paid design workflow | Same plugin MCP client: proposal → valid quote → explicit 50-credit approval → generation → original-byte download | Passed at protocol boundary |
| DSH recovery and delivery | DSH model loaded the Skill, read original operation records, queried the completed generation, downloaded and displayed its image in the local workspace | Passed |
| Windows | No Windows device evidence | Not yet verified |
| Marketplace | [Submission PR #10821](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/10821), one entry only | Merged on 2026-11-01; later tarball updates require a separate catalog update |

Automated protocol tests do not prove that a model follows the entire runtime Skill. Marketplace listing requires external review and does not install the plugin for every user.

The live sample is a fictional book-club poster, 1344×1792 PNG, Pro / 1.5K. Separate service receipts report 20 credits for the proposal and 50 credits for generation. No combined charge is inferred. The DSH recovery reply correctly labels the 50-credit result as historical settlement and states that no new settlement receipt was provided for recovery.

The recovery model initially described an earlier pending download ticket as expired without sufficient evidence. The resume result now supplies an observation timestamp and explicit ticket-expiration evidence; pending ticket state is distinguished from generation and expiry. The image is the actual delivered result, not a mockup.
