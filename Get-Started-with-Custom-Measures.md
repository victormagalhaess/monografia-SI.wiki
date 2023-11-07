# Get Started with Custom Measures

Custom measures allow you to fine-tune the evaluation of static analysis tools and gather precise metrics for your static analysis tool. In this guide, we'll walk you through the steps to set up and use custom measures using the provided Docker configuration and scripts.
The preconfigured measure tools here use the container orchestration tools to run the desired static analysis tool on the open-source Go project [Tsuru project](https://tsuru.io/), so all tools use the same commom ground for evaluation.

## Prerequisites

Before you begin, ensure that you have the following prerequisites installed:

- [Docker](https://www.docker.com/get-started)
- [Docker Compose](https://docs.docker.com/compose/install/)
- [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [This repository cloned](https://github.com/victormagalhaess/monografia-SI)

## Configuring Custom Measures

To create custom measures, you can use the provided Docker configuration and scripts located in the [measures/config](https://github.com/victormagalhaess/monografia-SI/tree/main/measures/config) directory. This setup allows you to define your own criteria for evaluating static analysis tools.

### Customize the Configuration

1. **Dockerfile**: The `Dockerfile` contains the instructions for building the Docker image. You can modify this file to include any specific dependencies or configurations required for your analysis, but is not required nor recommended for common tools.

2. **docker-compose.yaml**: The `docker-compose.yaml` file defines the services and containers used for the analysis. You can adjust these configurations to fit your needs, but is not required nor recommended for common tools.

3. **entrypoint.sh**: The `entrypoint.sh` script is executed when the container starts. You can edit this script to change the variables:
   - `INSTALL_LINK`: This variable represents the tool installation link and is used for installing the tool using `go install`.
   - `ANALYSIS_COMMAND`: This variable represents the command that will be executed during the analysis. It's typically the command to run the tool, you can refer to the tool you're trying to test documentation for further help!

### Running the Analysis

1. Ensure that you have completed the necessary customizations in the `entrypoint.sh` script.

2. The command defined in `ANALYSIS_COMMAND` is correct.

3. Run the analysis using the customized Docker configuration and scripts to collect the desired metrics, you can run the docker-compose using the following command:

```sh
 docker-compose up
```
> Tip: Do not use the "-d" flag on the docker-compose command, as the container will run detached from the terminal and no output will be visible in an easy way.

Custom measures provide a flexible way to assess the performance and behavior of static analysis tools in your specific use case. With the ability to tailor the analysis to your project and requirements, you can gather valuable insights and make informed decisions.

The output of the measure will be as follow:

```command: %J || user time: %U || system time: %S || real time: %E || total cpu: %P || max memory %M kB```

Where:
   - `j`: Command ran by the test
   - `u`: Time spent by the process in user mode
   - `s`: Time spent by the process in system mode
   - `e`: Total time spent by the process
   - `m`: Maximum memory used by the process in kB
   - `p`: CPU percentage, calculated as 100 * (u + s) / e
   - Note that the CPU percentage can exceed 100% and is only used for comparison between tools.

After running your measures, please insert them on the [Measure Results](page) page including the hardware used to run the evaluations!
