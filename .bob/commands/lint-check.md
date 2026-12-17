# /lint-check

Run Checkstyle on the order-service module, then analyse and triage every finding.

## Steps

### 1 — Run Checkstyle

Execute the following command and capture its exit code and console output:

```bash
mvn -f order-service/pom.xml checkstyle:check
```

Report whether the build passed or failed (exit code), and quote any fatal Maven errors verbatim.

### 2 — Get exact rule counts from the XML

After the Maven run (regardless of exit code), execute this shell command to count violations per rule and per severity.  
**Use only the numbers produced by this command. Never estimate or guess counts.**

```bash
python -c "import re,collections as c; x=open('order-service/target/checkstyle-result.xml',encoding='utf-8').read(); [print(n,k) for a in ('severity','source') for k,n in c.Counter(re.findall(a+'=.([A-Za-z0-9_.]+)',x)).most_common()]"
```

If this command fails, report the error and stop. Do not count manually.

If the XML file does not exist after the Maven run, state that explicitly and stop.

### 3 — Read the full XML

Read the file `order-service/target/checkstyle-result.xml` to get file names, line numbers, messages, and severities for every `<error>` element.

### 4 — Report findings

Produce a structured report with the following sections.

#### 4a — Summary table (Checkstyle reported)

A table of every violated rule, its severity, and the **exact** violation count from step 2.  
Label this section clearly as **"Checkstyle findings"** so it is never confused with your own analysis.

| Rule (source) | Severity | Count |
|---|---|---|
| … | … | … |

#### 4b — Fix-first items

List the **most important violations by real impact** (security > reliability > maintainability > style), not by count.  
For each item provide:

- **Rule name** — the short name after the last `.` in the source attribute
- **Exact count** — from the shell output in step 2
- **What it means** — one sentence description of the rule
- **Concrete remediation** — a specific, actionable fix (e.g. exact code pattern to apply, not just "fix the style")
- **Example location** — file and line from the XML where a representative violation appears

#### 4c — Your own observations (clearly separated)

After reporting Checkstyle findings, add a separate section headed  
**"Additional observations (Bob)"**.

Here you may note patterns you observed while reading the XML or the source — for example, clusters of violations in one class, structural issues, or opportunities the Checkstyle rules do not cover.  
Make it unambiguous that this section reflects your own analysis, not Checkstyle output.

### 5 — Remediation priority

Close with a numbered **"Recommended fix order"** list. Order by real impact (security > reliability > maintainability > style), not by count. Many findings with one root cause count as one item.
