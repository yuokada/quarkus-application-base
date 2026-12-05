# Quarkus Application Base
[![Maven Central Version](https://img.shields.io/maven-central/v/io.github.yuokada/quarkus-application-base)](https://central.sonatype.com/artifact/io.github.yuokada/quarkus-application-base)



**Quarkus Application Base** is a foundational Maven parent POM that streamlines the development of Quarkus applications.
It centralizes dependency and plugin management, enforces consistent configurations, and promotes best practices across multiple projects.

## Usage
This project serves as a template for creating Quarkus-based REST applications with a standardized structure and configuration.

```xml
  <parent>
    <groupId>io.github.yuokada</groupId>
    <artifactId>quarkus-application-base</artifactId>
    <version>${LATEST_VERSION}</version>
  </parent>
```

---

## 🚀 Features

- **Centralized Dependency Management**: Utilizes Quarkus BOM to ensure consistent versions across modules.
- **Plugin Management**: Defines common Maven plugins and configurations, reducing redundancy.
- **Standardized Build Configurations**: Sets default Java version, encoding, and other essential properties.
- **Multi-Module Support**: Facilitates the organization of complex projects with multiple modules.
- **Extensibility**: Easily extendable to accommodate project-specific needs.

---

## 📚 Resources

- [Quarkus Official Documentation](https://quarkus.io/guides/)
- [Quarkus Maven Plugin Guide](https://quarkus.io/guides/maven-tooling)
- [Creating Your First Quarkus Application](https://quarkus.io/guides/getting-started)

---

## 🤝 Contributing

Contributions are welcome! If you have suggestions or improvements, feel free to open an issue or submit a pull request.

---

## 📝 License

This project is licensed under the [MIT License](LICENSE).

---

Feel free to modify this `README.md` to better suit your project's specifics or to add more detailed instructions as needed.

## For me

### How to release

Releases publish this parent POM to Maven Central using `maven-release-plugin` and GitHub Actions.
Use JDK 21 and ensure all intended changes are committed before starting.
The repository must have these GitHub Actions secrets configured:
`CENTRAL_USERNAME`, `CENTRAL_PASSWORD`, `GPG_PRIVATE_KEY`, and `GPG_PASSPHRASE`.

For an interactive release, use the original commands below. Maven prompts for the
release version, tag, and next development version. Review the generated commits
and tag before running the push command.

```shell
./mvnw clean release:clean release:prepare
git push --follow-tags
```

For a release with explicit versions, follow the detailed steps below.
The following example releases `14-SNAPSHOT` as `14`, creates tag `v14`, and sets the next development version to `15-SNAPSHOT`.
Adjust these versions for subsequent releases.

1. Update `master` and verify the build:

   ```shell
   git switch master
   git pull --ff-only origin master
   java -version
   ./mvnw clean verify
   ```

2. Create the release commits and tag locally:

   ```shell
   ./mvnw -B release:clean release:prepare \
     -DreleaseVersion=14 \
     -DdevelopmentVersion=15-SNAPSHOT \
     -Dtag=v14
   ```

   The POM sets `pushChanges=false`, so this command does not push the commits or tag.

3. Review the release and push it:

   ```shell
   git log -2 --oneline
   git show v14:pom.xml
   git diff HEAD~2 HEAD -- pom.xml
   git push origin master --follow-tags
   ```

4. In [GitHub Actions](https://github.com/yuokada/quarkus-application-base/actions),
   confirm that **Publish to Maven Central** succeeds for tag `v14`.
   The tag push triggers signing and automatic publication; no local `release:perform` is required.
   Confirm that version `14` is available on
   [Maven Central](https://central.sonatype.com/artifact/io.github.yuokada/quarkus-application-base)
   before updating downstream projects to use `<version>14</version>`.
