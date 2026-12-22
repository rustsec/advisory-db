# Create an advisory

To add advisories to the RustSec database, open a [pull request] against
[this](https://github.com/RustSec/advisory-db) repository containing the new advisories.
Make sure to follow the guidelines outlined in this document before submitting your PR.

## When to submit an advisory to this repository

This database is intended for advisories for crates published on crates.io ecosystem that have
inadvertently introduced security vulnerabilities or unsound code, to help notify authors
to upgrade to a fixed version and/or switch to a different dependency.

As such: **do not** submit an advisory to this repository:

- **For vulnerabilities in `rustc` itself** or any components delivered through rustup.
  See the [Rust Security Policy](https://www.rust-lang.org/policies/security) and follow the
  guidelines there.
- **For intentionally malicious code or malware** distributed via crates.io.
  See the [Crates.io Security Policy](https://crates.io/policies/security) to get content
  violating crates.io's policies taken down.
- **For crates that aren't used by anyone else**; if an issue isn't relevant to users outside
  your project(s), it should not be submitted to this repository. The concrete lower bounds
  we've decided on are (1) more than 1_000 recent downloads, (2) more than 100_000 total
  downloads, (3) at least one dependent from another project/maintainer.

The following are examples of qualifying vulnerabilities:

* Code Execution (like RCE)
* Memory Corruption
* Privilege Escalation (either at OS level or inside of an app/library)
* File Disclosure / Directory Traversal
* Web Security (like XSS, CSRF)
* Format Injection, e.g. shell escaping, SQL injection (and also XSS)
* Cryptography Failure (like confidentiality breakage, integrity breakage, key leakage)
* Covert Channels (like Spectre, Meltdown)
* Panics in code advertised as "panic-free" (particularly if useful for network DoS attacks)

Moreover, RustSec also tracks [soundness] issues as informational advisories, independent of
whether they are vulnerabilities or not. A soundness issue arises when using a crate from safe
code can cause [Undefined Behavior].

[soundness]: https://rust-lang.github.io/unsafe-code-guidelines/glossary.html#soundness-of-code--of-a-library
[Undefined Behavior]: https://doc.rust-lang.org/reference/behavior-considered-undefined.html

Any security issue or unsound code issue in crates.io crates should first be reported to
the crate maintainers following their security policy (often found in `SECURITY.md`). For
serious issues, prefer to report privately via the "Report a vulnerability" button on the
repository's Security and Quality tab. If the repository does not enable that option,
try to contact the maintainers privately (for example, via email) to report the vulnerability.

Once you've contacted the maintainer, engage in coordinated disclosure -- only publicly disclose
the issue after the maintainers have had a chance to respond and address it. **Ask the maintainer
whether the issue is serious enough** (both in terms of impact and likelihood of exploitation)
before submitting an advisory to the RustSec project.

## When the maintainer is unresponsive

If there is no repository you can file an issue against and/or you have not found a way
to contact the maintainer, you may proceed with reporting the vulnerability the RustSec project.
The RustSec project also accepts reports directly if the maintainer has not responded for
at least two weeks (depending on various signals).

## Unmaintained advisories

There are three different scenarios where may accept an `informational = "unmaintained"` advisory:

1. The crate has been explicitly marked as unmaintained by its authors. In this case we
   appreciate an advisory clarifying this status, which propagates to crates.io and docs.rs.
   The advisory may include recommendations for alternatives, although we prefer not to
   recommend crates that are very new or otherwise unproven. Do not use unmaintained advisories
   to market your fork or alternative implementation.

2. The crate has not explicitly been marked as unmaintained and a security or unsound issue
   has been reported. In this case, the RustSec project will evaluate the situation and may
   accept the advisory for the security or unsound issue. An unmaintained advisory should be
   added as well to help clarify the crate's status.

3. The maintainers are unresponsive to open issues or pull requests and don't respond to
   attempts to contact them, but there are no known security or unsound issues reported.
   In this scenario, if there is no sign of activity from the maintainers and attempts to contact
   them have failed, an unmaintained advisory may be accepted 270 days after the initial attempt
   to contact the maintainer about the crate's status.

## Submitting the advisory

To prepare your pull request, follow these steps:

1. Create a file named `RUSTSEC-0000-0000.md` in the `crates/<yourcratename>`
   subdirectory of the repository (you may need to create it if it doesn't exist).
   If you want to submit multiple advisories for the same crate, create separate files for each
   advisory, named `RUSTSEC-0000-0000.*.md`.
2. Copy and paste the [TOML advisory template] from the README.md file in this repo.
   Delete the comments and additional whitespace, and fill it out with the
   details of the advisory. Surround the TOML data with <code>\```toml</code> and <code>\```</code> markers.
3. Write a human-readable Markdown description in the same file, after the <code>\```</code>
   marker and a newline. Use [this example advisory][example] as a reference. Avoid
   repeating information from the advisory metadata in the Markdown description. The description
   should provide a high-level description of the issue being reported, its impact and any
   relevant context. Your LLM will likely generately an overly verbose description.
4. Open a [pull request] **using the pull request template**. After being reviewed your advisory will
   be assigned a `RUSTSEC-*` advisory identifier and be published to the database.

## Help for maintainers

The Rust Foundation has resources that can help handle Rust ecosystem security issues.
Please see the [Ecosystem security help for crate
authors](https://crates.io/policies/security#ecosystem-security-help) section of the crates.io
security policy.

[Pull request]: https://github.com/RustSec/advisory-db/pulls
[TOML advisory template]: https://github.com/RustSec/advisory-db#advisory-format
[example]: https://raw.githubusercontent.com/rustsec/advisory-db/main/EXAMPLE_ADVISORY.md
