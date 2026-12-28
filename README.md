<p align="center">
  <img src="docs/assets/banner.svg" alt="uns-mqtt-simulator" width="100%">
</p>

<h1 align="center">uns-mqtt-simulator</h1>

A whole sheet metal company in one container. 22 machines on 3 European sites cut, bend, weld and coat, and publish it all over MQTT, so there is a realistic Unified Namespace to build on without touching a real machine.

| Repository | Responsibility |
|---|---|
| uns-mqtt-simulator · you are here | Simulator, browser dashboards and an MCP server |
| [🧱 umh-core-stack](https://github.com/SheetMetalConnect/umh-core-stack) | Starter kit that runs the Unified Namespace |
| [🖥️ mqtt-explorer-macos](https://github.com/SheetMetalConnect/mqtt-explorer-macos) | Native Mac app to browse the topics |

## How it works

```mermaid
flowchart LR
    sim["Simulator: 22 machines, 3 sites"] -->|"MQTT"| broker["HiveMQ broker"]
    broker --> dash["Browser dashboards"]
    broker --> mcp["MCP server"]
    broker -->|"bridge"| umh["UMH Core starter kit"]
```

The topics follow ISA-95 and the machines follow PackML states.

## Use

| Guide | Contents |
|---|---|
| [Use the simulator](docs/usage.md) | Install and configure |
| [Architecture](docs/architecture.md), [topics](docs/topics.md), [OEE](docs/oee.md), [product passport](docs/dpp.md) and [changelog](CHANGELOG.md) | Components and changelogs |
| [Testing](docs/testing.md) | Reproducible checks |
| [Control topics](docs/usage.md#control) | Operate and recover |

```bash
git clone https://github.com/SheetMetalConnect/uns-mqtt-simulator
cd uns-mqtt-simulator
docker compose up -d --build
```

## Disclaimer

Shared as an open-source contribution under the [MIT licence](LICENSE), as is and without warranty of any kind. Things can change without notice. UMH, TRUMPF, KUKA, ABB and other product names are trademarks of their respective owners; naming them implies no affiliation or endorsement. Everything here is generic and contains no customer-specific information.

For customer-specific requests, contact [Sheet Metal Connect](https://sheetmetalconnect.com/contact).
