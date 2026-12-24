# github-actions-lab

# GitHub Actions Lab: Workflow vs Job vs Step

## 📌 Introduction

This repository contains a hands-on lab to understand the basic concepts of **GitHub Actions**, including workflows, jobs, steps, and job dependencies.

The purpose of this lab is to learn how GitHub Actions automates tasks using YAML workflow files and how jobs can run independently or depend on other jobs.

## 🎯 Objectives

By completing this lab, I learned how to:

- Create a GitHub repository.
- Set up a GitHub Actions workflow.
- Understand the difference between a workflow, job, and step.
- Configure multiple jobs in a workflow.
- Observe jobs running in parallel.
- Use the `needs` keyword to create job dependencies.
- Monitor workflow execution using the GitHub Actions tab.

## 📂 Repository Structure

```text
github-actions-lab/
│
├── .github/
│   └── workflows/
│       └── lab-actions.yml
│
└── README.md
```

## 🛠️ Part A: Repository Setup

1. Created a new public GitHub repository named `github-actions-lab`.
2. Added a `README.md` file.
3. Created the `.github/workflows/` directory.
4. Created a workflow file named `lab-actions.yml`.

## ⚙️ Part B: Create the First Workflow

The workflow is named **Workflow vs Job vs Step Lab** and is triggered whenever code is pushed to the repository.

### Workflow Configuration

The workflow contains two jobs:

- **job-one:** Contains two steps that print messages.
- **job-two:** Contains one step that prints a message.

Initially, both jobs run independently and can execute in parallel.

### YAML Configuration

```yaml
name: Workflow vs Job vs Step Lab

on: push

jobs:
  job-one:
    runs-on: ubuntu-latest
    steps:
      - name: Step 1 - Print message
        run: echo "This is Step 1 in Job One"

      - name: Step 2 - Print another message
        run: echo "This is Step 2 in Job One"

  job-two:
    runs-on: ubuntu-latest
    steps:
      - name: Step 1 - Print message
        run: echo "This is Step 1 in Job Two"
```

## 🔍 Part C: Observe the Execution

After committing and pushing the workflow file, I navigated to the **Actions** tab in GitHub to observe the workflow execution.

### Observations

- The workflow name appeared as `Workflow vs Job vs Step Lab`.
- Two jobs were executed: `job-one` and `job-two`.
- Both jobs could run in parallel because there was no dependency between them.
- Steps inside each job executed sequentially, from top to bottom.

## 🔗 Part D: Add Job Dependency

Next, I modified the workflow to make `job-two` depend on `job-one`.

I added the `needs: job-one` keyword under `job-two`.

### Updated YAML Configuration

```yaml
name: Workflow vs Job vs Step Lab

on: push

jobs:
  job-one:
    runs-on: ubuntu-latest
    steps:
      - name: Step 1 - Print message
        run: echo "This is Step 1 in Job One"

      - name: Step 2 - Print another message
        run: echo "This is Step 2 in Job One"

  job-two:
    needs: job-one
    runs-on: ubuntu-latest
    steps:
      - name: Step 1 - Print message
        run: echo "Job Two runs after Job One"
```

After updating the file, I committed and pushed the changes to GitHub.

## 📊 Part E: Compare Results

After adding the job dependency, I observed a different execution sequence.

| Before adding `needs` | After adding `needs` |
|---|---|
| Both jobs run in parallel. | `job-one` runs first. |
| No dependency exists. | `job-two` depends on `job-one`. |
| Jobs execute independently. | `job-two` waits for `job-one` to finish successfully. |

### Execution Flow

**Before adding job dependency:**

```text
       Workflow
          |
     +----+----+
     |         |
  Job One   Job Two
     |         |
   Step 1    Step 1
     |
   Step 2
```

**After adding job dependency:**

```text
       Workflow
          |
        Job One
          |
        Step 1
          |
        Step 2
          |
        Job Two
          |
        Step 1
```

## 📚 Key Learnings

Through this lab, I understood the following concepts:

1. **Workflow:** The complete automated process defined in a YAML file.
2. **Job:** A group of steps that execute on the same runner.
3. **Step:** An individual task or command executed within a job.
4. **Parallel Execution:** Jobs without dependencies can run at the same time.
5. **Job Dependency:** The `needs` keyword controls the execution order between jobs.

## 📸 Screenshots

Screenshots of the GitHub Actions execution will be added below as evidence of completing this lab.

### 1. Workflow Execution Page



### 2. Job Execution View (Parallel Execution)

_Add screenshot showing both jobs running independently here._

### 3. Job Execution View (With Dependency)



## 📖 References

- [GitHub Actions Tutorial – MyTutorial GitHub Action](https://github.com/zhamri/MyTutorial-GitHubAction/wiki)

---


**Topic:** GitHub Actions – Workflow vs Job vs Step

**Repository:** `github-actions-lab`
