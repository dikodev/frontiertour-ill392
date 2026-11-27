![Microsoft Ignite 2026](img/banner-ignite-26.png)

# [Microsoft Ignite 2026](https://ignite.microsoft.com)

## @lab.Title

Your agent is only as good as the data behind it. Join us to build a working agent that retrieves trusted context from operational PostgreSQL data in Azure HorizonDB. Create an AI pipeline, generate embeddings, combine vector and keyword retrieval, apply filters, and connect results to an agent workflow. Leave with a reusable architecture and working implementation.

### 🚀 Getting started

Sign in to your lab VM with the following credentials:

**Username: ++@lab.VirtualMachine(Win11-Pro-Base).Username++**

**Password: +++@lab.VirtualMachine(Win11-Pro-Base).Password+++**

# Table of contents

1. [Part 0 - Sign in to Azure and review your resources](instructions/0-sign-in.md)
2. [Part 1 - Connect to your Azure HorizonDB database](instructions/1-connect.md)
3. [Part 2 - Data setup](instructions/2-data-setup.md)
4. [Part 3 - Application development](instructions/3-app-development.md)
5. [Optional - HorizonDB diagnostics](instructions/4-diagnostics.md)
6. [On your own](#on-your-own)

---

# Lab instructions

Attendee instructions are in separate Markdown guides. Each guide includes an exercise overview, numbered tasks, background notes, expected results, and next steps.

Start with [Part 0](instructions/0-sign-in.md), then follow the guides in order. For Parts 2 and 3, keep the guide open beside its notebook in VS Code. The notebooks contain executable code and short section links, not the full instructions.

| Guide | Execution notebook |
| --- | --- |
| [Part 2 - Data setup](instructions/2-data-setup.md) | [1-data-setup.ipynb](instructions/1-data-setup.ipynb) |
| [Part 3 - Application development](instructions/3-app-development.md) | [2-app-development.ipynb](instructions/2-app-development.ipynb) |
| [Optional - HorizonDB diagnostics](instructions/4-diagnostics.md) | [3-diagnostics.ipynb](instructions/3-diagnostics.ipynb) |

Parts 2 and 3 include every notebook cell in sequence: model tests and data previews, individual tool tests, incremental agent runs, the complete agent, memory, the chat interface, and failover.

Each task starts with a short goal, followed by numbered actions and brief feature notes. The data setup guide includes instructions for opening the repository and selecting the lab Python kernel. Tasks identify code cells by their order among executable cells, starting at **1**, and by a distinctive line or function name. Follow the steps and inspect each result before continuing, rather than selecting **Run All**; the memory exercise requires multiple turns before launching the chat interface.

### On your own

If you're learning at your own pace:

1. Clone this repository.
2. Set up your environment using [infra/0.0-deploy-hdb.bicep](infra/0.0-deploy-hdb.bicep), then execute the PowerShell scripts in the `infra` folder in numeric order.
3. Start with [Part 0](instructions/0-sign-in.md), then follow the remaining Markdown guides to connect to HorizonDB and run the notebooks.

### 🎯 Learning outcomes

By the end of this session, you will be able to:

- Use HorizonDB's integrated AI model and AI pipeline features.
- Develop an agentic AI platform.
- Combine HorizonDB's AI capabilities with modern agentic application development to deploy a working proof of concept.

### 💻 Technologies used

- HorizonDB
- HorizonDB parameter groups
- HorizonDB native extensions
- Microsoft Foundry with GPT and embedding models
- Modern AI development libraries, including mem0

### 📚 Continue your learning

Pick your next step based on your learning style:

| Resource | What you'll get |
|----------|-----------------|
| **[Ignite 2026 Next Steps](https://aka.ms/ignite26-next-steps)** | Additional session repos and materials from Microsoft Ignite 2026 |
| **[Microsoft AI Skills Navigator](https://aka.ms/ignite26-asn)** | Discover AI skills, learning paths, and resources for your next step |
| **[Microsoft Learn](https://aka.ms/ignite26-learn)** | Official documentation and guided learning paths on these topics |
| **[Microsoft Foundry Community](https://aka.ms/MicrosoftFoundryDiscord-Ignite26)** | Connect with other learners and experts in our Discord community |

**VS Code** — One-click install:  
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Microsoft_Learn_MCP-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=microsoft-learn&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Flearn.microsoft.com%2Fapi%2Fmcp%22%7D)

For more information, visit the [Learn MCP Server repo](https://aka.ms/learnmcp).

### 👥 Content owners

<table>
<tr>
    <td align="center"><a href="https://github.com/JaredMSFT">
        <img src="https://github.com/JaredMSFT.png" width="100px;" alt="JaredMSFT"/>
        <br />
        <sub><b>Jared Meade</b></sub></a>
        <br />
        <a href="https://github.com/JaredMSFT" title="talk">📢</a>
    </td>
</tr>
</table>

### ⚖️ Trademarks

This project may contain trademarks or logos for projects, products, or services. Authorized use of Microsoft trademarks or logos is subject to and must follow [Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/legal/intellectualproperty/trademarks/usage/general). Use of Microsoft trademarks or logos in modified versions of this project must not cause confusion or imply Microsoft sponsorship.

Any use of third-party trademarks or logos is subject to the respective third party's policies.
