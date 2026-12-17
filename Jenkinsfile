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
        //    Add a scanner stage + Bob CVE/vuln analysis.
        //    See labs/lab3/SECURITY_ANALYSIS.md.

        // ── Lab 4: Linting ───────────────────────────────────────
        //    Add a lint stage + Bob lint analysis + parse and post
        //    Jenkins report as a PR comment.
        //    See labs/lab4/LINTING.md.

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