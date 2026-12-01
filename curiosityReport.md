# Curiosity Report: Automated Vulnerability Scanning

## Why I Was Curious About Trivy Automated Vulnerability Scanning

Throughout this course, I have learned how to use automated testing, Docker containers, and CI/CD pipelines to develop and deploy software. While working on my JWT Pizza application, I became interested in how developers can ensure that their applications are secure before deploying them to production. Although automated tests help verify that the application is working correctly, my personal interest in cybersecurity led me to look into how programs that passed all their tests could still contain security vulnerabilities.

I was particularly interested in how third-party dependencies and Docker images could introduce risks into an application, even if the code that I wrote was correct. I wanted to understand how developers identify these vulnerabilities without having to manually research every package their application uses. This led me to explore Trivy and how automated vulnerability scanning can be incorporated into a CI/CD pipeline.

## What is Trivy?

Trivy is an open-source security scanning tool developed by Aqua Security. It allows developers to identify known security vulnerabilities and other security issues within their applications and infrastructure. Trivy can scan Docker images, filesystems, Git repositories, Kubernetes environments, and infrastructure configuration files.

Trivy works by identifying the software packages and their versions within a scanning target and comparing them against known vulnerability databases. When a vulnerability is discovered, Trivy provides information about the affected package, the severity of the vulnerability, the installed version, and a fixed version if one is available.

Some of the main scanning capabilities of Trivy include:

- Vulnerability scanning: Identifies known security vulnerabilities in operating system packages and application dependencies. https://trivy.dev/docs/latest/guide/scanner/vulnerability/

- Misconfiguration scanning: Identifies potentially insecure infrastructure and configuration settings. https://trivy.dev/docs/latest/guide/scanner/misconfiguration/

- Secret scanning: Detects sensitive information such as exposed passwords, API keys, and authentication credentials. https://trivy.dev/docs/latest/guide/scanner/secret/

Trivy categorizes vulnerabilities it finds into severity levels: unknown, low, medium, high, and critical. These severity levels help developers prioritize which vulnerabilities they should investigate and address first.

For my experiment, I decided to focus on the vulnerability scanning within Docker images and how Trivy could be used to identify security risks in my JWT Pizza application.

## How I Researched Trivy

