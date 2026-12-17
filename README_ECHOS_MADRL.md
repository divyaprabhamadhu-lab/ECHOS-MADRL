# ECHOS-MADRL: Energy–Cost Heterogeneity Optimized Scheduling using Multi-Agent Deep Reinforcement Learning

## 1. Project Overview

ECHOS-MADRL is a research framework for energy- and cost-efficient scheduling of scientific workflows in heterogeneous multi-core CPU–GPU edge–cloud environments.

The framework is intended to investigate DAG-based scientific workflows while considering execution time (makespan), energy consumption, operational cost, and reliability. The research evaluates workflow scheduling using the CyberShake and Inspiral benchmarks.

The accompanying Java source supplied with this repository is:

`CloudMultiCoreWorkflowEnergyOptOptAlg3_ERU.java`

It configures and runs a CloudSim-based workflow simulation with heterogeneous host parameters, CPU/GPU-enabled CloudSim components, DVFS-related settings, power models, VM allocation, and CSV/log output.

The repository contains the actual multi-agent learning, agent coordination, state/action, and reward implementation used in the paper.

## 2. Research Objectives

The project investigates the following scheduling objectives:

- Reduce workflow makespan.
- Reduce computational energy consumption through energy-aware resource management and DVFS-related configuration.
- Reduce operational cost in heterogeneous computing environments.
- Improve workflow execution reliability.
- Support CPU–GPU resource heterogeneity and multi-core host configurations.

## 3. Workflow Benchmarks

The simulation source currently points to the CyberShake DAX file:

`config/dax/CyberShake_30.xml`

The paper also reports evaluation using the Inspiral workflow. Add the corresponding Inspiral DAX file to the repository before running that experiment.

Suggested directory layout:

```text
ECHOS-MADRL/
├── README.md
├── src/
│   └── pi/
│       └── cloudworkflowopt/
│           └── executions/
│               └── dvfsopt/
│                   └── CloudMultiCoreWorkflowEnergyOptOptAlg3_ERU.java
├── config/
│   └── dax/
│       ├── CyberShake_30.xml
│       └── Inspiral_30.xml


## 4. Software Requirements

Install and configure the following:

- Java Development Kit (JDK): use the version supported by the CloudSim-derived project and its dependencies.
- An IDE such as Eclipse or IntelliJ IDEA, or a compatible command-line Java build environment.
- The project's CloudSim-based workflow simulation framework.
- The GPU-enabled CloudSim components imported by the source.
- The project-specific `pi.cloudschedular` and `pi.cloudworkflowopt` packages.
- The DAX workflow input files for the experiments.
- Any third-party libraries required by the complete project (for example, the source imports `de.vandermeer.asciitable.AsciiTable`).

Do not assume that installing standard CloudSim alone is sufficient. The source uses custom packages and GPU-related classes that must be available in the project classpath.

## 5. Prepare the Project

1. Clone or download the complete ECHOS-MADRL repository.
2. Import the project into Eclipse/IntelliJ, or configure its existing build file if the project uses Maven or Gradle.
3. Add all required project modules and JAR dependencies to the build path.
4. Preserve the Java package structure. The supplied source declares:

   `pi.cloudworkflowopt.executions.dvfsopt`

5. Place the CyberShake DAX file at:

   `config/dax/CyberShake_30.xml`

6. Place the Inspiral DAX file in the same directory when preparing the Inspiral experiment.
7. Set the process working directory to the repository root, because the source resolves the DAX path using `System.getProperty("user.dir")`.

## 6. Important Source-Code Checks Before Compilation

Please check the following items in the supplied source before attempting to run it:

### 6.1 Declare `num_user`

The source calls:

```java
CloudSim.init(num_user, calendar, trace_flag);
```

However, `num_user` is not declared in the supplied Java file. Define it consistently with the intended simulation setup. For a single-user simulation, for example, add the following class-level declaration if that matches your experiment:

```java
private static int num_user = 1;
```

### 6.2 Configure the DAX path

The current source selects `CyberShake_30.xml` in both branches of its `args[0]` condition. Thus, passing another workflow name does not currently select an Inspiral file.

For an Inspiral experiment, update the DAX path in the source to point to the actual Inspiral DAX file, or revise the argument-handling logic to accept a validated DAX path.

### 6.3 Check output paths

The source constructs log and CSV paths using Windows-style backslash separators. If running on Linux or macOS, replace these path constructions with portable paths using `java.nio.file.Path` and `Paths.get(...)`, or an equivalent platform-independent approach.

### 6.4 Check all project dependencies

Resolve all imports from the custom workflow scheduler, CloudSim-derived simulator, GPU extension, and third-party libraries. The repository should include the required source modules or clear instructions for obtaining compatible dependencies.

## 8. Running the Simulation

### Option A: Run using Eclipse or IntelliJ IDEA

1. Import the complete project.
2. Configure the JDK supported by the project.
3. Resolve all build-path dependencies.
4. Set the working directory to the repository root.
5. Confirm that the configured DAX file exists.
6. Locate the class:

   `pi.cloudworkflowopt.executions.dvfsopt.CloudMultiCoreWorkflowEnergyOptOptAlg3_ERU`

7. Run its `main()` method.

### Option B: Run from the command line

After compiling the complete project and configuring the dependency classpath, run the main class using the project's compiled output directory and required JAR files.

Illustrative command:

```bash
java -cp "target/classes:lib/*" \
  pi.cloudworkflowopt.executions.dvfsopt.CloudMultiCoreWorkflowEnergyOptOptAlg3_ERU
