# Jenkins cheatsheet

> The self-hosted CI/CD workhorse: declarative pipelines in a `Jenkinsfile`, configured as
> code (JCasC), extended by plugins, with secrets in its credentials store.

## Mental model

- **Controller schedules, agents execute.** Run builds on agents (Docker, Kubernetes pods,
  VMs), never on the controller (`numExecutors: 0`).
- **Pipeline as code**: a `Jenkinsfile` in the repo. **Multibranch** jobs find branches and
  PRs and build each one with its own Jenkinsfile.
- **Declarative syntax** (`pipeline { … }`) for structure; `script { }` blocks for Groovy
  logic when you really need it.
- **Configuration as Code (JCasC)**: the controller's whole config in YAML, reproducible.
  Jobs come from Job DSL or multibranch/organization folders.
- **Credentials are stored by ID** and bound into steps at runtime; Jenkins masks them in logs.

## Install & verify

```bash
docker run -d --name jenkins -p 8080:8080 -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts-jdk21
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
# plugins, pinned, in a custom image:
jenkins-plugin-cli --plugin-file plugins.txt        # lines like: configuration-as-code:1909.vb_b_f59a_27d013
```

## Declarative pipeline: a complete skeleton

```groovy
pipeline {
  agent { label 'docker' }
  options {
    timeout(time: 30, unit: 'MINUTES')
    disableConcurrentBuilds(abortPrevious: true)
    buildDiscarder(logRotator(numToKeepStr: '20'))
    timestamps()
    skipDefaultCheckout()
  }
  environment {
    APP_NAME = 'api'
    IMAGE    = "registry.example.com/team/${APP_NAME}:${env.GIT_COMMIT?.take(12) ?: 'dev'}"
  }
  stages {
    stage('Checkout') { steps { checkout scm } }
    stage('Test') {
      agent { docker { image 'python:3.13-slim'; reuseNode true } }
      steps { sh 'pip install -r requirements-dev.txt && pytest --junitxml=reports/junit.xml' }
      post { always { junit 'reports/junit.xml' } }
    }
    stage('Scans') {
      parallel {
        stage('Secrets') { steps { sh 'gitleaks git --redact --exit-code 1 .' } }
        stage('IaC')     { steps { sh 'checkov -d . --compact --quiet' } }
      }
    }
    stage('Deploy') {
      when { branch 'main' }
      steps {
        withCredentials([file(credentialsId: 'kubeconfig-staging', variable: 'KUBECONFIG')]) {
          sh 'kubectl -n staging set image deployment/"$APP_NAME" app="$IMAGE"'
          sh 'kubectl -n staging rollout status deployment/"$APP_NAME" --timeout=180s'
        }
      }
    }
  }
  post {
    always  { archiveArtifacts artifacts: 'reports/**', allowEmptyArchive: true }
    failure { echo "Build failed: ${env.BUILD_URL}" }
    cleanup { cleanWs() }
  }
}
```

## Everyday building blocks

| Snippet | What it does |
|---|---|
| `when { branch 'main' }` / `changeRequest()` / `tag 'v*'` | Run a stage on main / PRs / tags |
| `when { changeset 'services/api/**' }` | Only if those paths changed |
| `when { beforeAgent true; … }` | Evaluate before allocating an agent (faster) |
| `parallel { stage('a') {…} stage('b') {…} }` | Run stages concurrently |
| `retry(3) { sh '…' }` | Retry flaky steps |
| `timeout(time: 5, unit: 'MINUTES') { … }` | Bound a step |
| `input message: 'Deploy to prod?', submitter: 'release-managers'` | Manual approval |
| `stash name: 'dist', includes: 'dist/**'` / `unstash 'dist'` | Pass files between agents |
| `def out = sh(script: 'git rev-parse HEAD', returnStdout: true).trim()` | Capture output |
| `def rc = sh(script: '…', returnStatus: true)` | Capture exit code without failing |
| `catchError(buildResult: 'UNSTABLE', stageResult: 'FAILURE') { … }` | Mark a stage failed, continue |
| `lock('staging-env') { … }` | Serialize access to a shared resource (Lockable Resources) |
| `withSonarQubeEnv('sonarqube') { … }` + `waitForQualityGate abortPipeline: true` | Sonar gate |
| `recordIssues tools: [sarif(pattern: 'reports/*.sarif')]` | Show scanner findings (Warnings NG) |

## Credentials

| Binding | Use |
|---|---|
| `string(credentialsId: 'api-token', variable: 'TOKEN')` | Secret text |
| `usernamePassword(credentialsId: 'registry', usernameVariable: 'U', passwordVariable: 'P')` | Login pairs |
| `file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')` | Secret file (path in the variable) |
| `sshUserPrivateKey(credentialsId: 'deploy-key', keyFileVariable: 'KEY')` | SSH key |
| `environment { REG = credentials('registry') }` | Sets `REG`, `REG_USR`, `REG_PSW` |

