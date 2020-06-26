
You can passit it via -D
```
test {
    systemProperty "env", System.getProperty("env")
}
```

Then run Gradle CLI command:
```bash
mvn test -Denv=dev
mvn test -Denv=sit
```

or alternatively,

You can passit it via -P

```
test {
    systemProperty "env", project.getProperty("env")
}
```