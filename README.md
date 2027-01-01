# ABAP AI Bridge: Installation for S/4HANA from 2023 on

Installs the [ABAP AI Bridge](https://github.com/abap-ai-bridge/ai-bridge-base) with the Fiori maintenance apps in one run of the [abapgit-installation-kit](https://github.com/brandeis-consulting/abapgit-installation-kit). This repository holds only the [description](installer/installation-descriptor.json) for the kit, no ABAP code.

**Status:** the bridge is in development, not for production. All parts run on ABAP Platform 2023. **The installation with this description has never been run**, neither in an empty system nor as an update. Start in a sandbox.

| Repository | Package | Content |
| --- | --- | --- |
| [ai-bridge-base](https://github.com/abap-ai-bridge/ai-bridge-base) | `ZAIB_BASE` | tools, authorization, audit |
| [ai-bridge-mcp](https://github.com/abap-ai-bridge/ai-bridge-mcp) | `ZAIB_MCP` | MCP protocol |
| [ai-bridge-agent](https://github.com/abap-ai-bridge/ai-bridge-agent) | `ZAIB_AGENT` | ABAP calls a language model |
| [ai-bridge-fiori](https://github.com/abap-ai-bridge/ai-bridge-fiori) | `ZAIB_FIORI` | maintenance apps and HTTP entry point |
| [ai-bridge-onprem](https://github.com/abap-ai-bridge/ai-bridge-onprem) | `ZAIB_ONPREM` | destination and API key, so that ABAP itself can ask a language model. In Standard ABAP |
| [ai-bridge-fiori-onprem](https://github.com/abap-ai-bridge/ai-bridge-fiori-onprem) | `ZAIB_FIORI_ONPREM` | lets the maintenance app create tools from service definitions of SAP and from those in normal customer packages. In Standard ABAP |

## Installation

1. Install the kit as its [quickstart](https://github.com/brandeis-consulting/abapgit-installation-kit#quickstart-install-a-project) describes. It needs the developer version of abapGit.
2. Create the root package, for example `ZAIB`, with language version *ABAP for Cloud Development*.
3. Start `ZAIK_INSTALL_AND_REPAIR` with the entry repository `https://github.com/abap-ai-bridge/ai-bridge-s4-install` and choose **Load**.
4. Enter the root package and your workbench request.
5. Make a test run, read the critical steps, then run all steps.

Then continue with the [apps](https://github.com/abap-ai-bridge/ai-bridge-fiori#app-for-tools-and-access-points), the [HTTP entry point](https://github.com/abap-ai-bridge/ai-bridge-fiori#http-entry-point) and, if ABAP shall ask a model, its [setup](https://github.com/abap-ai-bridge/ai-bridge-onprem#setup). Without this setup nothing is sent to a model provider.

## Update an older installation

Until January 2027 apps, HTTP entry point and destination belonged to other repositories. If your system still has them there, move the packages **before** you run the kit, otherwise objects can be deleted, and with the table `ZAIB_LLM_KEY` the API keys: [steps for the apps](https://github.com/abap-ai-bridge/ai-bridge-fiori#move-from-the-older-repositories), [steps for destination and key](https://github.com/abap-ai-bridge/ai-bridge-onprem#move-from-ai-bridge-agent).

If only ABAP Cloud is allowed in your system, use [ai-bridge-cloud-install](https://github.com/abap-ai-bridge/ai-bridge-cloud-install). Demos are in [ai-bridge-demo-install](https://github.com/abap-ai-bridge/ai-bridge-demo-install), they do not belong in a productive system. The tools for test users are not part of it either. See [all repositories](https://github.com/abap-ai-bridge/ai-bridge-base#repositories).

## License

Apache License 2.0
