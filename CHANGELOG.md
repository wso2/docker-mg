# Changelog

All notable changes to Docker resources for WSO2 API Microgateway will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)

## [v3.2.13.1] - 2026-12-02

### Changed
- Upgrade to API Microgateway 3.2.13
- Upgrade JDK to Temurin 17.0.21.1+2

## [v3.2.11.1] - 2026-11-13

### Changed
- Upgrade to API Microgateway 3.2.11
- Upgrade JDK to Temurin 17.0.21+9 to remove the compromised eMudhra (emSign ECC Root CA - G3) and AAA Certificate Services roots from the JRE trust store

## [v3.2.10.1] - 2024-12-17

### Changed
- Upgrade to API Microgateway 3.2.10 (refer to [issue](https://github.com/wso2/docker-mg/issues/59))

## [v3.2.9.4] - 2024-08-30

### Changed
- Upgrade Alpine base image to 3.19.4 and Ubuntu base image to 24.04 (refer to [issue](https://github.com/wso2/docker-mg/issues/56))

## [v3.2.9.3] - 2024-07-29

### Changed
- Upgrade JDK version to 17 (refer to [issue](https://github.com/wso2/docker-mg/issues/53))

## [v3.2.9.2] - 2024-02-15

### Changed
- Upgrade Alpine Base Image (refer to [issue](https://github.com/wso2/docker-mg/issues/48))

## [v3.2.9.1] - 2024-01-10

### Changed
- Upgrade to API Microgateway 3.2.9 (refer to [issue](https://github.com/wso2/docker-mg/issues/46))

## [v3.2.8.2] - 2023-12-08

### Changed

- Upgrade Alpine Base Image and Remove Unnecessary Packages (refer to [issue](https://github.com/wso2/docker-mg/issues/43))

## [v3.2.8.1] - 2023-10-03

### Changed

- Upgrade to API Microgateway 3.2.8 (refer to [issue](https://github.com/wso2/docker-mg/issues/38))
- Upgrade JRE to the latest version (refer to [issue](https://github.com/wso2/docker-mg/issues/39))
- Upgrade Ubuntu version to 22.04 (refer to [issue](https://github.com/wso2/docker-mg/issues/40))

## [v3.2.7.1] - 2023-04-24

### Changed

- Upgrade to API Microgateway 3.2.7 (refer to [issue](https://github.com/wso2/docker-mg/issues/35))

## [v3.2.6.1] - 2023-01-30

### Changed

- Upgrade to API Microgateway 3.2.6 (refer to [issue](https://github.com/wso2/docker-mg/issues/33))


## [v3.2.5.1] - 2022-08-08

### Changed

- Upgrade to API Microgateway 3.2.5 (refer to [issue](https://github.com/wso2/docker-mg/issues/27))
- Upgrade Alpine Base Image and JRE to latest (refer to [issue](https://github.com/wso2/docker-mg/issues/28))

## [v3.2.4.2] - 2022-06-13

### Changed

- Upgrade to API Microgateway 3.2.4 (refer to [issue](https://github.com/wso2/docker-mg/issues/18))

## [v3.2.3.1] - 2021-07-15

### Changed

- Upgrade to API Microgateway 3.2.3 (refer to [issue](https://github.com/wso2/docker-mg/issues/14))

## [v3.2.1.2] - 2021-04-10

### Changed

- Upgrade base image packages during the build (refer to [issue](https://github.com/wso2/docker-mg/issues/9))

## [v3.2.1.1] - 2020-10-27

### Changed

- Upgrade to jdk8u265-b01 (refer to [issue](https://github.com/wso2/docker-mg/issues/4))
- Upgrade ubuntu base image to 20.04 (refer to [issue](https://github.com/wso2/docker-mg/issues/4))
- Upgrade to API Microgateway 3.2.1 (refer to [issue](https://github.com/wso2/docker-mg/issues/5))
- Remove `--no-check-certificate` from DockerFiles (refer to [issue](https://github.com/wso2/docker-mg/issues/6))

For detailed information on the tasks carried out during this release, please see the GitHub milestone
[v3.2.1.1](https://github.com/wso2/docker-mg/milestone/2?closed=1).

## [v3.2.0] - 2020-10-12

### Environments

- Successful evaluation using Docker Engine Community version `19.03.12` (both client and server)

### Added

- Alpine and Ubuntu based Docker resources for WSO2 API Microgateway (refer to [issue](https://github.com/wso2/docker-mg/issues/2))

For detailed information on the tasks carried out during this release, please see the GitHub milestone
[v3.2.0](https://github.com/wso2/docker-mg/milestone/1?closed=1).

[v3.2.0]: https://github.com/wso2/docker-mg/compare/9405bc5...v3.2.0
[v3.2.1.1]: https://github.com/wso2/docker-mg/compare/v3.2.0...v3.2.1.1
[v3.2.1.2]: https://github.com/wso2/docker-mg/compare/v3.2.1.1...v3.2.1.2
[v3.2.3.1]: https://github.com/wso2/docker-mg/compare/v3.2.1.2...v3.2.3.1
[v3.2.4.2]: https://github.com/wso2/docker-mg/compare/v3.2.3.1...v3.2.4.2
[v3.2.5.1]: https://github.com/wso2/docker-mg/compare/v3.2.4.2...v3.2.5.1
[v3.2.6.1]: https://github.com/wso2/docker-mg/compare/v3.2.5.1...v3.2.6.1
[v3.2.7.1]: https://github.com/wso2/docker-mg/compare/v3.2.6.1...v3.2.7.1
[v3.2.8.1]: https://github.com/wso2/docker-mg/compare/v3.2.7.1...v3.2.8.1
[v3.2.8.2]: https://github.com/wso2/docker-mg/compare/v3.2.8.1...v3.2.8.2
[v3.2.9.3]: https://github.com/wso2/docker-mg/compare/v3.2.9.2...v3.2.9.3
[v3.2.9.4]: https://github.com/wso2/docker-mg/compare/v3.2.9.3...v3.2.9.4
[v3.2.10.1]: https://github.com/wso2/docker-mg/compare/v3.2.9.4...v3.2.10.1
[v3.2.11.1]: https://github.com/wso2/docker-mg/compare/v3.2.10.1...v3.2.11.1
[v3.2.13.1]: https://github.com/wso2/docker-mg/compare/v3.2.11.1...v3.2.13.1
