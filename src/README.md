```markdown
# Bank Application Source Code

This directory is intended to contain the Bank Application source code.

## Purpose

The application source code is used by Maven to build the WAR package.

## Build Process

1. Jenkins checks out the source code from GitHub.
2. Maven compiles and packages the application.
3. The generated WAR file is used for Tomcat and Docker deployment.

## Note

Add the actual Bank Application source files here, following the original project's Maven directory structure.

Typical Maven structure:

```text
src/
├── main/
│   ├── java/
│   ├── resources/
│   └── webapp/
└── test/
    └── java/
```
```
