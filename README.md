# Sonar Update Center [![Build Status](https://github.com/SonarSource/sonar-update-center/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/SonarSource/sonar-update-center/actions/workflows/build.yml)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=org.sonarsource.update-center%3Asonar-update-center&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=org.sonarsource.update-center%3Asonar-update-center) [![AI Code Assurance](https://sonarcloud.io/api/project_badges/ai_code_assurance?project=org.sonarsource.update-center%3Asonar-update-center)](https://sonarcloud.io/summary/new_code?id=org.sonarsource.update-center%3Asonar-update-center)

## Use as a library

```
<dependency>
    <groupId>org.sonarsource.update-center</groupId>
    <artifactId>sonar-update-center</artifactId>
    <version>(latest)</version>
</dependency>
```

## Use as a mojo

### Setup

First, build and install locally.

```bash
mvn clean install -DskipTests
```

You will need the update center properties, which you can find [here](https://github.com/SonarSource/sonar-update-center-properties/) (adapt the `-DinputFile` parameter below accordingly).

### To generate metadata files

```bash
mvn org.sonarsource.update-center:sonar-update-center-mojo:LATEST:generate-metadata \
    -DinputFile=../sonar-update-center-properties/update-center-source.properties \
    -DoutputDir=output
```

To quickly check the properties related to SonarQube releases, use the degraded mode (`-Ddegraded=true`). This
does not download any plugin, and writes the output file without plugin properties:

```bash
mvn org.sonarsource.update-center:sonar-update-center-mojo:LATEST:generate-metadata \
    -DinputFile=../sonar-update-center-properties/update-center-source.properties \
    -DoutputDir=output \
    -Ddegraded=true
```

### To generate html

This will generate html snippets for every plugins plus the compatability matrix

```bash
mvn org.sonarsource.update-center:sonar-update-center-mojo:LATEST:generate-html \
    -DinputFile=../sonar-update-center-properties/update-center-source.properties \
    -DoutputDir=output
```

### To generate json files

```bash
mvn org.sonarsource.update-center:sonar-update-center-mojo:LATEST:generate-json \
    -DinputFile=../sonar-update-center-properties/update-center-source.properties \
    -DoutputDir=output
```

### License

Copyright 2010-2025 SonarSource.

Licensed under the [GNU Lesser General Public License, Version 3.0](http://www.gnu.org/licenses/lgpl.txt)
