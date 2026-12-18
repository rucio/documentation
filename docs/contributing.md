---
id: contributing
title: Contributing Guide
sidebar_label: Contributing Guide
---

## Thank you for participating

The following is a set of rules for contributing to **Rucio** and its
packages. Use your best judgment, and feel free to propose changes to this
document.

If you have questions, you can reach the core development team on our
[__Mattermost__](mattermost.md) channel.

## What should I know before I get started

A contribution can be either a **patch** or a **feature**.

* **Patches** include bug fixes and minor changes to the code and are usually
  released every two weeks.
* **Features** include major developments or potentially disruptive changes and
  are included in major releases several times a year.

If you are planning a larger development, we encourage you to discuss it
with the relevant [component lead](component_leads.md) before starting the
implementation. This allows us to discuss the proposed approach, identify
potential overlaps with ongoing developments and coordinate the development
effort.

Our [Development Planning](developer/development_planning.md) document
describes how development priorities are established within the Rucio
project. Contributions outside the themes and activities identified in the
Medium-Term Plan and Plan of Work are equally welcome.

The [__repository__](https://github.com/rucio/rucio/) consists of different
branches:

* the **master** branch includes the development for the next major version.
* the **release-…** branches include the patch/minor development of the
  releases.

Release branches only exist for the currently maintained release
versions.

Generally all [__pull requests__](https://github.com/rucio/rucio/pulls) are to
be created against the Rucio **master** branch. Features will end up in the
upstream **master** only and patches are cherry-picked to the maintained
releases if applicable. Release-specific changes are excluded from that rule and
might be needed if e.g. cherry-picking to the last release was not successful.

The following figure might help you with an overview:

![Branching Strategy Graph](/img/branching_strategy.svg)

You are expected to read, and follow, the [Rucio AI Policy](./developer/ai_policy.md) when
contributing (Creating code, documentation, etc.) to the project.

## How can I Contribute

### 1. Prerequisite

* Ensure you add your name (and organisation) to our list of [__contributors__](about_our_contributors.md).

* Fork the [__repository__](https://github.com/rucio/rucio/) on
  Github.

* Clone the repository to your development machine and configure it:

  ```bash
  git clone https://github.com/<YOUR_USER>/rucio/
  cd rucio
  git remote add upstream https://github.com/rucio/rucio.git
  ```

* **Optional: Install Git Hooks**

  The [`pre-commit` python](https://pre-commit.com/) package is configured
  for this repository. The `pre-commit` hook checks the syntax and format of the
  files before committing. This saves time in the development process, since
  minor errors are noticed before submission.

  To install the package and activate the hooks for the project:

  ```bash
  pip install pre-commit
  pre-commit install
  ```

  To enable full local checks, install instead `commit-msg` and `pre-push` hook types too:

  ```bash
  pre-commit install --hook-type pre-commit --hook-type commit-msg --hook-type pre-push
  ```

  More information [please view the pre-commit documentation](https://pre-commit.com/#confining-hooks-to-run-at-certain-stages)

### 2. Create an Issue

Please ensure that an [__issue__](https://github.com/rucio/rucio/issues/new)
exists before submitting your contribution as a pull request. The issue should
describe the motivation, proposed modification and expected results.
Discussions concerning the implementation should generally take place in the
issue.

All issues are subject to our [Issue Management](developer/issue_management.md)
guidelines. Opening an issue does not automatically imply its inclusion in a
particular release. The selection of development issues for a major release
is described in the
[Development Planning](developer/development_planning.md#major-release-roadmap)
document.

No pull request will be merged without an associated issue (release notes
are generated from issues). Each issue gets a **unique issue number**.

### 3. Commit your changes

Create a local branch that corresponds to the issue, then commit your changes using the Conventional Commits format. All commits must follow the format described in the [Conventional Commits](#conventional-commits) section below and include proper git trailers for issue tracking.

**Basic commit format:**
```bash
git commit -m "<type>(<scope>): <description>" --trailer "Closes: #<issue_number>"
```

**Example:**
```bash
git commit -m "feat(Transfers): Group bulk transfers by authentication method" --trailer "Closes: #8199"
```

Add additional explanations to the body of the commit, such as motivation for
certain decisions and background information. [Here are some general rules.](https://cbea.ms/git-commit/).

Using multiple commits is encouraged as long as they achieve an independent,
well-defined, change and are well-described. Otherwise multiple commits should
be squashed.

#### **Conventional Commits**

Rucio enforces the [Conventional Commits](https://www.conventionalcommits.org/) specification to ensure consistent and meaningful commit messages across the project. This is enforced through [commitlint](https://commitlint.js.org/) during CI checks and can be enabled locally via pre-commit hooks.

**Commit Message Format:**
```
<type>(<scope>): <description>

[optional body]

[footer(s)]
```

**Rules:**

1. **Type**: Must be one of the following allowed types:

   | Type | Category | Description |
   |------|----------|-------------|
   | `feat` | Functional | Introduces a new feature or capability (including changes resulting from removing a functionality) |
   | `fix` | Functional | Corrects a bug or unexpected behavior |
   | `docs` | Non-functional | Updates documentation or code comments |
   | `style` | Non-functional | Formatting, whitespace, or cosmetic changes |
   | `refactor` | Non-functional | Restructures code without changing its behavior |
   | `test` | Non-functional | Adds, updates, or fixes tests |
   | `ci` | Non-functional | Modifies CI/CD pipelines or scripts |
   | `revert` | Non-functional | Undoes a previous commit |

<details>
<summary><strong>Quick guide: How to choose the right type</strong></summary>

Ask yourself these questions in order:

1. Are you adding a **new feature or capability** that didn't exist before? → `feat`
2. Are you fixing **broken or incorrect behavior**? → `fix`
3. Are you **only updating documentation** (README, docstrings, comments)? → `docs`
4. Are you making **cosmetic changes** like formatting, whitespace, or linting fixes? → `style`
5. Are you **reorganizing or cleaning up code** without changing what it does? → `refactor`
6. Are you **adding, updating, or fixing tests**? → `test`
7. Are you modifying **CI/CD pipelines, workflows, or build scripts**? → `ci`
8. Are you **reverting a previous commit**? → `revert`

> **Tip:** If none of these fit, consider splitting your commit into smaller, focused changes.

</details>

2. **Scope**: Must be one of the predefined Rucio components (PascalCase). The available scopes are:
   - `Auth`: Authentication & Authorisation
   - `Clients`: Client libraries and tools
   - `Consistency`: Consistency checks
   - `Core`: Core & Internals
   - `Database`: Database-related changes
   - `DatasetDeletion`: Dataset deletion functionality
   - `Deletion`: File deletion functionality
   - `DIRAC`: DIRAC integration
   - `Containerization`: Docker, Kubernetes, and container-related functionality
   - `Documentation`: Documentation updates
   - `LifetimeModel`: Life time model processing
   - `Messaging`: Messaging system
   - `Metadata`: Metadata workflows
   - `Monitoring`: Monitoring, observability, and traces
   - `MultiVO`: Multi-VO functionality
   - `OpenData`: Open data functionality
   - `Policies`: Policy management
   - `Probes`: Probes & Alarms
   - `Protocols`: Upload, Download, Deletion protocols
   - `Rebalancing`: Data rebalancing
   - `Recovery`: Data recovery
   - `Replicas`: Replica workflows
   - `API`: REST & API
   - `Rules`: Replication rules and rule daemons
   - `Subscriptions`: Subscription daemon
   - `Testing`: Regression tests, Unit tests, and CI
   - `Transfers`: Transfer daemons
   - `WebUI`: Web user interface

   **Note**: Any changes to this list should also be applied to the [GitHub labels](https://github.com/rucio/rucio/issues/labels) and the [commitlint config](https://github.com/rucio/rucio/blob/master/commitlint.config.js)

3. **Description**:
   - Should not end with a period
   - Should be concise but descriptive
   - Use imperative mood ("add feature" not "added feature")

4. **Line Length**: Header must not exceed 100 characters to prevent truncation in GitHub UI

**Examples:**
```bash
feat(Transfers): Group bulk transfers by authentication method
fix(Core): Fix exception when attaching nonexistent DID to container
docs(Documentation): Update API endpoint descriptions
style(Transfers): Touch up comments
refactor(Transfers): Simplify group key construction
```

**Choosing the Right Type:**

Sometimes it's unclear which type to use. Consider the **intent** and **impact** of your change:

| Ambiguity | Choose | When |
|-----------|--------|------|
| `style` vs `refactor` | `style` | Formatting, whitespace, comment tweaks |
| `style` vs `refactor` | `refactor` | Modernizing syntax, restructuring code |
| `fix` vs `refactor` | `fix` | Correcting incorrect behavior |
| `fix` vs `refactor` | `refactor` | Improving code without fixing a bug |
| `docs` vs `style` | `docs` | Updating documentation files or docstrings |
| `docs` vs `style` | `style` | Minor comment formatting within code |
| `test` vs `fix` | `fix` | Fixing flaky test due to race condition |
| `test` vs `fix` | `test` | Adding new test cases or correcting test logic |

**Examples:**

| Scenario | Preferred | Rationale |
|----------|-----------|-----------|
| Replacing `Union[X, None]` with `Optional[X]` across 60+ files | `refactor(Core): Remove deprecated constructs from the typing module` | Modernizes codebase to newer Python conventions |
| Adding type hints to function signatures | `refactor(Core): Add type hints to transfer functions` | Improves code without changing behavior |
| Fixing a test that fails intermittently due to timing | `fix(Testing): Resolve judge evaluator test flakiness` | Corrects broken behavior in test suite |
| Adding new test cases for edge cases | `test(Testing): Add tests for attaching nonexistent DIDs` | Extends test coverage |
| Updating README with new installation steps | `docs(Documentation): Update installation instructions` | Documentation-only change |
| Fixing typos in code comments | `style(Core): Fix typos in transfer module comments` | Minor stylistic improvement |

#### **Breaking Changes**

According to the release policy, Rucio versions within one release line are expected to be backwards compatible.
Furthermore, the Rucio server must guarantee compatibility with even older versions of the Rucio client.
To assist identifying breaking changes, such commits must use `!` after the type/scope in the header and include a corresponding `BREAKING CHANGE` footer.

**Format:**
```
<type>(<scope>)!: <description>

[optional body]

BREAKING CHANGE: <description of the breaking change and its impact>
```

**Requirement:** A breaking change commit must include **both** the `!` marker in the header (e.g., `feat(Core)!: ...`) **and** a `BREAKING CHANGE` footer with a description explaining the impact.

**Example:**
```bash
refactor(Core)!: Make session a mandatory keyword-only argument

BREAKING CHANGE: The session argument is now mandatory and keyword-only
for all core functions. Callers must explicitly pass session=<session>
instead of relying on positional arguments or default values.
Closes: #5947
```

A breaking change is one that requires additional consideration during deployment.
For operators, this may mean applying a database migration or adjusting a configuration file.
For users (both individuals and systems), this may mean adapting the interactions between them and Rucio.

Below is a list of areas that _may_ contain breaking changes.
Should a contribution touch these components, please ensure any sort of breaking change is clearly marked.

* Database
  * Schema changes
* Interfaces
  * CLI commands and command-line arguments
  * Python client API
  * REST API
  * Interface for policy packages
  * Functional RSE attributes
  * Configuration files and options
  * Environment variables
  * Daemon command-line arguments
* Functionality
  * High-level features
  * Extensive and significant rewrites

:::note

The _introduction_ of a new command-line option, API, etc. is fine, provided that the default behaviour remains the same.
It is the _change_ or _removal_ that typically affects compatibility.

:::

#### **Git Trailers**

All commits must reference a GitHub issue using git trailers. This ensures proper traceability and automatic issue closure.

**Note:** Do not add empty lines between trailers; trailers must be a contiguous block at the end of the commit message.

**Tip:** Avoid adding `Closes:` to every commit in a PR. Use `Issue:` for intermediate commits, and reserve `Closes:` for the commit you intend to close the issue.

**Supported Trailers:**
- `Closes: #<issue_number>` - Automatically closes the issue when PR is merged
- `Issue: #<issue_number>` - References an issue without closing it

**Adding Git Trailers:**

**Method 1: Using git commit command**
```bash
git commit -m "feat(Transfers): Group bulk transfers by authentication method" --trailer "Closes: #8199"
```

**Method 2: Adding to commit body**
```bash
git commit -m "feat(Transfers): Group bulk transfers by authentication method

The authentication method is a property of the FTS job. If Rucio does
not partition the transfers based on it, then some may be done with an
incorrect authentication method.

Closes: #8199"
```

**Complete Example:**
```bash
feat(Transfers): Group bulk transfers by authentication method

The authentication method is a property of the FTS job. If Rucio does
not partition the transfers based on it, then some may be done with an
incorrect authentication method.

Closes: #8199
```

*See the [original PR #8202](https://github.com/rucio/rucio/pull/8202) for reference.*

### 4. Push changes and create a Pull Request

Push the commit to your forked repository and create the pull request. A template
will guide you through the creation process, please fill out all required information. Try to
keep the Pull Request simple, it should achieve the single objective described
in the issue. Multiple enhancements/fixes should be split into multiple Pull
Requests.

While using the [__github
interface__](https://help.github.com/articles/creating-a-pull-request/) is the
default interface to create pull requests, you could also use GitHub’s
command-line wrapper [__hub__](https://hub.github.com) or the [__GitHub
CLI__](https://cli.github.com/).

The format of the pull request title must be:

```bash
<component>: <short_change_message> #<issue number>
```

### 5. Watch the Pull Request for reviews

Watch the pull request for comments and reviews. We expect that all continuous integration
test-cases run through, if they do not either close the pull request and re-submit
at a later time or fix them right away. Stale pull requests will be closed automatically.

For any pull requests update, please try to squash/amend your commits to avoid “in-between” commits.

## Automatic Testing

Every submitted pull request will automatically be run through automated testing
through continuous integration.
This testing includes multiple [suites of testing](https://github.com/rucio/rucio/tree/master/.github/workflows),
all of which are required to pass.
Please enable testing on your fork of the main repository to see the status of your tests as you develop.

###  Writing Tests

For every feature added, there should be a set of corresponding tests that verify
its functionality and integration with the rest of the codebase.

* Use fixtures (found in the tests/conftest.py) or temporary object factories
(tests/temp_factories.py) instead of making bare instances of rucio objects.
* Only write tests deterministically.
 Randomness produces [flaky tests](https://docs.pytest.org/en/7.1.x/explanation/flaky.html).
* Only write tests that are "stand alone" -
tests should be entirely self-contained besides for the before-mentioned fixtures and factories.
* If a test requires a configuration file changed,
[use a fixture to modify a mock-configuration file.](https://github.com/rucio/rucio/blob/master/tests/conftest.py#L510)
* If a test can interfere with another test
(use the same database table, interact with a queue), mark it as `noparallel`.
* If a test is specific to a VO, mark it as such using a [`skip_non_{vo}`](https://github.com/rucio/rucio/blob/master/lib/rucio/tests/common.py) fixture,
or mark it as `skip_multivo` if the test only is intended to work in single-vo settings.

## Human Review

Anyone is welcome to review merge requests and make comments!

The Rucio development team can approve, request changes, or close pull
requests. Merging of approved pull requests is done, after a second review,  by the Rucio
merge team.

## Coding Style

We use flake8 and pylint to sanitize our code. Please do the same before
submitting a pull request.

[A more indepth set of coding style guidelines can be found here.](/developer/dev_style_guide)
