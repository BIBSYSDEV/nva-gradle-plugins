# Publishing & Usage Guide

## Publishing a release

1. Update `version` in `build.gradle.kts` in a pull request, and merge it.
2. Every push to `main` starts the `maven-central.yml` workflow, which calls the shared [publish workflow](https://github.com/BIBSYSDEV/nva-github-workflows#publishing-to-maven-central).
   It stops here when the version is already on Maven Central, so only a new version goes on.
3. The publish job waits for approval in the environment `maven-central`.
   Someone in [nva-backend](https://github.com/orgs/BIBSYSDEV/teams/nva-backend) other than the person who merged approves it under "Review deployments" in the workflow run.
4. The publish job signs and publishes to Maven Central.
   Only this job gets the secrets, and it runs no tests or formatters and uses no cache.
5. Artifacts appear on Maven Central within ~10-30 minutes
6. Create a GitHub release for the version, which also tags `main`:
   ```bash
   gh release create v1.0.1 --title v1.0.1 --generate-notes --target main
   ```

If you use [mise](https://mise.jdx.dev), `mise run publish:release` does step 6 for you.
It shows the latest release and the `version` in `build.gradle.kts` on main, then creates the release for that version once you confirm.
`mise run publish:versions` shows the same two versions on its own.

## Testing locally

Publish to your local Maven repository:

```bash
./gradlew publishToMavenLocal -PlocalBuild
```

`-PlocalBuild` adds a `-local` suffix to `version` (e.g. `1.0.14-local`), so the local build cannot be mistaken for the release on Maven Central.
Use that version in the consuming project.
`mise run publish:local` runs the same command.

Then in the consuming project's `settings.gradle`, add `mavenLocal()` to the plugin repositories:

```groovy
pluginManagement {
    repositories {
        mavenLocal()
        mavenCentral()
        gradlePluginPortal()
    }
    resolutionStrategy {
        eachPlugin {
            if (requested.id.id.startsWith('nva.')) {
                useModule("com.github.bibsysdev:nva-gradle-plugins:${requested.version}")
            }
        }
    }
}
```

If the consuming project has a `build-logic` module, also add `mavenLocal()` to its `repositories` block.

Remember to remove `mavenLocal()` before committing.

## Publishing secrets

The GitHub environment `maven-central` in this repository holds four secrets.
[nva-commons](https://github.com/BIBSYSDEV/nva-commons) and [nva-language-java](https://github.com/BIBSYSDEV/nva-language-java) each have their own environment with a copy of the same values.
To rotate them, paste the new values into all three repositories.

| Secret             | Description                               |
| ------------------ | ----------------------------------------- |
| `OSSRH_USERNAME`   | Sonatype Central user token username      |
| `OSSRH_PASSWORD`   | Sonatype Central user token password      |
| `SIGNING_KEY`      | ASCII-armored GPG private key for signing |
| `SIGNING_PASSWORD` | Passphrase for the GPG key                |

When pasting the GPG key, ensure there is a trailing newline after `-----END PGP PRIVATE KEY BLOCK-----`.
