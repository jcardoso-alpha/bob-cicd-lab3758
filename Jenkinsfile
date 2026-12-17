// ═══════════════════════════════════════════════════════════════════
// Base Pipeline (Jenkinsfile)
//
// Starting point for the workshop. Provisions a Kubernetes
// agent pod with three containers — build-tools (Maven + JDK17),
// oc-tools (OpenShift CLI), and bob (IBM Bob CLI) — sharing a
// workspace-volume emptyDir mounted at /workspace on all three,
// with HOME set to /workspace so Bob can read .bob/custom_modes.yaml
// from the checkout.
//
// This file has a single Checkout stage. Each lab adds one more
// stage beneath it; see labs/LAB<N>_*.md for instructions.
//
// Before running: if your OpenShift project is NOT named `jenkins`,
// update the `bob` container image URL below.
// ═══════════════════════════════════════════════════════════════════
pipeline {
    // ── Adaptación para Jenkins local (jcardoso, 2026-12-01) ─────────
    //    El lab original usa `agent { kubernetes { yaml ... } }`: un pod en
    //    OpenShift con contenedores build-tools / oc-tools / lint-tools / bob.
    //    Este Jenkins corre en Windows sin Kubernetes, así que el pipeline
    //    se ejecuta en el propio equipo (built-in node). Maven, Java y Bob CLI
    //    están instalados localmente y `sh` lo da Git for Windows.
    //    El bloque original está en la rama `main` y en solution/Jenkinsfile.*
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo "=== Checking out repository ==="
                checkout scm

                echo "=== Verifying workspace contents ==="
                sh '''
                    echo "Current directory: $(pwd)"
                    echo "Workspace contents:"
                    ls -la
                '''
            }
        }

        // ── Lab 1: PR / Git Diff Review ──────────────────────────
        stage('PR Review') {
            options {
                timeout(time: 5, unit: 'MINUTES')
            }
            steps {
                script {
                    echo '════════════════════════════════════════════════════════'
                    echo '  Bob — PR Review'
                    echo '════════════════════════════════════════════════════════'

                    catchError(buildResult: 'UNSTABLE', stageResult: 'FAILURE') {
                        // Compute diff against origin/main and write to a relative path
                        // so Bob can read it from its working directory.
                        sh '''
                            rm -f bob-pr-review.md .bob-prompt-*.txt
                            git diff origin/main...HEAD > git-diff.txt || : > git-diff.txt
                        '''

                        def analysis = askBob(
                            'Read git-diff.txt and produce the senior-developer PR overview.',
                            'pipeline-git-diff-overview'
                        )

                        echo analysis
                        writeFile file: 'bob-pr-review.md', text: analysis
                    }

                    echo '════════════════════════════════════════════════════════'
                }
            }
            post {
                always {
                    archiveArtifacts artifacts: 'bob-pr-review.md', allowEmptyArchive: true
                }
            }
        }

        // ── Lab 2: Unit Testing ──────────────────────────────────
        stage('Unit Tests') {
            options {
                timeout(time: 10, unit: 'MINUTES')
            }
            steps {
                script {
                    // Clean up leftovers from any previous build
                    sh '''
                        rm -rf order-service/target/surefire-reports
                        rm -f bob-test-analysis.md
                    '''

                    // Run tests; capture exit code so the pipeline continues
                    def mvnStatus = sh(
                        script: 'cd order-service && mvn test',
                        returnStatus: true
                    )

                    // Publish JUnit results (allowEmptyResults in case tests never ran)
                    def summary = junit(
                        testResults: 'order-service/target/surefire-reports/*.xml',
                        allowEmptyResults: true
                    )

                    if (summary.failCount > 0) {
                        // Tests ran and some failed — ask Bob to analyze them
                        catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE') {
                            def prompt = """\
Analyze the surefire reports under order-service/target/surefire-reports/ \
and the relevant source files under order-service/src/ to identify the root \
cause of each test failure and suggest fixes."""

                            def analysis = askBob(prompt, 'pipeline-test-failure-analyzer')

                            echo '════════════════════════════════════════════════════════'
                            echo '  Bob — Test Failure Analysis'
                            echo '════════════════════════════════════════════════════════'
                            echo analysis
                            echo '════════════════════════════════════════════════════════'

                            writeFile file: 'bob-test-analysis.md', text: analysis
                        }
                    } else if (mvnStatus != 0) {
                        // mvn failed but JUnit found no failed tests (e.g. compilation error)
                        error "mvn test exited with status ${mvnStatus} but no surefire failures were recorded. Check the build log for compilation or configuration errors."
                    }
                }
            }
            post {
                always {
                    archiveArtifacts artifacts: 'bob-test-analysis.md', allowEmptyArchive: true
                }
            }
        }


        // ── Lab 3: Security Scanning ─────────────────────────────
        stage('Security Scan') {
            options {
                timeout(time: 10, unit: 'MINUTES')
            }
            steps {
                script {
                    catchError(buildResult: 'UNSTABLE', stageResult: 'FAILURE') {
                        // Clean up leftovers from any previous build
                        sh '''
                            rm -f order-service/grype-report.json
                            rm -f order-service/grype-report.txt
                            rm -f bob-cve-analysis.md
                        '''

                        // Run Grype — both JSON (for counting) and table (for humans)
                        sh 'cd order-service && grype dir:. -o json=grype-report.json -o table=grype-report.txt'

                        // Echo the human-readable table
                        echo '════════════════════════════════════════════════════════'
                        echo '  Grype Vulnerability Report'
                        echo '════════════════════════════════════════════════════════'
                        echo readFile('order-service/grype-report.txt')
                        echo '════════════════════════════════════════════════════════'

                        // Count by severity using the @NonCPS helper
                        def jsonText = readFile('order-service/grype-report.json')
                        def counts   = countVulnerabilities(jsonText)
                        def critical = counts.critical
                        def high     = counts.high
                        def medium   = counts.medium
                        def total    = critical + high + medium

                        echo "  Critical: ${critical}  High: ${high}  Medium: ${medium}  (total C+H+M: ${total})"

                        if (total > 0) {
                            def prompt = """\
Read order-service/grype-report.txt and order-service/pom.xml. \
Give the risk level, the top vulnerabilities, the exact fix for each, \
and end with a single line containing exactly one word: BLOCK, WARN or PROCEED. \
Plain text, short."""

                            def analysis = askBob(prompt, 'ask')

                            echo '════════════════════════════════════════════════════════'
                            echo '  Bob — CVE Analysis'
                            echo '════════════════════════════════════════════════════════'
                            echo analysis
                            echo '════════════════════════════════════════════════════════'

                            writeFile file: 'bob-cve-analysis.md', text: analysis
                        }

                        if (critical > 0) {
                            unstable("Grype found ${critical} Critical vulnerability(ies).")
                        }
                    }
                }
            }
            post {
                always {
                    archiveArtifacts artifacts: 'order-service/grype-report.json, order-service/grype-report.txt, bob-cve-analysis.md',
                                     allowEmptyArchive: true
                }
            }
        }


        // ── Lab 4: Linting ───────────────────────────────────────
        stage('Run Linters') {
            options {
                timeout(time: 10, unit: 'MINUTES')
            }
            steps {
                script {
                    // ── Clean up leftovers from previous builds ──────────
                    sh '''
                        rm -rf lint-results
                        rm -f order-service/target/checkstyle-result.xml
                        rm -f bob-lint-report.md bob-lint-pr-comment.md
                        mkdir -p lint-results
                    '''

                    // ── Run each linter, capturing exit codes individually ─
                    def csStatus = sh(
                        script: 'mvn -f order-service/pom.xml checkstyle:check',
                        returnStatus: true
                    )
                    if (fileExists('order-service/target/checkstyle-result.xml')) {
                        sh 'cp order-service/target/checkstyle-result.xml lint-results/checkstyle.xml'
                    }

                    def hadoStatus = sh(
                        script: 'hadolint --no-color order-service/Dockerfile > lint-results/hadolint.txt 2>&1',
                        returnStatus: true
                    )

                    def checkovStatus = sh(
                        script: 'checkov -d order-service/deploy-flawed --compact --quiet > lint-results/checkov.txt 2>&1',
                        returnStatus: true
                    )

                    def kubeStatus = sh(
                        script: 'kube-linter lint order-service/deploy-flawed > lint-results/kubelinter.txt 2>&1',
                        returnStatus: true
                    )

                    // ── Determine per-tool status and finding counts ──────
                    // Checkstyle: non-zero OR missing XML means tool failure.
                    // CLEAN = exit 0 AND count 0. FINDINGS = count > 0. FAILED = everything else.
                    def csXmlExists  = fileExists('lint-results/checkstyle.xml')
                    def csRunOk      = (csStatus == 0 || csStatus == 1) && csXmlExists
                    def csFindings   = 0
                    def csCountStr   = 'n/a'
                    if (csRunOk) {
                        csFindings = sh(
                            script: "grep -c '<error ' lint-results/checkstyle.xml || true",
                            returnStdout: true
                        ).trim().toInteger()
                        csCountStr = "${csFindings}"
                    }
                    def csStatusLabel = !csRunOk                        ? 'FAILED'   :
                                        csFindings > 0                  ? 'FINDINGS' :
                                        csStatus == 0                   ? 'CLEAN'    : 'FAILED'

                    // hadolint: 0 = clean, 1 = findings, other = tool failure.
                    // CLEAN = exit 0 AND count 0. FINDINGS = count > 0. FAILED = everything else.
                    def hadoRunOk     = (hadoStatus == 0 || hadoStatus == 1)
                    def hadoFindings  = 0
                    def hadoCountStr  = 'n/a'
                    if (hadoRunOk) {
                        hadoFindings = sh(
                            script: "grep -cE ' (DL|SC)[0-9]+ ' lint-results/hadolint.txt || true",
                            returnStdout: true
                        ).trim().toInteger()
                        hadoCountStr = "${hadoFindings}"
                    }
                    def hadoStatusLabel = !hadoRunOk                      ? 'FAILED'   :
                                          hadoFindings > 0                ? 'FINDINGS' :
                                          hadoStatus == 0                 ? 'CLEAN'    : 'FAILED'

                    // checkov: 0 = clean, 1 = findings, other = tool failure.
                    // CLEAN = exit 0 AND count 0. FINDINGS = count > 0. FAILED = everything else.
                    def checkovRunOk    = (checkovStatus == 0 || checkovStatus == 1)
                    def checkovFindings = 0
                    def checkovCountStr = 'n/a'
                    if (checkovRunOk) {
                        checkovFindings = sh(
                            script: "grep -c 'FAILED for resource' lint-results/checkov.txt || true",
                            returnStdout: true
                        ).trim().toInteger()
                        checkovCountStr = "${checkovFindings}"
                    }
                    def checkovStatusLabel = !checkovRunOk                  ? 'FAILED'   :
                                             checkovFindings > 0            ? 'FINDINGS' :
                                             checkovStatus == 0             ? 'CLEAN'    : 'FAILED'

                    // kube-linter: 0 = clean, 1 = findings, other = tool failure.
                    // CLEAN = exit 0 AND count 0. FINDINGS = count > 0. FAILED = everything else.
                    def kubeRunOk     = (kubeStatus == 0 || kubeStatus == 1)
                    def kubeFindings  = 0
                    def kubeCountStr  = 'n/a'
                    if (kubeRunOk) {
                        kubeFindings = sh(
                            script: "grep -c '(check: ' lint-results/kubelinter.txt || true",
                            returnStdout: true
                        ).trim().toInteger()
                        kubeCountStr = "${kubeFindings}"
                    }
                    def kubeStatusLabel = !kubeRunOk                    ? 'FAILED'   :
                                          kubeFindings > 0              ? 'FINDINGS' :
                                          kubeStatus == 0               ? 'CLEAN'    : 'FAILED'

                    // ── Checkstyle per-rule breakdown (only when XML exists) ─
                    def csByRule = ''
                    if (csRunOk) {
                        csByRule = sh(
                            script: '''grep -o 'source="[^"]*"' lint-results/checkstyle.xml | sed 's/source="//; s/"//; s/.*[.]//' | sort | uniq -c | sort -rn''',
                            returnStdout: true
                        ).trim()
                    }

                    // ── Write summary file ────────────────────────────────
                    def summaryText = """\
checkstyle  exit=${csStatus}      status=${csStatusLabel}    count=${csCountStr}
hadolint    exit=${hadoStatus}    status=${hadoStatusLabel}  count=${hadoCountStr}
checkov     exit=${checkovStatus} status=${checkovStatusLabel} count=${checkovCountStr}
kubelinter  exit=${kubeStatus}    status=${kubeStatusLabel}  count=${kubeCountStr}
"""
                    if (csByRule) {
                        summaryText += "checkstyle by rule:\n${csByRule}\n"
                    }
                    writeFile file: 'lint-results/summary.txt', text: summaryText

                    // ── Echo summary ──────────────────────────────────────
                    echo '════════════════════════════════════════════════════════'
                    echo '  Lint Summary'
                    echo '════════════════════════════════════════════════════════'
                    echo summaryText
                    echo '════════════════════════════════════════════════════════'

                    // ── Mark build UNSTABLE if any tool has findings or failed
                    def problemTools = []
                    if (csStatusLabel     != 'CLEAN') problemTools << "checkstyle(${csStatusLabel})"
                    if (hadoStatusLabel   != 'CLEAN') problemTools << "hadolint(${hadoStatusLabel})"
                    if (checkovStatusLabel!= 'CLEAN') problemTools << "checkov(${checkovStatusLabel})"
                    if (kubeStatusLabel   != 'CLEAN') problemTools << "kubelinter(${kubeStatusLabel})"

                    if (problemTools) {
                        unstable("Lint issues in: ${problemTools.join(', ')}")
                    }
                }
            }
            post {
                always {
                    archiveArtifacts artifacts: 'lint-results/*', allowEmptyArchive: true
                }
            }
        }

        stage('Bob Lint Analysis') {
            options {
                timeout(time: 10, unit: 'MINUTES')
            }
            when {
                expression {
                    // Run only when at least one tool output file is present
                    // (summary.txt is always written by Run Linters; skip it here)
                    def outputs = ['lint-results/checkstyle.xml',
                                   'lint-results/hadolint.txt',
                                   'lint-results/checkov.txt',
                                   'lint-results/kubelinter.txt']
                    return outputs.any { fileExists(it) }
                }
            }
            steps {
                script {
                    catchError(buildResult: 'UNSTABLE', stageResult: 'FAILURE') {
                        // ── First Bob call: full six-section lint report ──────
                        def reportPrompt = """\
Read the following files and produce a full lint analysis report:
  - lint-results/summary.txt   (tool names, exit codes, statuses, finding counts)
  - lint-results/checkstyle.xml
  - lint-results/hadolint.txt
  - lint-results/checkov.txt
  - lint-results/kubelinter.txt
  - order-service/src/          (source context)
  - order-service/Dockerfile
  - order-service/deploy-flawed/

Rules:
- Counts must come from summary.txt; do not recount from raw files.
- Per-rule Checkstyle counts must be copied from "checkstyle by rule" in summary.txt.
- Group findings by severity: Critical, High, Medium, Low. Assign it by real impact \
(security > reliability > maintainability > style), not by the label each tool prints.
- Merge duplicate findings that appear in more than one tool.
- Before naming a tool as the source of a finding, check that the finding appears in \
that tool's output file. Otherwise label it as Bob's observation.
- Output as markdown using exactly the six sections defined in your mode, \
including Not Detected by Linters."""

                        def report = maskSecrets(askBob(reportPrompt, 'pipeline-lint-analyzer'))
                        writeFile file: 'bob-lint-report.md', text: report

                        // ── Second Bob call: compact PR comment ───────────────
                        def commentPrompt = """\
Read bob-lint-report.md and write a pull-request comment that is at most \
15 lines long. Do NOT reproduce the full six-section report — write a brief \
summary suitable for a PR comment: overall status, the most important \
findings per tool (one line each), and any blocking issues. Plain markdown, \
no headers beyond a single title line."""

                        def prComment = maskSecrets(askBob(commentPrompt, 'pipeline-lint-analyzer'))
                        writeFile file: 'bob-lint-pr-comment.md', text: prComment

                        // ── Echo only the PR comment to the console ───────────
                        echo '════════════════════════════════════════════════════════'
                        echo '  Bob — Lint PR Comment'
                        echo '════════════════════════════════════════════════════════'
                        echo prComment
                        echo '════════════════════════════════════════════════════════'
                    }
                }
            }
            post {
                always {
                    archiveArtifacts artifacts: 'bob-lint-report.md, bob-lint-pr-comment.md',
                                     allowEmptyArchive: true
                }
            }
        }

    }

    post {
        always {
            echo "=== Pipeline Complete ==="
            echo "Result: ${currentBuild.result ?: 'SUCCESS'}"
        }
    }
}

