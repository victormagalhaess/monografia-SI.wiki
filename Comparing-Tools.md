# Comparison of Static Analysis Tools

In this section, we present a comprehensive comparison of various static analysis tools for the Go programming language. The tools are evaluated based on a set of criteria and measures to help you understand their performance and capabilities. 

The crude results of the original measurements are available [here](https://github.com/victormagalhaess/monografia-SI/tree/main/measures/results).

## Comparative Analysis

Here is a detailed comparison of the static analysis tools, the quantitative values of starts and forks change constantly, so they may be outdated. We're thinking of a way of automating this task. Feel free to edit the table to include your own measures in a new column. If you're unable to find if a tool matches some Criteria, fill the column with a `-` (dash).

| Criteria                   | [Chronos](https://github.com/amit-davidson/Chronos) | [gokart](https://github.com/praetorian-inc/gokart) | [goreporter](https://github.com/qax-os/goreporter) | [govulncheck](https://github.com/golang/govulncheck-action) | [prealloc](https://github.com/alexkohler/prealloc) | [revive](https://github.com/mgechev/revive) | [Staticcheck](https://github.com/dominikh/go-tools) |
| -------------------------- | ------- | ------ | ---------- | ------------ | -------- | ------ | ----------- |
| Race conditions            | Yes     | No     | No         | No           | No       | Yes    | Yes         |
| Coding Style              | No      | No     | Yes        | No           | No       | Yes    | Yes         |
| Typing                    | No      | No     | Yes        | No           | No       | Yes    | Yes         |
| Return Order              | No      | No     | Yes        | No           | Yes      | Yes    | No          |
| Strings                   | No      | Yes    | Yes        | No           | No       | Yes    | Yes         |
| Memory Leaks              | No      | Yes    | Yes        | No           | No       | Yes    | Yes         |
| Uninitialized Variables    | No      | No     | Yes        | No           | Yes      | Yes    | Yes         |
| Non-termination           | Yes     | No     | No         | No           | No       | Yes    | Yes         |
| Extensible                | No      | Yes    | No         | Yes          | No       | Yes    | No          |
| Metrics                   | No      | No     | Yes        | No           | No       | Yes    | No          |
| Vulnerabilities           | No      | Yes    | No         | Yes          | No       | No     | No          |
| Security Risks            | No      | Yes    | Yes        | Yes          | Yes      | Yes    | No          |
| Naming Conventions        | No      | No     | Yes        | No           | No       | Yes    | Yes         |
| Performance               | No      | No     | Yes        | No           | Yes      | Yes    | Yes         |
| Concurrency               | Yes     | No     | No         | No           | No       | Yes    | Yes         |
| Go Version                | >= 1.15 | >= 1.19| >= 1.6     | >= 1.18      | >= 1.15 | >= 1.19| >= 1.19    |
| Github Stars              | 408     | 2100   | 3100      | 318          | 546     | 4400   | 5600       |
| Github Forks              | 14      | 143    | 319       | 53           | 24      | 268    | 389        |
| Execution Time            | 8.24s   | 20.37s | 15.73s    | 3.82s       | 0.1s    | 0.27s  | 5.41s      |
| RAM Usage (max)           | 1568kB  | 338kB  | 99kB      | 711kB       | 10kB    | 36kB   | 192kB      |
| CPU Usage (%)              | 259%    | 92%    | 40%      | 263%        | 34%    | 76%    | 251%      |
| Processor | Ampere Altra 3GHz | Ampere Altra 3GHz | Ampere Altra 3GHz | Ampere Altra 3GHz | Ampere Altra 3GHz | Ampere Altra 3GHz | Ampere Altra 3GHz | 
| RAM | 4GB |  4GB | 4GB | 4GB | 4GB | 4GB | 4GB |
| OS | Ubuntu 20.04 | Ubuntu 20.04 |Ubuntu 20.04 |Ubuntu 20.04 |Ubuntu 20.04 |Ubuntu 20.04 |Ubuntu 20.04 |

The comparison table provides a detailed analysis of each tool's features and performance, which can help you make an informed decision when choosing a static analysis tool for your Go projects.
