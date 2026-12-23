<div align="center">

<h1>iDroid+ Development Handbook</h1>
<p><strong>Practical guidance for contributors and AI agents</strong></p>
<p><em>Extending possibilities. Engineering compatibility.</em></p>

</div>

These instructions apply to AI coding agents and human contributors working in this repository. They supplement, and do not replace, upstream documentation, component licenses, contribution requirements or maintainer decisions.

<table>
  <tr>
    <td align="center" width="33%">
      <strong>Independent project</strong><br>
      iDroid+ investigates improvements around the original <a href="https://github.com/tiann/iDroid">iDroid project</a>.
    </td>
    <td align="center" width="33%">
      <strong>Research target</strong><br>
      Samsung Galaxy S25 Ultra; research interest does not imply device support or a successful boot.
    </td>
    <td align="center" width="33%">
      <strong>Source of truth</strong><br>
      Verify upstream architecture, capabilities, build process and limitations before relying on them.
    </td>
  </tr>
</table>

## On this page

| Project and research | Engineering practice | Delivery and collaboration |
|:--|:--|:--|
| [01 · Project context](#01--project-context) · [04 · Architecture and research](#04--architecture-and-research-standards) | [05 · Coding standards](#05--coding-standards) · [06 · Device safety](#06--hardware-and-device-safety) | [08 · Git and change management](#08--git-and-change-management) · [09 · Documentation](#09--documentation-requirements) |
| [02 · Mandatory rules](#02--mandatory-rules) · [03 · First-run audit](#03--first-run-repository-audit) | [07 · Testing and verification](#07--testing-and-verification) | [10 · Agent workflow](#10--ai-agent-workflow) · [11 · Multiple agents](#11--working-with-multiple-ai-agents) · [12 · Licensing](#12--intellectual-property-and-licensing) · [13 · Definition of done](#13--definition-of-done) |

## 01 · Project context

iDroid+ explores and develops improvements in areas including:

- Android hardware compatibility.
- Graphics, rendering and GPU integration.
- Communication between the iOS environment and Android.
- Camera, audio, sensors and other device services.
- Networking and peripheral support.
- Stability, performance and testing.

The initial research target is the Samsung Galaxy S25 Ultra. This is a research target, **not a claim that the device is supported or that iDroid currently boots on it**.

| Reference | Details |
|:--|:--|
| Upstream project | [tiann/iDroid](https://github.com/tiann/iDroid) |
| Original developer | [tiann](https://github.com/tiann) |

Treat upstream as the source of truth for its architecture, existing capabilities, build process, supported devices and current limitations. Verify the current upstream repository before relying on details that may have changed.

| Term | Meaning |
|:--|:--|
| **Upstream** | The original iDroid project. |
| **iDroid+** | This independent repository and its own changes. |
| **Verified** | Reproduced or tested, with evidence recorded. |
| **Planned** | An idea that has not been implemented. |
| **Experimental** | Implemented but not sufficiently validated for general use. |

> [!IMPORTANT]
> Never describe an upstream feature as an iDroid+ contribution.

## 02 · Mandatory rules

1. **Inspect before editing.** Read relevant source files, documentation, build instructions and applicable `AGENTS.md` files before making changes.
2. **Do not invent project structure.** Inspect the actual repository before assuming paths, modules, languages, build systems or dependencies.
3. **Do not assume functionality is missing.** Search the implementation and upstream documentation before proposing a replacement.
4. **Preserve attribution.** Retain copyright notices, license files and required acknowledgements for copied or modified code.
5. **Respect component licenses.** Check the license of every component before copying, modifying, redistributing or combining it with other code.
6. **Do not make unsupported claims.** Never claim device support, successful boot, working hardware or performance improvements without reproducible evidence.
7. **Protect user data and devices.** Never run destructive commands, flash firmware, unlock bootloaders, erase partitions or change device configuration without explicit user approval.
8. **Keep changes focused.** Avoid unrelated refactors, formatting churn and broad rewrites.
9. **Explain uncertainty.** Distinguish confirmed facts, hypotheses and proposed work.
10. **Protect secrets.** Never commit tokens, passwords, private keys, signing material, personal data or proprietary firmware.
11. **Do not bypass security or licensing.** Do not remove platform security controls, access restrictions, code-signing checks or licensing mechanisms.
12. **Ask before high-impact actions.** Get approval before downloading large firmware images, changing boot configuration, installing privileged drivers, flashing devices or running commands that can affect a host or connected device.

## 03 · First-run repository audit

Before the first implementation task:

1. List the repository files and identify its actual structure.
2. Read `README.md`, `CONTRIBUTING.md`, `LICENSE`, `ROADMAP.md` and relevant documentation if present.
3. Identify the languages, build systems, toolchains and test frameworks actually used.
4. Identify which files originate from upstream and which are original iDroid+ work.
5. Map relevant modules and dependencies.
6. Identify build and test requirements, including operating-system restrictions.
7. Record the baseline: what builds, what tests pass, and what cannot yet be tested.
8. Report uncertainties and missing documentation.

> [!NOTE]
> Do not create placeholder modules or folders simply because they appear in illustrative documentation. The repository contents take precedence.

## 04 · Architecture and research standards

When investigating a feature or subsystem:

- Trace the full path from the user-facing component to the relevant system service, kernel interface or hardware component.
- Identify which side owns each responsibility: Android host, iOS guest, compatibility layer, kernel, firmware or external service.
- Check whether a suitable interface or implementation already exists.
- Record relevant source files, symbols, dependencies and data flow.
- Identify hardware, firmware, operating-system and permission requirements.
- Distinguish an architectural limitation from a missing implementation or configuration issue.
- Prefer documented, maintainable interfaces over undocumented assumptions.
- Do not infer hardware compatibility from similar device names or shared chipset families.

For hardware research, record the exact device model, regional variant, SoC, firmware version and relevant software versions when known. Do not assume variants of the same phone have identical hardware. Verify the exact S25 Ultra model and regional variant before making device-specific recommendations.

## 05 · Coding standards

Follow conventions already established in the affected module. Do not introduce a new style or framework without a clear reason.

- Write small, focused and maintainable changes.
- Use descriptive names and clear interfaces.
- Handle errors explicitly; do not silently ignore failures.
- Validate external input and check boundary conditions.
- Avoid unnecessary dependencies.
- Avoid hard-coded device assumptions unless code is explicitly device-specific.
- Add comments for non-obvious behavior, hardware quirks and compatibility decisions.
- Keep logs useful; never log secrets or sensitive data.
- Preserve existing APIs and behavior unless the task explicitly requires a change.

### Platform and build requirements

- Follow the language and formatting conventions of each component.
- Use the build system and toolchain specified by that component.
- Do not assume Windows, Linux or macOS can build every part of the project.
- Do not substitute an unverified toolchain or compiler version.
- Document platform-specific setup and limitations.

### Dependencies

Before adding a dependency:

1. Check whether the project already provides the required functionality.
2. Confirm that the dependency supports target platforms and toolchains.
3. Review its maintenance status and license.
4. Explain why it is necessary.
5. Avoid vendoring code unless project policy requires it.

## 06 · Hardware and device safety

Device-level development can make a phone or computer unusable if performed incorrectly.

- Prefer static analysis, source inspection, emulators and non-destructive tests.
- Clearly identify commands that require root, elevated privileges or a connected device.
- Explain the effect of commands before asking the user to run them.
- Never automatically flash images, modify boot partitions, unlock bootloaders, wipe data or change recovery settings.
- Never assume a firmware image is compatible with the target device.
- Verify checksums and provenance when handling legitimate firmware or build artifacts.
- Document backup and recovery requirements for any approved device-level test.

> [!CAUTION]
> Do not provide or execute a device-flashing procedure as an incidental part of an unrelated coding task. Obtain explicit approval first.

## 07 · Testing and verification

Every implementation task should include appropriate verification. Use the narrowest relevant tests first, then broader checks when practical.

Depending on the component, verification may include:

- Formatting and linting.
- Static analysis.
- Unit and integration tests.
- Build checks.
- Emulator tests.
- Hardware tests on a specifically identified device.
- Regression tests for previously working behavior.

Report test results accurately:

| Result | Meaning |
|:--|:--|
| **Passed** | Command completed successfully. |
| **Failed** | Command ran and reported a failure. |
| **Not run** | Test was not executed. |
| **Blocked** | Test could not run because a dependency, platform, device or permission was unavailable. |
| **Partially verified** | Only some relevant conditions were tested. |

Always record the exact command and relevant environment for important test results. Never say a feature works on the S25 Ultra if it was only compiled, tested in an emulator or inspected statically.

## 08 · Git and change management

- Work on a dedicated branch for each meaningful feature or fix.
- Do not force-push, rewrite shared history or delete branches without permission.
- Do not amend or discard the user's existing commits without permission.
- Do not overwrite uncommitted user changes.
- Inspect `git status` before modifying files and before committing.
- Keep commits focused and use descriptive messages.
- Do not commit generated build outputs, firmware images, secrets or local machine configuration unless explicitly required.
- Review the complete diff before proposing a commit or pull request.
- Do not commit, push or open pull requests unless the user has asked you to do so.

Suggested commit prefixes:

| Prefix | Use |
|:--|:--|
| `feat:` | New functionality. |
| `fix:` | Bug fix. |
| `perf:` | Performance improvement. |
| `refactor:` | Restructuring without intended behavior change. |
| `docs:` | Documentation. |
| `test:` | Tests. |
| `build:` | Build system or tooling. |
| `chore:` | Maintenance. |

## 09 · Documentation requirements

When a change affects architecture, setup, supported hardware, build steps, configuration or user-visible behavior, update the relevant documentation.

Document:

- What changed and why.
- Which components are affected.
- Prerequisites and platform limitations.
- How to build or test it.
- Known limitations.
- Whether the result has been verified on real hardware.

Keep the README concise. Put detailed implementation notes in `docs/`. Update the roadmap only when status genuinely changes. Do not mark work complete merely because code has been written.

## 10 · AI agent workflow

Follow this sequence for each task.

### A. Understand

- Restate the requested outcome.
- Inspect relevant files and repository status.
- Read applicable instructions.
- Identify risks, assumptions and dependencies.

### B. Plan

- Describe the intended implementation.
- Identify files likely to change.
- Define how the result will be tested.
- Ask for approval before destructive, privileged or otherwise high-impact actions.

### C. Implement

- Make the smallest complete change.
- Follow existing project conventions.
- Avoid unrelated edits.
- Report major blockers promptly.

### D. Verify

- Run relevant checks.
- Inspect the final diff.
- Report what passed, failed, was blocked or was not run.

### E. Summarize

At the end of the task, provide:

1. **Implemented:** what changed.
2. **Files changed:** modified or added files.
3. **Verification:** commands and results.
4. **Limitations:** anything untested or unresolved.
5. **Next step:** the most useful follow-up.

## 11 · Working with multiple AI agents

When Claude Code, Z.ai or another agent is used alongside a human contributor:

- Assign one agent ownership of implementation for a given set of files.
- Use other agents for independent research, design review or code review.
- Do not let multiple agents edit the same working tree concurrently.
- Give reviewers the task description, relevant context and exact diff.
- Require reviewers to identify concrete issues with file paths and evidence.
- Resolve conflicting suggestions by inspecting code and project requirements, not by voting.
- A human maintainer makes the final decision.

Reviewers must not claim code has been tested unless they ran the tests or have reliable test output.

## 12 · Intellectual property and licensing

iDroid+ is independent and is not an official continuation of the upstream project.

- Preserve upstream notices and attribution.
- Follow the applicable license for every reused component.
- Do not copy proprietary Apple source code, private SDK material or restricted firmware into this repository.
- Do not claim affiliation with Apple, Samsung or upstream maintainers.
- Do not remove license headers or relicense third-party work without a valid legal basis.
- If license compatibility is unclear, stop and flag the issue for maintainer review.

The repository's `LICENSE` file must accurately reflect the licensing of original and newly written components. A single repository-level license must not imply that all bundled components share the same license.

## 13 · Definition of done

A task is complete only when:

- The requested change is implemented.
- Project conventions and instructions are followed.
- Relevant tests or checks have been run where possible.
- The final diff has been reviewed.
- Relevant documentation has been updated.
- Limitations and unverified behavior are clearly disclosed.
- No unrelated user changes have been overwritten.
- Licensing and attribution requirements have been respected.

> [!IMPORTANT]
> A successful build alone does not establish hardware compatibility or runtime functionality.

---

<div align="center">

*These instructions apply to AI agents and contributors working in this repository.*

</div>