// ── Helper: ask Bob, optionally with a specific custom mode ───────────────────
// Writes the prompt to a tempfile in the shared workspace and runs `bob` in
// the bob container.
// Returns the analysis as a string. Using a tempfile (instead of inlining the
// prompt on the command line) avoids shell-escaping issues when the prompt
// contains quotes, backticks, or newlines — common with diffs.
def askBob(String prompt, String mode = null) {
    def promptFile = ".bob-prompt-${System.currentTimeMillis()}.txt"
    writeFile file: promptFile, text: prompt

    def modeFlag = mode ? "--mode ${mode}" : ""
    def output = ''
    withCredentials([string(credentialsId: 'bob-api-key', variable: 'BOB_API_KEY')]) {
        output = sh(
            script: "cat ${promptFile} | bob run ${modeFlag} --format json --trust --accept-license",
            returnStdout: true
        )
    }
    sh "rm -f ${promptFile}"

    def answer = bobAnswer(output)
    if (!answer) {
        error "Bob no devolvió una respuesta final. Salida: ${output}"
    }
    return answer
}

// Extrae solo la respuesta final (last_message) del JSON de `bob run --format json`.
// @NonCPS: JsonSlurper devuelve objetos que Jenkins no puede serializar.
@NonCPS
def bobAnswer(String output) {
    for (line in output.split('\n')) {
        if (line.trim().startsWith('{')) {
            def event = new groovy.json.JsonSlurper().parseText(line.trim())
            if (event.type == 'result') {
                return event.last_message
            }
        }
    }
    return null
}

// Counts Critical, High and Medium matches in a Grype JSON report.
// @NonCPS: JsonSlurper returns non-serializable objects — keep this out of CPS.
@NonCPS
def countVulnerabilities(String jsonText) {
    def report   = new groovy.json.JsonSlurper().parseText(jsonText)
    def critical = 0
    def high     = 0
    def medium   = 0
    for (match in report.matches) {
        def sev = match?.vulnerability?.severity?.toLowerCase() ?: ''
        if (sev == 'critical') critical++
        else if (sev == 'high') high++
        else if (sev == 'medium') medium++
    }
    return [critical: critical, high: high, medium: medium]
}

// ── Helper: redact secret-looking values from Bob output ──────────────────────
// Matches env-var-style assignments/definitions whose name contains PASS,
// PASSWORD, SECRET, TOKEN or API_KEY and blanks the value.  Applied to Bob
// output before it is written to disk or echoed to the console.
def maskSecrets(String text) {
    return text.replaceAll(/([A-Z_]*(?:PASS|PASSWORD|SECRET|TOKEN|API_KEY)[ \t]*[=:][ \t]*)[^\s`"'*|,)]+/, '$1****')
}