**The one rule: single quotes around `sh` when secrets are involved.**
```groovy
sh 'echo "$P" | docker login -u "$U" --password-stdin registry.example.com'    // ✅ the shell expands it
sh "docker login -u $U -p $P registry.example.com"                               // ❌ Groovy interpolates: secret in argv and logs
```

## JCasC (Configuration as Code)

```yaml
jenkins:
  systemMessage: "Managed by JCasC: changes in the UI will be overwritten"
  numExecutors: 0
  securityRealm:
    local:
      allowsSignup: false
      users:
        - id: admin
          password: "${ADMIN_PASSWORD}"          # from env / secret file, never literal
  authorizationStrategy:
    roleBased: { … }                             # or matrix
credentials:
  system:
    domainCredentials:
      - credentials:
          - string:
              id: sonar-token
              secret: "${SONAR_TOKEN}"
unclassified:
  location:
    url: https://jenkins.example.com/
```

| Action | How |
|---|---|
| Reload config | *Manage Jenkins → Configuration as Code → Reload*, or `POST /configuration-as-code/reload` |
| Export the current config | *Configuration as Code → View/Download configuration* |
| Validate before reload | Same page: *Check*; or `jenkins-cli` `check-configuration` |

## CLI & API

```bash
curl -fsSLO https://jenkins.example.com/jnlpJars/jenkins-cli.jar
alias jcli='java -jar jenkins-cli.jar -s https://jenkins.example.com/ -auth @$HOME/.jenkins-auth'   # file: user:apitoken
jcli who-am-i
jcli list-jobs
jcli build my-job -s -v -p ENV=staging      # wait and stream the log
jcli console my-job                         # last build log
jcli safe-restart
jcli declarative-linter < Jenkinsfile        # validate a Jenkinsfile
curl -su user:token https://jenkins.example.com/job/my-job/lastBuild/api/json | jq '.result'
```

**Script console** (*Manage Jenkins → Script Console*: very powerful, admin only)
```groovy
Jenkins.instance.pluginManager.plugins.sort{it.shortName}.each{ println "${it.shortName}:${it.version}" }
Jenkins.instance.getItemByFullName('folder/job').builds.findAll{ it.isBuilding() }.each{ it.doStop() }
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| PR not built | Webhook not delivered / `pull_request` event not subscribed | GitHub hook deliveries; Multibranch *Scan now*; periodic scan as backup |
| Build waits *"Waiting for next available executor"* | No agent with that label online | Check *Nodes*, labels, cloud templates |
| `script not permitted to use method …` | Groovy sandbox | Avoid the API, use a step, or approve in *In-process Script Approval* (carefully) |
| `NotSerializableException` | Non-serializable object kept across steps | Wrap in a `@NonCPS` method; don't keep matchers/iterators in variables |
| Secret printed in logs | Groovy double-quote interpolation, or transformed (base64) | Single quotes; never echo or transform secrets |
| Disk full on controller | Old builds, artifacts, workspaces | `buildDiscarder`, `cleanWs()`, agents for builds |
| JCasC reload fails | YAML error or unknown attribute after plugin upgrade | Read the error, compare with the exported config |
| Agent disconnects mid-build | OOM in the agent, network, pod eviction | Agent logs; raise memory; check pod events |

## Security & best practices

- **Nothing runs on the controller**: `numExecutors: 0`. Agents are ephemeral (containers/pods).
- **Everything as code**: JCasC + pinned plugins in the image + Jenkinsfiles. No snowflake
  UI config.
- **Least-privilege credentials**, scoped to folders; short-lived where possible (OIDC to
  clouds, Vault).
- **Authorization**: matrix or role-based. No anonymous read on internet-facing instances.
  Enable CSRF protection (default) and agent → controller access control.
- **Keep plugins few and updated**: they are the main attack surface. Subscribe to Jenkins
  security advisories.
- **Don't build untrusted fork PRs with credentials**: restrict "trust" to collaborators.
- **Gates must gate**: never `|| true` on a security scan to make the build green. Fix it,
  or document a scoped exception.
- **Put Jenkins behind a TLS reverse proxy** with webhooks reaching it (tunnel or ingress),
  and keep the controller port off the internet.

## Gotchas

- `env.BRANCH_NAME` exists in multibranch only; `GIT_COMMIT` only after `checkout scm`.
- Declarative `environment` values are strings: `"false"` is truthy in Groovy.
- `sh` runs `/bin/sh -xe`, not bash: use `#!/bin/bash` as the first line of the script for
  bash features.
- `post { always { … } }` runs on the stage's agent: if allocation failed, so does `post`.
- Replays of a pipeline run with the **original** credentials and approvals: control who can
  replay.
