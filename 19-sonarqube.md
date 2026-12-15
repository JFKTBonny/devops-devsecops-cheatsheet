# SonarQube cheatsheet

> Continuous code quality and security: bugs, vulnerabilities, security hotspots, code
> smells, coverage and duplication, with a **quality gate** that can block a pipeline.

## Mental model

- **Scanner (in CI) → server (analysis, history, UI).** The scanner reads code and reports
  (coverage, tests), and the server computes issues and the gate status.
- **Quality gate = pass/fail conditions**, by default on **new code** ("clean as you code"):
  no new bugs/vulnerabilities, coverage on new code ≥ 80 %, duplication ≤ 3 %, hotspots
  reviewed.
- **Quality profile = which rules run** per language.
- **Vulnerability** = confirmed problem. **Security hotspot** = security-sensitive code a
  human must review and mark *safe* or *fix*.
- **Coverage is imported, not measured**: your test tool writes a report, and Sonar reads it.

## Install & verify

```bash
docker run -d --name sonarqube -p 9000:9000 \
  -v sonar_data:/opt/sonarqube/data -v sonar_ext:/opt/sonarqube/extensions sonarqube:lts-community
# host needs: sysctl -w vm.max_map_count=524288 fs.file-max=131072
curl -s localhost:9000/api/system/status          # {"status":"UP"}
```
Create a token: *My Account → Security → Generate token* (type *Project analysis* or
*Global analysis*).

## Scanners by build tool

| Stack | Command |
|---|---|
| Generic (any language) | `sonar-scanner -Dsonar.projectKey=api -Dsonar.sources=src -Dsonar.host.url=$SONAR_HOST_URL -Dsonar.token=$SONAR_TOKEN` |
| Docker | `docker run --rm -e SONAR_HOST_URL -e SONAR_TOKEN -v "$PWD:/usr/src" sonarsource/sonar-scanner-cli` |
| Maven | `mvn verify sonar:sonar -Dsonar.projectKey=api` |
| Gradle | `./gradlew sonar` (plugin `org.sonarqube`) |
| .NET | `dotnet sonarscanner begin /k:api /d:sonar.token=$SONAR_TOKEN /d:sonar.host.url=$URL` → `dotnet build` → `dotnet test` → `dotnet sonarscanner end /d:sonar.token=$SONAR_TOKEN` |

**`sonar-project.properties`** (generic scanner)
```properties
sonar.projectKey=shop-api
sonar.projectName=shop-api
sonar.sources=src
sonar.tests=tests
sonar.exclusions=**/migrations/**,**/*.min.js
sonar.coverage.exclusions=**/main.go,**/config/**
sonar.qualitygate.wait=true
sonar.qualitygate.timeout=300
```

## Coverage report properties

| Language | Test tool output | Property |
|---|---|---|
| Python | `pytest --cov --cov-report=xml` | `sonar.python.coverage.reportPaths=coverage.xml` |
| JS/TS | Jest/c8 `lcov` | `sonar.javascript.lcov.reportPaths=coverage/lcov.info` |
| Go | `go test -coverprofile=coverage.out` | `sonar.go.coverage.reportPaths=coverage.out` |
| Java | JaCoCo XML | `sonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml` |
| C# | coverlet OpenCover | `sonar.cs.opencover.reportsPaths=**/coverage.opencover.xml` |
| Test results (Python) | `pytest --junitxml` | `sonar.python.xunit.reportPath=junit.xml` |

## Recipes

**Jenkins: analysis + gate**
```groovy
stage('SonarQube') {
  steps {
    withSonarQubeEnv('sonarqube') {            // server configured in Jenkins, injects URL + token
      sh 'sonar-scanner'
    }
  }
}
stage('Quality Gate') {
  steps {
    timeout(time: 10, unit: 'MINUTES') {
      waitForQualityGate abortPipeline: true    // needs the Sonar → Jenkins webhook
    }
  }
}
```
Configure the webhook in Sonar: *Administration → Webhooks →* `https://jenkins.example.com/sonarqube-webhook/`.

**Gate without plugins: just the scanner**
```bash
sonar-scanner -Dsonar.qualitygate.wait=true      # exits non-zero if the gate fails
```

**Web API you'll actually use**
```bash
A="-su $SONAR_TOKEN:"
curl $A "$URL/api/qualitygates/project_status?projectKey=api" | jq .projectStatus.status
curl $A "$URL/api/issues/search?componentKeys=api&types=VULNERABILITY&resolved=false" | jq '.issues[] | {rule, message, component}'
curl $A "$URL/api/hotspots/search?projectKey=api&status=TO_REVIEW" | jq '.hotspots[] | {message, component}'
curl $A "$URL/api/measures/component?component=api&metricKeys=coverage,new_coverage,bugs,vulnerabilities" | jq
curl $A -X POST "$URL/api/projects/delete?project=old-key"         # ⚠ delete a project
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Coverage 0 % | Report path wrong, or paths inside the report don't match sources | Check the property; run tests before the scanner; same working dir |
| `waitForQualityGate` hangs | Sonar can't reach the Jenkins webhook | Configure the webhook; check deliveries in Sonar |
| Server won't start (Elasticsearch) | `vm.max_map_count` too low | `sysctl -w vm.max_map_count=524288` (persist in `/etc/sysctl.d`) |
| `Not authorized` | Token missing/expired or wrong type | New token; `sonar.token` (not the deprecated `sonar.login`) |
| New code shows everything | New-code period not set / first analysis | Set *New Code* (previous version or reference branch) |
| Blame/"new code" wrong in CI | Shallow clone | `fetch-depth: 0` / full clone |
| Java analysis fails: no binaries | `sonar.java.binaries` missing | Use the Maven/Gradle scanner, or point it at `target/classes` |

## Security & best practices

- **Gate on new code**, and make the gate **blocking** in the pipeline. A dashboard nobody
  enforces changes nothing.
- **Review hotspots** as part of PR review; don't bulk-mark them safe.
- **Project-scoped analysis tokens**, stored as CI credentials; rotate them. Disable
  anonymous access (*force user authentication*).
- **Put the server behind TLS**, back up its database, and keep it on a supported LTS.
- SonarQube's SAST is broad but not deep everywhere: pair it with Semgrep and
  language-specific tools.

## Gotchas

- Community Edition analyses **one branch** (main) only; branch/PR analysis needs Developer
  Edition or the community branch plugin.
- `sonar.qualitygate.wait=true` and Jenkins' `waitForQualityGate` both work; don't run both.
- Excluding a file from **coverage** (`coverage.exclusions`) ≠ excluding it from **analysis**
  (`exclusions`).
- Analysis runs asynchronously on the server: the scanner finishing doesn't mean the gate is
  computed yet.
