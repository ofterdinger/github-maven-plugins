
# GitHub Maven Plugins [![PR Voter build](https://github.com/ofterdinger/github-maven-plugins/actions/workflows/maven.yml/badge.svg?branch=main)](https://github.com/ofterdinger/github-maven-plugins/actions/workflows/maven.yml)

Collection of [Maven](http://maven.apache.org/) plugins that integrate with GitHub.
These plugins are built on top of [API v3](http://developer.github.com/) through the
[GitHub Java library](https://github.com/eclipse/egit-github/tree/master/org.eclipse.egit.github.core).

Released builds are available from [Maven Central](http://search.maven.org/#search%7Cga%7C1%7Cde.ofterdinger.maven.plugins).

## Core Configuration

The plugins support several configuration options that can either be expressed
in your project's POM file or in your `settings.xml` file. Where you put the
plugin settings depends on whether you want a specific setting to be configured
globally or on a per-project basis.

All GitHub Maven plugins support the following core configuration elements.

The notation below shows the plugin configuration property name followed
by the settings configuration property in parentheses.

* `host` (`github.global.host`)
  * Domain of GitHub API calls (defaults to `api.github.com`)
* `oauth2Token` (`github.global.oauth2Token`)
  * OAuth2 access token for API authentication
  * [More about GitHub OAuth support](http://developer.github.com/v3/oauth/)
* `userName` (`github.global.userName`)
  * GitHub user name used for API authentication
* `password` (`github.global.password`)
  * GitHub password used for API authentication
* `server` (`github.global.server`)
  * Id of the `server` element from the `settings.xml`. To use standard authentication
    set  the `username` and `password` elements in the `servers` section of your
    `settings.xml` file along with an `id`. Configure an OAuth2 token by leaving the
    `username` element blank/missing and just specify the token in the `password` element.
  * This option should be used **instead of** configuring any of `userName`, `password`
    or `oauth2Token` in the plugin `configuration` element or as a properties.
* `repositoryName`
  * Name of repository
* `repositoryOwner`
  * Owner of repository

*Note:* `repositoryOwner` property and `repositoryName` are optional and will be
inferred from the following properties if not specified

 * `project.scm.url`
 * `project.scm.connection`
 * `project.scm.developerConnection`
 * `project.url`

### Authentication Example

#### settings.xml

```xml
<servers>
  <server>
    <id>github</id>
    <username>GitHubLogin</username>
    <password>GitHubPassw0rd</password>
  </server>
</servers>
```
or
```xml
<servers>
  <server>
    <id>github</id>
    <password>OAUTH2TOKEN</password>
  </server>
</servers>
```

#### pom.xml

```xml
<properties>
  <github.global.server>github</github.global.server>
</properties>
```

## [Site Plugin](http://github.github.com/maven-plugins/site-plugin)
Maven plugin that commits files generated and updates a specific branch
reference in a GitHub repository.  This plugin can be used to deploy a created
Maven site to a `gh-pages` branch so that it can be served statically as a
GitHub Project Page.  The plugin has a `site` goal and is configured with a goal
prefix of `ghSite`.

### Configuration

* `branch`
  * Branch ref that will be updated to commit made
  * Default: `refs/heads/gh-pages`
* `message`
  * Message used for commit
* `outputDirectory`
  * Directory that includes and excludes will be relative to
  * Defaults to `siteOutputDirectory` or `project.reporting.outputDirectory`
* `includes`
  * Sub-elements will be treated as patterns to include from the
    `outputDirectory`
* `excludes`
  * Sub-elements will be treated as patterns to exclude from the
    `outputDirectory`
* `path`
  * Path relative to the root of the repository that all blobs should be
    relative to
* `force` (`github.site.force`)
  * `true` | `false` (default: `false`)
  * Whether to force a ref update, default is fast-forwards only
* `merge` (`github.site.merge`)
  * `true` | `false` (default: `false`)
  * Whether to merge with the current tree or completely replace the tree that
    the commit points to
* `dryRun` (`github.site.dryRun`)
  * `true` | `false` (default: `false`)
  * Log what blobs, tree, and commits *would* be created without actually
    creating them
* `noJekyll` (`github.site.noJekyll`)
  * `true` | `false` (default: `false`)
  * Whether to always create a `.nojekyll` file at the root of the site if one
    doesn't already exist.  This setting should be enabled if your site contains
    any folders that begin with an underscore.

### Example
```xml
<build>
  <plugins>
    <plugin>
      <groupId>de.ofterdinger.maven.plugins</groupId>
      <artifactId>site-maven-plugin</artifactId>
      <version>0.1.2</version>
      <configuration>
        <message>Creating site for ${project.version}</message>
      </configuration>
      <executions>
        <execution>
          <goals>
            <goal>site</goal>
          </goals>
          <phase>site</phase>
        </execution>
      </executions>
    </plugin>
  </plugins>
</build>
```

To commit a created site run the following command:

`$ mvn site`

## Release to Maven Central

The manually triggered `.github/workflows/release.yml` workflow uses the Maven
Release Plugin and Sonatype's native `central-publishing-maven-plugin`. It checks
out `main`, sets up Java 21 and Maven 3.10.3, prepares and pushes the release,
publishes to Maven Central, and creates a GitHub Release with generated notes.
There are no custom release scripts or separate compatibility API transfer steps.

Both artifacts are released together:

| Artifact | Packaging |
| --- | --- |
| `de.ofterdinger.maven.plugins:github-maven-plugins-parent` | `pom` |
| `de.ofterdinger.maven.plugins:site-maven-plugin` | `maven-plugin` |

The `release` profile enables the native publishing extension and retains GPG
signing, sources, and Javadoc generation. Unlike the parent POM, the plugin JAR
must include sources and Javadoc JARs for Maven Central. Normal builds and
snapshot publishing do not enable the release extension.

### One-time GitHub setup

1. Open the **repository's** Settings tab, not your personal account settings.
   Create an environment named **`maven-central`** under **Environments → New
   environment**. [Open the environment settings directly](https://github.com/ofterdinger/github-maven-plugins/settings/environments).
   Configure required reviewers and restrict deployments to `main`. The workflow
   references the environment but does not create its protection rules.
2. Add the following environment secrets:

   | Secret | Value |
   | --- | --- |
   | `OSSRH_USERNAME` | Central Portal token username |
   | `OSSRH_TOKEN` | Central Portal token password |
   | `MAVEN_GPG_PRIVATE_KEY` | Complete ASCII-armored private signing key |
   | `MAVEN_GPG_PASSPHRASE` | Signing key passphrase |
   | `RELEASE_GITHUB_TOKEN` (when needed) | Token for an approved identity allowed to push to protected `main` |

   Generate Central credentials at <https://central.sonatype.com/usertoken>.
   Use a Portal token, not legacy OSSRH credentials, and ensure its owner has
   publishing rights for the namespace covering `de.ofterdinger.maven.plugins`.
   Repository secrets under **Settings → Secrets and variables → Actions** also
   work, but environment secrets with the same names take precedence.
3. Ensure the release identity can push commits and tags under your repository
   protection rules. The workflow uses `GITHUB_TOKEN` unless an optional
   `RELEASE_GITHUB_TOKEN` is provided; `contents: write` does not bypass required
   status checks.

Secrets and environment settings are separate for this repository; adding the
workflow does not copy them from another project. If the Settings tab is missing,
you need repository administrator access. Environment availability for private
repositories depends on your GitHub plan.

### Export the signing key

Use your existing GPG key, or create one with `gpg --full-generate-key`. For a new
key, RSA 4096 bits with an expiration date and strong passphrase is suitable.
List your keys and find the long hexadecimal fingerprint below the `sec` line:

```bash
gpg --list-secret-keys --keyid-format LONG --fingerprint
```

On macOS, replace `YOUR_FINGERPRINT` with that value and copy the private key
directly to the clipboard:

```bash
gpg --armor --export-secret-keys YOUR_FINGERPRINT | pbcopy
```

Paste the complete value, including the `BEGIN/END PGP PRIVATE KEY BLOCK` lines,
into `MAVEN_GPG_PRIVATE_KEY`. Store its passphrase as `MAVEN_GPG_PASSPHRASE`, then
clear the clipboard and publish the corresponding public key for validation:

```bash
pbcopy </dev/null
gpg --keyserver hkps://keyserver.ubuntu.com --send-keys YOUR_FINGERPRINT
```

Never commit or log the private key. Keep a secure backup. The workflow uses the
Maven GPG Plugin's Bouncy Castle signer and passes secrets through environment
variables, not command-line arguments.

### Protected branches and the release token

An error such as `GH006: Protected branch update failed` with required status
checks means GitHub rejected the release commit, not that signing failed. Checks
on the previous commit do not satisfy requirements on the newly created commit.

If repository policy exempts administrators, use a token from an account that
already has repository admin access. Create a **fine-grained personal access
token** under your personal **Settings → Developer settings → Personal access
tokens**, with:

- **Resource owner:** `ofterdinger`.
- **Repository access:** only `github-maven-plugins`.
- **Permissions → Repository permissions → Contents:** **Read and write**. Use
  **Add permissions** and search for **Contents** if it is not listed.

This [prefilled token link](https://github.com/settings/personal-access-tokens/new?name=Maven%20Release&target_name=ofterdinger&contents=write)
selects the owner and Contents write permission; verify the repository selection
and expiration, generate the token, obtain organization approval if required,
and store it as `RELEASE_GITHUB_TOKEN`.

The permission does not grant admin access or bypass rights. If administrators
must also satisfy the checks, use an explicitly approved release identity or a
pull-request-based process instead. Keep required checks enabled.

### Run a release

1. Merge the intended changes into `main` and wait for CI to pass.
2. Select **Actions → Release → Run workflow**, choosing branch `main`.
3. Leave the version inputs empty to use Maven's defaults, or override either:
   - Release version: POM version without `-SNAPSHOT`.
   - Development version: the selected release's next patch with `-SNAPSHOT`.
4. Approve the environment deployment when prompted.
5. Check the Actions logs, Maven Central, and the GitHub Release.

For a POM version of `0.1.7-SNAPSHOT`, the defaults are release `0.1.7`, tag
`v0.1.7`, and next development version `0.1.8-SNAPSHOT`. Maven provides the version
policy; the workflow reads `scm.tag` from `release.properties`, so `RELEASE_TAG`
already includes `v`. The release version must be unused. Only one release job
runs at a time, and a new request does not cancel an active release.

The workflow runs Maven's standard signed `clean verify` during preparation and
automatically publishes after Portal validation, waiting until publication
finishes. It creates the GitHub Release only afterward. The default
`GITHUB_TOKEN` generally does not trigger other push-based workflows for release
commits or tags.

If a run fails, inspect Git tags, `main`, and the Central Portal before retrying.
Do not blindly repeat preparation after a tag has been pushed. If Central
publication succeeded but GitHub Release creation failed, create only the GitHub
Release for the existing tag; never republish an immutable Maven Central version.

### Snapshot publishing

Enable **SNAPSHOTs** for the namespace at
<https://central.sonatype.com/publishing/namespaces>. The **Publish Snapshot**
workflow runs for merged pull requests or a manual dispatch, using Maven Deploy
Plugin and `https://central.sonatype.com/repository/maven-snapshots/`.

Its Maven server ID is `central`, with an explicit credential origin of
`https://central.sonatype.com`. Maven 3.10 otherwise associates `central` with its
default download repository and can withhold credentials from the snapshot
endpoint, causing HTTP `401`. Keep `OSSRH_USERNAME` and `OSSRH_TOKEN` available
as repository secrets for the snapshot workflow; it does not use the release
environment. Snapshot publishing requires no manual Portal publication step.

See [native Maven publishing](https://central.sonatype.org/publish/publish-portal-maven/)
and [snapshot publishing](https://central.sonatype.org/publish/publish-portal-snapshots/)
for the Sonatype documentation.

# License
* [MIT License](http://www.opensource.org/licenses/mit-license.php)
