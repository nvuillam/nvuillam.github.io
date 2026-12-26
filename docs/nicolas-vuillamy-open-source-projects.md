I created and still maintain several open-source projects:

| Project                                               | Description                                                          | Stats                                                                                                                                                                            |
|-------------------------------------------------------|----------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [MegaLinter](#megalinter)                             | Open-source CI/CD linter to ensure code consistency across projects  | [![GitHub stars](https://img.shields.io/github/stars/megalinter/megalinter?cacheSeconds=3600)](https://github.com/megalinter/megalinter/stargazers/)                             |
| [sfdx-hardis](#sfdx-hardis)                           | Salesforce DX plugin with many productivity commands                 | [![Downloads/week](https://img.shields.io/npm/dw/sfdx-hardis.svg)](https://npmjs.org/package/sfdx-hardis)                                                                        |
| [vscode-sfdx-hardis](#vscode-sfdx-hardis)             | VS Code extension embedding `sfdx-hardis` for GUI workflows          | [![Open VSX Downloads](https://img.shields.io/open-vsx/dt/NicolasVuillamy/vscode-sfdx-hardis?label=installs)](https://open-vsx.org/extension/NicolasVuillamy/vscode-sfdx-hardis) |
| [npm-groovy-lint](#npm-groovy-lint)                   | Groovy linter, formatter and auto-fixer                              | [![Downloads/week](https://img.shields.io/npm/dw/npm-groovy-lint.svg)](https://npmjs.org/package/npm-groovy-lint)                                                                |
| [vscode-groovy-lint](#vscode-groovy-lint)             | VS Code extension wrapping `npm-groovy-lint`                         | [![Open VSX Downloads](https://img.shields.io/open-vsx/dt/NicolasVuillamy/vscode-groovy-lint?label=installs)](https://open-vsx.org/extension/NicolasVuillamy/vscode-groovy-lint) |
| [java-caller](#java-caller)                           | Library to deliver and execute Java apps from Node/npm               | [![Downloads/week](https://img.shields.io/npm/dw/java-caller.svg)](https://www.npmjs.com/package/java-caller)                                                                    |
| [njre](#njre)                                         | Library to install and use a Java runtime (JRE or JDK) from Node/npm | [![Downloads/week](https://img.shields.io/npm/dw/njre.svg)](https://www.npmjs.com/package/njre)                                                                                  |
| [node-sarif-builder](#node-sarif-builder)             | Module to build SARIF logs in JavaScript/TypeScript apps             | [![Downloads/week](https://img.shields.io/npm/dw/node-sarif-builder.svg)](https://npmjs.org/package/node-sarif-builder)                                                          |
| [markdown-table-formatter](#markdown-table-formatter) | Utility to automatically format markdown tables                      | [![Downloads/week](https://img.shields.io/npm/dw/markdown-table-formatter.svg)](https://npmjs.org/package/markdown-table-formatter)                                              |
| [github-dependents-info](#github-dependents-info)     | Collect info about repo dependents; outputs JSON, markdown and badge | [![PyPI - Downloads](https://img.shields.io/pypi/dm/github-dependents-info)](https://pypi.org/project/github-dependents-info/)                                                   |

I also contribute to many others :)

---

### [MegaLinter](https://github.com/oxsecurity/megalinter)

[![MegaLinter Banner](https://github.com/oxsecurity/megalinter/raw/main/docs/assets/images/megalinter-banner.png)](https://megalinter.io)

![GitHub release](https://img.shields.io/github/v/release/megalinter/megalinter?sort=semver)
[![Docker Pulls](https://img.shields.io/badge/docker%20pulls-30.6M-blue)](https://megalinter.io/latest/flavors/)
[![Downloads/week](https://img.shields.io/npm/dw/mega-linter-runner.svg)](https://npmjs.org/package/mega-linter-runner)
[![GitHub stars](https://img.shields.io/github/stars/megalinter/megalinter?cacheSeconds=3600)](https://github.com/megalinter/megalinter/stargazers/)
[![GitHub contributors](https://img.shields.io/github/contributors/oxsecurity/megalinter.svg)](https://gitHub.com/oxsecurity/megalinter/graphs/contributors/)
[![Used by](https://img.shields.io/static/v1?label=Used%20by&message=6541&color=informational&logo=slickpic)](https://github.com/oxsecurity/megalinter/blob/main/docs/used-by-stats.md)
[![MegaLinter](https://github.com/oxsecurity/megalinter/actions/workflows/mega-linter.yml/badge.svg?branch=main)](https://github.com/oxsecurity/megalinter/actions/workflows/mega-linter.yml?query=branch%3Amain)

MegaLinter is an **Open-Source** tool for **CI/CD workflows** that analyzes the **consistency of your code**, **IAC**, **configuration**, and **scripts** in your repository sources, to **ensure all your projects sources are clean and formatted** whatever IDE/toolbox is used by their developers, powered by [**OX Security**](https://www.ox.security/?ref=megalinter).

Supporting [**66** languages](https://megalinter.io/latest/supported-linters/#languages), [**22** formats](https://megalinter.io/latest/supported-linters/#formats), [**20** tooling formats](https://megalinter.io/latest/supported-linters/#tooling-formats) and **ready to use out of the box**, as a GitHub action or any CI system **highly configurable** and **free for all uses**.

- Online documentation: <https://megalinter.io/>
- Repository: <https://github.com/oxsecurity/megalinter>

---

### [sfdx-hardis](https://github.com/hardisgroupcom/sfdx-hardis)

[![sfdx-hardis Banner](https://raw.githubusercontent.com/hardisgroupcom/sfdx-hardis/main/docs/assets/images/sfdx-hardis-banner.png)](https://sfdx-hardis.cloudity.com)

[![Version](https://img.shields.io/npm/v/sfdx-hardis.svg)](https://npmjs.org/package/sfdx-hardis)
[![Downloads/week](https://img.shields.io/npm/dw/sfdx-hardis.svg)](https://npmjs.org/package/sfdx-hardis)
[![Downloads/total](https://img.shields.io/npm/dt/sfdx-hardis.svg)](https://npmjs.org/package/sfdx-hardis)
[![Docker Pulls](https://img.shields.io/badge/Docker%20Pulls-408.9k-blue)](https://hub.docker.com/r/hardisgroupcom/sfdx-hardis/tags)
[![GitHub stars](https://img.shields.io/github/stars/hardisgroupcom/sfdx-hardis?cacheSeconds=3600)](https://github.com/hardisgroupcom/sfdx-hardis/stargazers/)
[![GitHub contributors](https://img.shields.io/github/contributors/hardisgroupcom/sfdx-hardis.svg)](https://gitHub.com/hardisgroupcom/sfdx-hardis/graphs/contributors/)
[![MegaLinter](https://github.com/hardisgroupcom/sfdx-hardis/actions/workflows/mega-linter.yml/badge.svg?branch=main)](https://github.com/hardisgroupcom/sfdx-hardis/actions/workflows/mega-linter.yml?query=branch%3Amain)

Salesforce DX plugin with lots of useful commands allowing to:

- Do with simple commands what could be done manually in minutes/hours
- [Define a complete CI/CD Pipeline for your Salesforce project](https://sfdx-hardis.cloudity.com/salesforce-ci-cd-home/)
- [Backup Metadatas and monitor any Salesforce org](https://sfdx-hardis.cloudity.com/salesforce-monitoring-home/)

References:

- Online documentation: <https://hardisgroupcom.github.io/sfdx-hardis/>
- Repository: <https://github.com/hardisgroupcom/sfdx-hardis>

---

### [vscode-sfdx-hardis](https://github.com/hardisgroupcom/vscode-sfdx-hardis)

[![SFDX Hardis for VS Code](https://github.com/hardisgroupcom/sfdx-hardis/raw/main/docs/assets/images/vscode-extension-collage.png)](https://marketplace.visualstudio.com/items?itemName=NicolasVuillamy.vscode-sfdx-hardis)

[![Visual Studio Marketplace Version](https://img.shields.io/github/v/release/hardisgroupcom/vscode-sfdx-hardis?label=VS%20Marketplace&color=blue)](https://marketplace.visualstudio.com/items?itemName=NicolasVuillamy.vscode-sfdx-hardis)
[![Visual Studio Marketplace Installs](https://img.shields.io/badge/VS%20Code%20installs-16.0k-blue)](https://marketplace.visualstudio.com/items?itemName=NicolasVuillamy.vscode-sfdx-hardis)
[![Open VSX Downloads](https://img.shields.io/open-vsx/dt/NicolasVuillamy/vscode-sfdx-hardis?label=Open%20VSX%20installs)](https://open-vsx.org/extension/NicolasVuillamy/vscode-sfdx-hardis)
[![Mega-Linter](https://github.com/hardisgroupcom/vscode-sfdx-hardis/actions/workflows/mega-linter.yml/badge.svg?branch=main)](https://github.com/hardisgroupcom/vscode-sfdx-hardis/actions/workflows/mega-linter.yml?query=branch%3Amain)
[![GitHub stars](https://img.shields.io/github/stars/hardisgroupcom/vscode-sfdx-hardis?label=stars&cacheSeconds=3600)](https://github.com/hardisgroupcom/vscode-sfdx-hardis/stargazers/)

[Visual Studio Code Extension](https://marketplace.visualstudio.com/items?itemName=NicolasVuillamy.vscode-sfdx-hardis) embedding sfdx-hardis but also other plugins, aiming to allow developers but also admins to work with clicks and not command lines

- Repository: <https://github.com/hardisgroupcom/vscode-sfdx-hardis>

---

### [npm-groovy-lint](https://nvuillam.github.io/npm-groovy-lint/)

[![Version](https://img.shields.io/npm/v/npm-groovy-lint.svg)](https://npmjs.org/package/npm-groovy-lint)
[![Downloads/week](https://img.shields.io/npm/dw/npm-groovy-lint.svg)](https://npmjs.org/package/npm-groovy-lint)
[![Downloads/total](https://img.shields.io/npm/dt/npm-groovy-lint.svg)](https://npmjs.org/package/npm-groovy-lint)
[![Mega-Linter](https://github.com/nvuillam/npm-groovy-lint/actions/workflows/mega-linter.yml/badge.svg?branch=main)](https://github.com/nvuillam/npm-groovy-lint/actions/workflows/mega-linter.yml)
[![GitHub stars](https://img.shields.io/github/stars/nvuillam/npm-groovy-lint?label=stars&cacheSeconds=3600)](https://github.com/nvuillam/npm-groovy-lint/stargazers/)
[![Docker Pulls](https://img.shields.io/docker/pulls/nvuillam/npm-groovy-lint)](https://hub.docker.com/r/nvuillam/npm-groovy-lint)
[![Used by](https://img.shields.io/static/v1?label=Used%20by&message=73&color=informational&logo=slickpic)](https://github.com/nvuillam/npm-groovy-lint/blob/main/docs/github-dependents-info.md)

Groovy linter, formatter and auto-fixer

- Online documentation: <https://nvuillam.github.io/npm-groovy-lint/>
- Repository: <https://github.com/nvuillam/npm-groovy-lint/>

---

### [vscode-groovy-lint](https://github.com/nvuillam/vscode-groovy-lint/)

[![Visual Studio Marketplace Version](https://img.shields.io/github/v/release/nvuillam/vscode-groovy-lint?label=VS%20Marketplace&color=blue)](https://marketplace.visualstudio.com/items?itemName=NicolasVuillamy.vscode-groovy-lint)
[![Open VSX Downloads](https://img.shields.io/open-vsx/dt/NicolasVuillamy/vscode-groovy-lint?label=Open%20VSX%20installs)](https://open-vsx.org/extension/NicolasVuillamy/vscode-groovy-lint)
[![Mega-Linter](https://github.com/nvuillam/vscode-groovy-lint/actions/workflows/mega-linter.yml/badge.svg?branch=main)](https://github.com/nvuillam/vscode-groovy-lint/actions/workflows/mega-linter.yml?query=branch%3Amain)
[![GitHub stars](https://img.shields.io/github/stars/nvuillam/vscode-groovy-lint?label=stars&cacheSeconds=3600)](https://github.com/nvuillam/vscode-groovy-lint/stargazers/)

[Visual Studio Code Extension](https://marketplace.visualstudio.com/items?itemName=NicolasVuillamy.vscode-groovy-lint) embedding npm-groovy-lint

- Online documentation: <https://nvuillam.github.io/vscode-groovy-lint/>
- Repository: <https://github.com/nvuillam/vscode-groovy-lint/>

---

### [java-caller](https://github.com/nvuillam/node-java-caller/)

[![Version](https://img.shields.io/npm/v/java-caller.svg)](https://www.npmjs.com/package/java-caller)
[![Downloads/week](https://img.shields.io/npm/dw/java-caller.svg)](https://npmjs.org/package/java-caller)
[![Downloads/total](https://img.shields.io/npm/dt/java-caller.svg)](https://npmjs.org/package/java-caller)
[![Used by](https://img.shields.io/static/v1?label=Used%20by&message=190&color=informational&logo=slickpic)](https://github.com/nvuillam/node-java-caller/blob/main/docs/github-dependents-info.md)
[![Mega-Linter](https://github.com/nvuillam/node-java-caller/actions/workflows/mega-linter.yml/badge.svg?branch=main)](https://github.com/nvuillam/node-java-caller/actions/workflows/mega-linter.yml?query=branch%3Amain)
[![GitHub stars](https://img.shields.io/github/stars/nvuillam/node-java-caller?label=stars&cacheSeconds=3600)](https://GitHub.com/nvuillam/node-java-caller/stargazers/)

Library to easily deliver and execute java applications using node/npm

- Repository: <https://github.com/nvuillam/node-java-caller/>

---

### [njre](https://github.com/nvuillam/njre)

[![Version](https://img.shields.io/npm/v/njre.svg)](https://www.npmjs.com/package/njre)
[![Downloads/week](https://img.shields.io/npm/dw/njre.svg)](https://npmjs.org/package/njre)
[![Downloads/total](https://img.shields.io/npm/dt/njre.svg)](https://npmjs.org/package/njre)
[![Used by](https://img.shields.io/static/v1?label=Used%20by&message=1033&color=informational&logo=slickpic)](https://github.com/nvuillam/njre/blob/main/docs/github-dependents-info.md)
[![Mega-Linter](https://github.com/nvuillam/njre/actions/workflows/mega-linter.yml/badge.svg?branch=main)](https://github.com/nvuillam/njre/actions/workflows/mega-linter.yml?query=branch%3Amain)
[![GitHub stars](https://img.shields.io/github/stars/nvuillam/njre?label=stars&cacheSeconds=3600)](https://github.com/nvuillam/njre/stargazers/)

Library to easily install and use a Java runtime (JRE or JDK) from a Node application, used by [java-caller](#java-caller)

- Repository: <https://github.com/nvuillam/njre>

---

### [node-sarif-builder](https://github.com/nvuillam/node-sarif-builder)

[![Version](https://img.shields.io/npm/v/node-sarif-builder.svg)](https://npmjs.org/package/node-sarif-builder)
[![Downloads/week](https://img.shields.io/npm/dw/node-sarif-builder.svg)](https://npmjs.org/package/node-sarif-builder)
[![Downloads/total](https://img.shields.io/npm/dt/node-sarif-builder.svg)](https://npmjs.org/package/node-sarif-builder)
[![Used by](https://img.shields.io/static/v1?label=Used%20by&message=12777&color=informational&logo=slickpic)](https://github.com/nvuillam/node-sarif-builder/blob/main/docs/github-dependents-info.md)
[![MegaLinter](https://github.com/nvuillam/node-sarif-builder/actions/workflows/mega-linter.yml/badge.svg?branch=main)](https://github.com/nvuillam/node-sarif-builder/actions/workflows/mega-linter.yml?query=branch%3Amain)
[![GitHub stars](https://img.shields.io/github/stars/nvuillam/node-sarif-builder?label=stars&cacheSeconds=3600)](https://github.com/nvuillam/node-sarif-builder/stargazers/)

Module to easily build SARIF logs within a javascript / typescript application

- Repository: <https://github.com/nvuillam/node-sarif-builder>

---

### [markdown-table-formatter](https://github.com/nvuillam/markdown-table-formatter)

[![](https://raw.githubusercontent.com/nvuillam/markdown-table-formatter/master/docs/assets/images/banner.jpg)](https://github.com/nvuillam/markdown-table-formatter)

[![Version](https://img.shields.io/npm/v/markdown-table-formatter.svg)](https://npmjs.org/package/markdown-table-formatter)
[![Downloads/week](https://img.shields.io/npm/dw/markdown-table-formatter.svg)](https://npmjs.org/package/markdown-table-formatter)
[![Downloads/total](https://img.shields.io/npm/dt/markdown-table-formatter.svg)](https://npmjs.org/package/markdown-table-formatter)
[![Used by](https://img.shields.io/static/v1?label=Used%20by&message=183&color=informational&logo=slickpic)](https://github.com/nvuillam/markdown-table-formatter/blob/main/docs/github-dependents-info.md)
[![Mega-Linter](https://github.com/nvuillam/markdown-table-formatter/actions/workflows/mega-linter.yml/badge.svg?branch=main)](https://github.com/nvuillam/markdown-table-formatter/actions/workflows/mega-linter.yml?query=branch%3Amain)
[![GitHub stars](https://img.shields.io/github/stars/nvuillam/markdown-table-formatter?label=stars&cacheSeconds=3600)](https://github.com/nvuillam/markdown-table-formatter/stargazers/)

Utility to automatically format markdown tables in files

- Repository: <https://github.com/nvuillam/markdown-table-formatter>

---

### [github-dependents-info](https://github.com/nvuillam/github-dependents-info/)

[![PyPI](https://img.shields.io/pypi/v/github-dependents-info)](https://pypi.org/project/github-dependents-info/)
[![PyPI - Downloads](https://img.shields.io/pypi/dm/github-dependents-info)](https://pypi.org/project/github-dependents-info/)
[![GitHub stars](https://img.shields.io/github/stars/nvuillam/github-dependents-info?cacheSeconds=3600)](https://github.com/nvuillam/github-dependents-info/stargazers/)
[![Used by](https://img.shields.io/static/v1?label=Used%20by&message=58&color=informational&logo=slickpic)](https://github.com/nvuillam/github-dependents-info/blob/main/docs/github-dependents-info.md)
[![Build status](https://github.com/nvuillam/github-dependents-info/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/nvuillam/github-dependents-info/actions/workflows/build.yml?query=branch%3Amain)
[![MegaLinter](https://github.com/nvuillam/github-dependents-info/actions/workflows/mega-linter.yml/badge.svg?branch=main)](https://github.com/nvuillam/github-dependents-info/actions/workflows/mega-linter.yml?query=branch%3Amain)
[![License](https://img.shields.io/github/license/nvuillam/github-dependents-info)](https://github.com/nvuillam/github-dependents-info/blob/master/LICENSE)

Collect information about dependencies between a github repo and other repositories. Results available in JSON, markdown and badge

- Repository: <https://github.com/nvuillam/github-dependents-info/>

---
