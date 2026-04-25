# Multi-Stage Jenkins CI Setup (Docker Compose)

This repository contains a Docker Compose setup for running multiple Jenkins instances, each responsible for a specific stage in the CI pipeline.

## Overview

The CI pipeline is divided into four stages:

1. PR Gate (pre-merge validation)
2. Post-merge emulator tests
3. System integration tests (emulator)
4. Hardware integration tests

Each stage runs in its own Jenkins instance to provide isolation, flexibility, and clearer responsibility boundaries.

## Services

The following Jenkins instances are defined:

| Service Name                 | Port | Purpose                              |
| ---------------------------- | ---- | ------------------------------------ |
| jenkins-pr-gate              | 9091 | PR validation (format, build, tests) |
| jenkins-emulator             | 9092 | Emulator tests (per module)          |
| jenkins-integration-emulator | 9093 | System integration tests (emulator)  |
| jenkins-hw-integration       | 9094 | Hardware integration tests           |

## Getting Started

### Start all Jenkins instances

```bash
docker compose up -d
```

Verify that all containers are running:

```bash
docker ps
```

## Access Jenkins

Open the following URLs in your browser:

* http://localhost:9091
* http://localhost:9092
* http://localhost:9093
* http://localhost:9094

## Unlock Jenkins

Each instance requires an initial admin password.

Retrieve it using:

```bash
docker exec jenkins-pr-gate cat /var/jenkins_home/secrets/initialAdminPassword
docker exec jenkins-emulator cat /var/jenkins_home/secrets/initialAdminPassword
docker exec jenkins-integration-emulator cat /var/jenkins_home/secrets/initialAdminPassword
docker exec jenkins-hw-integration cat /var/jenkins_home/secrets/initialAdminPassword
```

Paste the password into the Jenkins UI and complete the setup.

## Plugin Setup

During initial setup, select:

Install suggested plugins

Recommended plugins:

* Git
* GitHub Integration
* Pipeline

## CI Pipeline Structure

### 1. PR Gate (jenkins-pr-gate)

Triggered on pull requests.

Responsibilities:

* Code formatting checks
* Build using make
* Unit test execution
* Basic validation

This stage should be fast and deterministic.

This is the only stage required for merging into the master branch.

### 2. Emulator Tests (jenkins-emulator)

Triggered after merge into master.

Responsibilities:

* Build firmware or image
* Run emulator
* Execute module-level tests

### 3. System Integration (jenkins-integration-emulator)

Triggered after successful emulator tests.

Responsibilities:

* Combine multiple modules
* Build final system image
* Run integration tests in emulator

### 4. Hardware Integration (jenkins-hw-integration)

Triggered manually or for release candidates.

Responsibilities:

* Flash hardware
* Execute integration tests on real hardware
* Collect logs and diagnostics

## GitHub Branch Protection

Configure branch protection for the master branch:

* Enable "Require status checks to pass before merging"
* Add required check:

jenkins/pr-gate

This ensures that pull requests cannot be merged unless the PR Gate stage succeeds.

## Data Persistence

Each Jenkins instance uses a dedicated Docker volume:

* jenkins_pr_gate
* jenkins_emulator
* jenkins_integration_emulator
* jenkins_hw_integration

This ensures that configuration, jobs, and plugins persist across restarts.

## Managing the Setup

```bash
docker compose stop
docker compose start
docker compose down
docker compose logs -f
```

## Notes

* Each Jenkins instance is isolated and maintains its own configuration, plugins, and credentials
* Ports must be unique
* Hardware access may require additional Docker configuration (for example USB device access)
* For real use cases, consider building custom Jenkins images with required tools such as git, make, gcc, and curl

## Summary

This setup provides:

* Clear separation of CI stages
* Scalable structure for multiple modules
* Reliable PR gating
* Support for emulator and hardware-based testing