To decide what to scan, I compared Trivy's vulnerability documentation with npm's audit documentation. Trivy can match operating system packages against vendor advisories, while `npm audit` checks the dependency information from my project. I used both tools on JWT Pizza to see which findings a project dependency audit would catch and what an image scan would add. The package paths in the Trivy results helped me distinguish application dependencies from dependencies bundled with npm. [Trivy vulnerability scanning](https://trivy.dev/docs/v0.60/scanner/vulnerability/) · [npm dependency auditing](https://docs.npmjs.com/auditing-package-dependencies-for-security-vulnerabilities/)

Docker's multi-stage build documentation explains how to copy selected files from a build stage into a separate runtime stage. That gave me a way to test whether the application could run with Node.js and its installed production dependencies while leaving npm in the build stage. I checked the resulting image with another Trivy scan and tested the running container against my local database. [Docker multi-stage builds](https://docs.docker.com/build/building/multi-stage)

For the CI experiment, I used Trivy's documentation on severity filters and exit codes to define a testable rule. The gate would return exit code 1 if Trivy found a high or critical vulnerability. I applied the same rule to the baseline and remediated images so I could verify both outcomes in one GitHub Actions run. [Trivy scanner and exit-code options](https://trivy.dev/docs/v0.75/guide/configuration/others/)

## Why It's Great

One of the things that stood out to me about Trivy is that it can identify vulnerabilities in software that I did not personally write. When building an application, developers often rely on third-party libraries, frameworks, and operating system packages. Each of these dependencies add additional sources of security vulnerabilities into an application.

## Current State of the Art

Automated vulnerability scanning has become an important part of modern software development, especially with the adoption of DevSecOps. DevSecOps focuses on incorporating security through the software development lifecycle rather than waiting until an application is ready to be deployed. This is also known as shift-left security because it moves security testing earlier into the dev process.

Today, several vulnerability scanning tools are available. Examples include:

- Trivy: An open-source security scanner that can detect vulnerabilities, misconfigurations, and exposed secrets across container images and other software artifacts. [Trivy documentation](https://trivy.dev/docs/latest/guide/)

- Grype: An open-source vulnerability scanner that analyzes container images, filesystems, and software dependency inventories. [Grype documentation](https://github.com/anchore/grype)

- Docker Scout: A security analysis tool integrated into the Docker ecosystem that identifies vulnerabilities and provides recommendations for addressing them. [Docker Scout documentation](https://docs.docker.com/scout/)

- Amazon Inspector: An AWS security service that can automatically scan container images stored in Amazon ECR and reevaluate them as new vulnerabilities are discovered. [Amazon Inspector documentation](https://docs.aws.amazon.com/inspector/latest/user/scanning-ecr.html)

Modern security practices also involve continuous vulnerability scanning. An application that contains no known vulnerabilities today could contain a newly discovered vulnerability tomorrow, even if none of its code has changed. Because of this, scanning an application once before deployment isn't sufficient.

These vulnerability scanners are also being integrated into CI/CD pipelines through automated security gates. These gates can prevent an application from being deployed if vulnerabilities exceed an organization's acceptable security threshold.

## Connection to the Course

Trivy builds upon the previous concepts of using CI/CD pipelines with automated testing, continuous integration, continuous deployment, and monitoring, by introducing automated security testing into the pipeline. While unit and integration tests verify that my application functions as expected, Trivy can identify known security vulnerabilities within the dependencies and operating system packages included in my Docker image. An application could pass all of its automated tests and still contain vulnerabilities that pose a security risk.

This also connects to what we have learned about Docker and containerization. Since my JWT Pizza service is packaged into a Docker image and deployed using Amazon ECR and ECS, I could incorporate Trivy into my existing CI/CD pipeline to scan the image before it is uploaded to AWS. If vulnerabilities of a certain severity are discovered, the pipeline could automatically fail and prevent the application from being deployed.

One of the main principles we have learned throughout the course is the importance of automation and identifying problems before they affect users. Trivy follows this same principle but applies it to software security. Rather than waiting until a security vulnerability causes a problem in production, developers can proactively identify and address known vulnerabilities during the development and deployment process.

Trivy is a natural extension of the quality assurance and DevOps practices we have learned in the course, which also introduces me to the concept of DevSecOps.

## My Experiment

For my experiment, I wanted to see how effectively Trivy could identify security vulnerabilities within my JWT Pizza application, how I could address those vulnerabilities, and how I could automate the scanning process within a CI/CD pipeline.

I divided my experiment into several stages so that I could measure the impact of each individual change. I created a separate Git branch called `curiosity/trivy` within my `jwt-pizza-service` repository so that my experiments would not interfere with my existing production application.

### Experiment Source Code

The report is stored in my `jwt-pizza` repository, while the Docker
images and security-scanning workflow used in this experiment are in
my `jwt-pizza-service` repository.

- [Service repository](https://github.com/kdresen/jwt-pizza-service)
- [Experiment branch: curiosity/trivy](https://github.com/kdresen/jwt-pizza-service/tree/curiosity/trivy)
- [Completed experiment revision](https://github.com/devops329/jwt-pizza-service/commit/4a835491009404253a7d708759894ac50cc65492)
- [GitHub Actions run showing both security-gate outcomes](https://github.com/kdresen/jwt-pizza-service/actions/runs/46536721451)

The linked commit records the source code, Dockerfiles, dependency
lockfile, and workflow used for the completed experiment.

### 1. Installing Trivy and Performing an Initial Scan

I started by installing Trivy on my Windows computer using the Windows Package Manager.

```powershell
winget install --id AquaSecurity.Trivy --exact
trivy --version
```

I used Trivy version 0.76.2 throughout my local experiments.

Before making any changes to my application, I built a Docker image using my original Dockerfile to establish a baseline.

```dockerfile
ARG NODE_VERSION=24

FROM node:${NODE_VERSION}-alpine
WORKDIR /usr/src/app
COPY . .
RUN npm ci
EXPOSE 80
CMD ["node", "index.js", "80"]
```

To measure the baseline, I built and scanned the image using the following commands:

```powershell
docker build -t jwt-pizza-service:baseline .
trivy image --scanners vuln jwt-pizza-service:baseline
```

The `--scanners vuln` argument specifies that Trivy should only perform vulnerability scanning rather than its other types of security scanning.

The results of my initial scan were:

| Severity | Number of Findings |
| -------- | -----------------: |
| Critical |                  1 |
| High     |                  7 |
| Medium   |                 24 |
| Low      |                  5 |
| Total    |                 37 |

My original Docker image had a reported disk usage of 541 MB and contained 37 vulnerability findings. What surprised me was that these findings were not all associated with the dependencies that I had installed for my application.

I broke down the findings into three different sources:

| Source                                 | Findings |
| -------------------------------------- | -------: |
| Alpine Linux operating system packages |       11 |
| Dependencies bundled with npm          |       19 |
| JWT Pizza application dependencies     |        7 |
| Total                                  |       37 |

Approximately 81% of the findings originated outside my application's own dependency directory. This demonstrated why scanning the entire Docker image was important rather than only scanning my application's dependencies.

Figure 4 in Experiment Results compares the baseline with each remediation stage.

### 2. Comparing Trivy with npm Audit

I wanted to understand how Trivy differed from the vulnerability scanning capabilities that npm already provides. I ran the following commands:

```powershell
npm audit
npm audit --omit=dev
```

The first command reported 23 vulnerabilities, while the second command, which excluded development dependencies, reported only three vulnerabilities.

| Scanning Method         | Reported Vulnerabilities |
| ----------------------- | -----------------------: |
| npm audit               |                       23 |
| npm audit --omit=dev    |                        3 |
| Trivy Docker image scan |                       37 |

Although the tools report and count vulnerabilities differently, this comparison demonstrated that they have different scanning scopes. The npm audit command focuses on the application's npm dependencies, while Trivy also examines operating system packages and other software installed within the Docker image.

I also used the `npm explain` command to identify where several of my vulnerable dependencies came from.

```powershell
npm explain proxy-addr
npm explain body-parser
npm explain qs
npm explain glob
npm explain minimatch
```

I discovered that several of these packages were transitive dependencies, meaning that I had not installed them directly. Instead, they were installed because other packages, such as Express, Jest, and ESLint, depended on them.

### 3. Removing Unnecessary Files and Development Dependencies

The first change I made to my Docker image was to create a `.dockerignore` file. My original Dockerfile copied the entire build context into the Docker image, which could include files that were unnecessary for running the application.

I excluded files and directories such as:

```text
node_modules
.git
.github
coverage
.env
.env.*
npm-debug.log*
*.test.js
**/*.test.js
```

I rebuilt and scanned the Docker image without changing the dependency installation command.

```powershell
docker build -t jwt-pizza-service:clean-context .
trivy image --scanners vuln --skip-db-update jwt-pizza-service:clean-context
```

The reported disk usage decreased from 541 MB to 418 MB, but the number of vulnerability findings remained at 37.

To isolate the effect of development dependencies, I modified my Dockerfile to install only production dependencies by replacing:

```dockerfile
RUN npm ci
```

With:

```dockerfile
RUN npm ci --omit=dev
```

Development dependencies such as Jest and ESLint are useful when developing and testing my application, but they are not necessary for running it in production.

With that change in place, I rebuilt and scanned the image.

```powershell
docker build -t jwt-pizza-service:production-only .
trivy image --scanners vuln --skip-db-update jwt-pizza-service:production-only
```

I used the `--skip-db-update` argument during my local remediation experiments to avoid refreshing the vulnerability database between scans and make my comparisons more consistent.

| Docker Image                 | Findings | Disk Usage |
| ---------------------------- | -------: | ---------: |
| Original baseline            |       37 |     541 MB |
| Clean build context          |       37 |     418 MB |
| Production dependencies only |       33 |     298 MB |

By removing unnecessary files and development dependencies, I reduced the reported disk usage of my Docker image by approximately 45% and eliminated four medium-severity vulnerability findings.

One challenge I encountered during this experiment was that I initially changed both the `.dockerignore` file and the dependency installation command before building my control image. This made it difficult to determine which change was responsible for the improvements. I rebuilt the control image using the original dependency installation command so that I could measure the impact of each change individually.

### 4. Updating Vulnerable Application Dependencies

After removing the development dependencies, Trivy still identified three vulnerabilities associated with my application's production dependencies.

| Package     | Severity | Vulnerable Version | Updated Version |
| ----------- | -------- | ------------------ | --------------- |
| proxy-addr  | Critical | 2.0.7              | 2.0.8           |
| body-parser | High     | 1.20.8             | 1.20.9          |
| qs          | Medium   | 6.16.0             | 6.16.2          |

Before updating the dependencies, I used the following command to preview the changes that npm would make.

```powershell
npm audit fix --dry-run --omit=dev
```

After verifying that the proposed updates did not require major version changes, I updated my dependency lockfile and reinstalled my dependencies.

```powershell
npm audit fix --omit=dev --package-lock-only
npm ci --include=dev
npm audit --omit=dev
npm test
```

I intentionally avoided using `npm audit fix --force` because forcing dependency updates could introduce breaking changes into my application.

After applying the updates, npm audit reported zero vulnerabilities in my production dependencies. All 69 of my automated tests also passed, with line coverage remaining at 83.44%.

With the dependency updates verified, I rebuilt and scanned my Docker image.

```powershell
docker build -t jwt-pizza-service:dependencies-fixed .
trivy image --scanners vuln --skip-db-update jwt-pizza-service:dependencies-fixed
```

The number of vulnerability findings decreased from 33 to 30. Although my application no longer contained any detected production dependency vulnerabilities, Trivy still identified 30 findings associated with the operating system and npm itself.

This was one of the most interesting discoveries of my experiment because relying exclusively on npm audit would have given me an incomplete understanding of the security of my Docker image.

### 5. Updating Operating System Packages

With my application's production dependencies addressed, I turned to the vulnerabilities in Alpine Linux, the operating system used by my Docker base image.

Trivy identified 11 vulnerability findings associated with three operating system packages.

| Package    | Installed Version | Fixed Version |
| ---------- | ----------------- | ------------- |
| libcrypto3 | 3.5.9-r0          | 3.5.9-r1      |
| libssl3    | 3.5.9-r0          | 3.5.9-r1      |
| zlib       | 1.3.2-r1          | 1.4-r0        |

All 11 findings had fixed versions available. To update these packages, I added the following command to my Dockerfile immediately after the `FROM` instruction.

```dockerfile
RUN apk upgrade --no-cache
```

To measure the effect of the operating system updates, I rebuilt and scanned the Docker image.

```powershell
docker build -t jwt-pizza-service:os-patched .
trivy image --scanners vuln --skip-db-update jwt-pizza-service:os-patched
```

This eliminated all 11 operating system vulnerability findings, reducing the total number of findings from 30 to 19.

I learned that even when using an official Docker base image, the operating system packages included in that image can still contain known vulnerabilities.

### 6. Updating npm

After updating the operating system packages, all 19 remaining vulnerability findings originated from dependencies bundled with npm itself.

My Docker image was using npm version 11.19.1. I researched the available npm versions and decided to update to version 11.21.3 to remain within the same major version.

I added the following instruction to my Dockerfile:

```dockerfile
RUN npm install -g npm@11.21.3
```

To check how many findings the npm update resolved, I rebuilt and scanned the Docker image.

```powershell
docker build -t jwt-pizza-service:npm-patched .
trivy image --scanners vuln --skip-db-update jwt-pizza-service:npm-patched
```

Updating npm eliminated 17 of the remaining 19 vulnerability findings. The only remaining findings were two medium-severity vulnerabilities associated with glob and minimatch, both of which were bundled with npm.

Although updating npm significantly reduced the number of vulnerabilities, it also increased the reported disk usage of my Docker image from 306 MB to 371 MB.

This led me to question whether npm was even necessary within my production Docker image after my application's dependencies had already been installed.

### 7. Creating a Multi-Stage Docker Image

To address the remaining vulnerabilities, I decided to implement a multi-stage Docker build. A multi-stage build allows developers to use one Docker image to build an application and another image to run it.

My application requires npm to install its dependencies, but it only requires Node.js and the installed production dependencies to run.

I separated my Dockerfile into two stages:

- A builder stage that installs npm, updates packages, and installs the application's production dependencies.
- A runtime stage that contains Node.js, the required operating system libraries, the application source code, and its production dependencies.

My updated Dockerfile was structured as follows:

```dockerfile
ARG NODE_VERSION=24

FROM node:${NODE_VERSION}-alpine AS builder

RUN apk upgrade --no-cache
RUN npm install -g npm@11.21.3

WORKDIR /usr/src/app

COPY package.json package-lock.json ./
RUN npm ci --omit=dev

COPY src ./src

FROM alpine:3.24.4 AS runtime

RUN apk upgrade --no-cache && \
    apk add --no-cache libstdc++ libgcc ca-certificates

COPY --from=builder /usr/local/bin/node /usr/local/bin/node

WORKDIR /usr/src/app

COPY --from=builder /usr/src/app/node_modules ./node_modules
COPY --from=builder /usr/src/app/package.json ./package.json
COPY --from=builder /usr/src/app/src ./src

WORKDIR /usr/src/app/src

EXPOSE 80

CMD ["node", "index.js", "80"]
```

To evaluate the minimal runtime, I built and scanned the new Docker image.

```powershell
docker build -t jwt-pizza-service:minimal-runtime .
trivy image --scanners vuln --skip-db-update jwt-pizza-service:minimal-runtime
```

The results showed zero vulnerability findings. By removing npm from the final runtime image, I eliminated the two remaining findings rather than attempting to update dependencies that were not necessary for running my application.

The reported disk usage also decreased to 246 MB.

### 8. Verifying That My Application Still Worked

Although I had eliminated all detected vulnerabilities, I still needed to verify that my changes had not prevented my application from functioning correctly.

I verified that Node.js was available, npm was no longer installed, and my application's bcrypt dependency could still be loaded.

When I attempted to run my Docker container, I encountered a database connection error. My application was configured to connect to MySQL using `127.0.0.1`, which referred to the Docker container rather than my Windows computer.

To address this, I modified my local configuration to allow the database hostname to be specified using an environment variable.

```javascript
host: process.env.DB_HOST || "127.0.0.1",
```

I rebuilt and started the Docker container using the following commands:

```powershell
docker build -t jwt-pizza-service:minimal-runtime-verified .

docker run -d `
    --name jwt-pizza-smoke `
    -p 127.0.0.1:8085:80 `
    -e DB_HOST=host.docker.internal `
    jwt-pizza-service:minimal-runtime-verified
```

With the container running, I tested two of my application's endpoints.

```powershell
curl.exe -i http://localhost:8085/
curl.exe -i http://localhost:8085/api/order/menu
```

Both endpoints returned HTTP 200 responses, and the menu endpoint successfully retrieved data from my MySQL database.

A final Trivy scan confirmed that the rebuilt image still contained zero detected vulnerability findings.

This demonstrated the importance of combining security scanning with functional testing. Eliminating vulnerabilities would not be beneficial if the resulting application could no longer perform its intended functions.

### 9. Creating an Automated Security Gate

With the local remediation and functional checks complete, I automated the vulnerability scanning process.

Rather than manually reviewing every vulnerability report, I wanted to see if Trivy could automatically prevent an application from progressing through a CI/CD pipeline when vulnerabilities of a certain severity were detected.

I tested this locally using the following command:

```powershell
trivy image --scanners vuln --skip-db-update --severity HIGH,CRITICAL --exit-code 1 jwt-pizza-service:baseline
```

The `--severity HIGH,CRITICAL` argument limits the scan results to high and critical vulnerabilities. The `--exit-code 1` argument causes Trivy to return a nonzero exit code when vulnerabilities matching that policy are detected.

I repeated this command using three different Docker images.

| Docker Image    | High/Critical Findings | Exit Code | Result |
| --------------- | ---------------------: | --------: | ------ |
| Baseline        |                      8 |         1 | Failed |
| npm patched     |                      0 |         0 | Passed |
| Minimal runtime |                      0 |         0 | Passed |

The npm-patched image still contained two medium-severity findings, but it passed because those findings did not violate my chosen security policy.

![Local gate results. The baseline had 7 high and 1 critical findings. The npm-patched and final images had zero high or critical findings.](trivy-security-gate.png)

_Figure 1. The local security-gate scans found eight high or critical findings in the baseline and zero in both the npm-patched and final images._

After verifying the security gate locally, I created a separate GitHub Actions workflow named `Trivy Security Scan`.

The workflow was configured to run whenever I pushed changes to my `curiosity/trivy` branch. I used a matrix strategy to create two independent jobs that built and scanned a baseline image and a remediated image.

For the baseline image, I restored the original dependency lockfile from Git commit `cabc7e60d9a21d79d74eae8971b5d03327f3d031` and used my original Dockerfile.

To reproduce the CI experiment, save the original Dockerfile shown in Stage 1 as Dockerfile.baseline, keep the multi-stage build in Dockerfile, and save the workflow below as .github/workflows/trivy.yml. The service repository history must contain the baseline commit so the workflow can restore its package-lock.json. Push the setup to the curiosity/trivy branch to trigger both matrix jobs.

```yaml
name: Trivy Security Scan

on:
  push:
    branches:
      - curiosity/trivy

permissions:
  contents: read

jobs:
  security-scan:
    name: Scan ${{ matrix.image }}
    runs-on: ubuntu-latest

    strategy:
      fail-fast: false
      matrix:
        image:
          - baseline
          - remediated

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7
        with:
          fetch-depth: 0

      - name: Restore baseline dependencies
        if: matrix.image == 'baseline'
        run: |
          git show cabc7e60d9a21d79d74eae8971b5d03327f3d031:package-lock.json > package-lock.json

      - name: Build baseline image
        if: matrix.image == 'baseline'
        run: |
          docker build \
            -f Dockerfile.baseline \
            -t jwt-pizza-service:baseline .

      - name: Build remediated image
        if: matrix.image == 'remediated'
        run: |
          docker build \
            -t jwt-pizza-service:remediated .

      - name: Run Trivy security gate
        run: |
          docker run --rm \
            -v /var/run/docker.sock:/var/run/docker.sock \
            aquasec/trivy:0.76.2 image \
            --scanners vuln \
            --severity HIGH,CRITICAL \
            --exit-code 1 \
            jwt-pizza-service:${{ matrix.image }}

      - name: Simulate deployment
        run: |
          echo "Security gate passed."
          echo "Image is eligible for deployment."
          echo "No actual deployment was performed."
```

Unlike my controlled local experiments, the GitHub Actions workflow downloaded current vulnerability database information.

When I pushed my changes to GitHub, the baseline job detected seven high-severity findings and one critical-severity finding. Trivy returned exit code 1, causing the job to fail before reaching the simulated deployment step.

The remediated image successfully passed the security gate and executed the simulated deployment step.

![GitHub Actions run summary on curiosity/trivy. Scan baseline failed with exit code 1 and Scan remediated passed.](trivy-workflow-summary.png)

_Figure 2. In the same GitHub Actions run, the baseline job failed with exit code 1 and the remediated job passed._

The successful job produced the following output:

```text
Security gate passed.
Image is eligible for deployment.
No actual deployment was performed.
```

![Expanded Simulate deployment step in the successful Scan remediated job. The log confirms that the security gate passed and no actual deployment was performed.](trivy-simulated-deployment.png)

_Figure 3. The remediated image passed the Trivy security gate and reached the simulated deployment step. The log confirms that no actual deployment was performed._

I intentionally used a simulated deployment rather than deploying to AWS because I wanted to demonstrate the functionality of the security gate without affecting my existing production application.

### Experiment Results

![Stacked bar chart of Trivy findings by stage. Totals are 37, 37, 33, 30, 19, 2, and 0.](trivy-remediation.png)

_Figure 4. Trivy detected 37 findings in the baseline image and zero in the final minimal runtime image. The two findings remaining after the npm update were both medium severity._

The following table summarizes the results of my local vulnerability remediation experiments.

| Experiment                        | Critical | High | Medium | Low | Total | Disk Usage |
| --------------------------------- | -------: | ---: | -----: | --: | ----: | ---------: |
| Original baseline                 |        1 |    7 |     24 |   5 |    37 |     541 MB |
| Clean build context               |        1 |    7 |     24 |   5 |    37 |     418 MB |
| Production dependencies only      |        1 |    7 |     20 |   5 |    33 |     298 MB |
| Updated application dependencies  |        0 |    6 |     19 |   5 |    30 |     297 MB |
| Updated operating system packages |        0 |    6 |     12 |   1 |    19 |     306 MB |
| Updated npm                       |        0 |    0 |      2 |   0 |     2 |     371 MB |
| Minimal runtime image             |        0 |    0 |      0 |   0 |     0 |     246 MB |

By the end of my experiment, I had accomplished the following:

- Reduced the number of detected vulnerability findings from 37 to zero.
- Reduced the reported disk usage of my Docker image by approximately 54.5%.
- Verified that all 69 automated tests passed after updating my application dependencies.
- Verified that my optimized Docker container could successfully start and retrieve information from my database.
- Implemented an automated security gate that successfully rejected a vulnerable Docker image and accepted a remediated image.

Although my final image contained zero detected vulnerability findings, this does not guarantee that my application is completely secure. Trivy relies on known vulnerability information, and new vulnerabilities could be discovered in the future. My experiment also focused exclusively on vulnerability scanning rather than secret scanning or misconfiguration scanning.

Additionally, I did not integrate the experimental Dockerfile into my production deployment pipeline or verify its compatibility with my production ARM64 environment. The GitHub Actions experiment demonstrated the security gate independently of an actual production deployment.

## What I think

The result that surprised me most was where the vulnerabilities came from. Only 7 of the 37 baseline findings were in my application's dependencies. The other 30 came from Alpine Linux packages and dependencies bundled with npm. Even after `npm audit --omit=dev` reported zero vulnerabilities in my production dependencies, Trivy still found 30 vulnerabilities in the image. That helped me understand that each development and security scanning tool has its uses, but doesn't guarantee that all vulnerabilities will be caught.

I also learned that the smallest image and the most secure image were things that I had to test separately. Cleaning the build context saved 123 MB without changing the vulnerability count. Updating npm removed 17 findings but increased the image size. Just because a build is smaller on disk, doesn't mean that it doesn't have vulnerabilities. The multi-stage build was the change that improved both results because the application could run without npm in the final image. Checking that the container could still start and retrieve the menu from MySQL gave me confidence that the smaller image could perform the functions I tested.

## Conclusion

I learned that automated vulnerability scanning works best when I scan the same container image I plan to deploy. Even after the audit of my production dependencies was clean, the image scan still found vulnerabilities in Alpine and in packages bundled with npm. Repeating the scan after each change helped me see which fixes reduced the findings. Running the container and retrieving the menu from MySQL gave me a separate check that the changes preserved the behavior I tested.

I also learned how a scan can enforce a policy in CI. In GitHub Actions, the baseline image had eight high or critical findings and stopped at the security gate. The remediated image passed the same gate and reached the simulated deployment step. A passing scan reflects the policy and advisory data used at that moment, so an unchanged image can still need another scan when new vulnerabilities are published.