```

On Windows, use the platform-specific classpath separator (`;`) instead of `:`.

The command above is a template, not a verified build command. Replace `target/classes` and `lib/*` with the actual output and dependency locations in your project. If your project uses Maven or Gradle, prefer its configured run task.

### Scheduling argument behavior in the supplied source

The first argument does not currently change the DAX file: both branches select `CyberShake_30.xml`. Do not use command-line arguments to claim that CyberShake and Inspiral are both selectable until this code is updated.

## 8. Generated Outputs

The supplied Java entry point attempts to generate:

- A timestamped `.log` file containing simulation output.
- A timestamped `.csv` file through `CloudResExptCsv`.

The output files are created relative to the Java process working directory. Confirm the output directory and write permissions before running experiments.

## 9. Performance Metrics

The research evaluates the scheduling framework using:

| Metric | Description |
|---|---|
| Makespan | Total workflow execution time |
| Energy consumption | Energy used during workflow execution |
| Operational cost | Resource-related execution cost |
| Reliability | Successful and dependable workflow execution |

Use the same workload, resource configuration, random seeds (where applicable), and measurement definitions across competing methods. For reproducibility, document the number of independent runs and report the aggregation method used for every result.

## 10. Reproducibility Guidelines

To reproduce the experiments reported in the paper:

1. Use the same workflow benchmark versions and DAX files.
2. Use the same host and VM configuration.
3. Keep the DVFS levels and power-model parameters consistent.
4. Use the same scheduling policy and algorithm configuration as the experiment being reproduced.
5. Run each experiment for the stated number of independent repetitions.
6. Retain raw CSV and log files.
7. Calculate makespan, energy, cost, and reliability using consistent definitions.
8. Report mean and variability statistics where appropriate.
9. Record the software versions, machine configuration, and any source-code modifications.

Do not compare results generated with different workflow sizes, resource configurations, or energy models without clearly identifying those differences.

## 11. Research Publication

**Title:** Multi-Agent Deep Reinforcement Learning for Energy and Cost-Efficient Workflow Scheduling in Multi-Core Edge-Cloud Heterogeneous Environments

**Proposed framework:** Energy–Cost Heterogeneity Optimized Scheduling using Multi-Agent Deep Reinforcement Learning (ECHOS-MADRL)

**Workflow benchmarks:** CyberShake and Inspiral

**Reported outcomes in the manuscript abstract:** approximately 20% makespan improvement, 24% energy reduction, up to 25% cost savings, and 8% reliability improvement. These are manuscript-reported results; users should consult the paper's experimental tables and complete implementation for the exact baseline, workload, and calculation details.

## 12. Limitations of the Uploaded Source File

The supplied source file is one Java class, not the complete repository. In particular:

- It imports project-specific simulator and workflow packages.
- It imports GPU-enabled CloudSim classes.
- It requires external DAX workflow files.
- The `num_user` variable must be declared or supplied by the complete project.
- The current DAX selection logic always points to the CyberShake file.
- The supplied file alone does not expose enough code to verify the complete multi-agent deep reinforcement learning algorithm or all results in the manuscript.

For a complete public release, upload the remaining source files, dependency/build configuration, DAX inputs (subject to their licenses), and experiment scripts. Include a license and citation instructions where appropriate.

## 13. Citation

If you use this code or reproduce the experiments, cite the associated research article:

Divyaprabha K. N., Radha D., and Minal Moharir, “Multi-Agent Deep Reinforcement Learning for Energy and Cost-Efficient Workflow Scheduling in Multi-Core Edge-Cloud Heterogeneous Environments,” [Under review in IEEE access journal, volume, issue, pages, year, and DOI when available].

---

## Contact

**Corresponding author:** Minal Moharir  
**Email:** minalmoharir@rvce.edu.in
