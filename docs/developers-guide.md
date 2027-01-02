# Developer guide

This guide explains the contributor workflow for Evert.

## Normative design sources

Use these documents before adding or changing compiler behaviour:

- [Terms of reference](terms-of-reference.md) defines the problem space, scope,
  constraints, and success criteria.
- [Evert context](context.md) defines the terms used by the language and
  compiler documentation.
- [Evert design](evert-design.md) defines the compiler architecture and initial
  semantic contracts.
- [Roadmap](roadmap.md) sequences work into testable phases, steps, and tasks.
- [Repository layout](repository-layout.md) explains ownership boundaries for
  source, tests, documentation, and automation.
- The accepted ADRs in `docs/adr-*.md` record decisions that constrain
  implementation work.

The top-level [README](../README.md) is the visitor-facing research-project
pitch. Keep it concise and link-oriented. Do not move normative semantics,
roadmap detail, or ADR rationale into the README; promote those decisions to
the documents above and point readers there.

When a change alters language semantics, compiler architecture, public command
behaviour, or internal ownership boundaries, update the corresponding design,
roadmap, ADR, guide, or layout document in the same change.

## Local workflow

Use `make all` as the public entrypoint for formatting, linting, and tests.
`make lint` runs the Interrogate docstring-coverage gate, rustdoc, Clippy, and
Whitaker, then the [Python lint gateway](#python-lint-gateway). `make test`
prefers `cargo nextest run` and falls back to `cargo test` when cargo-nextest
is not available. `make audit` derives the Rust workspace root with
`cargo metadata`, logs workspace member manifests, and runs `cargo audit` once
from the workspace root. `make coverage` uses `cargo llvm-cov` with `lld`.

GitHub Actions Act validation lives in `.github/workflows/act-validation.yml`.
The main `.github/workflows/ci.yml` workflow deliberately does not run
`make test WITH_ACT=1`; the separate Act workflow runs those slower
container-backed checks in parallel.

## Lint baseline

`Cargo.toml`'s `[lints.clippy]`, `[lints.rust]`, and `[lints.rustdoc]` tables
hold this repository's lint baseline. `evert` is a single crate with no
`[workspace]` table, so the tables live directly on the crate manifest rather
than under `[workspace.lints]` with per-member inheritance. `Cargo.toml` is
authoritative for the exact entries; this section summarizes intent rather than
duplicating the list.

The baseline follows the estate's phase 2 Rust conventions: hygiene and
panic-prone operations are denied outright (`unwrap_used`, `indexing_slicing`,
`unreachable`, and similar), `pedantic` is enabled as a warning tier, and
`missing_docs_in_private_items`, `missing_docs`, and `missing_crate_level_docs`
require real documentation rather than suppression.

Where a lint violation is a genuine, tracked deferral rather than a bug,
annotate the site with `#[expect(clippy::<lint>, reason = "...")]`, never
`allow`. An `#[expect]` only suppresses the warning while the violation
remains; once the site is fixed, the unfulfilled expectation itself warns, so
the deferral surfaces for removal instead of rotting silently in the codebase.

`clippy.toml` carries the numeric thresholds behind the baseline (cognitive
complexity, argument count, function length, nesting depth) and the
`disallowed-methods` list that blocks direct `std::env::var`/`var_os`/`vars`/
`vars_os`/`set_var`/`remove_var`/`set_current_dir` calls. Each disallowed
method's `reason` tells the contributor what to do instead: inject an
environment reader in production code, use a stub environment in tests, and
pass a directory in (or use `Command::current_dir` for a child process) rather
than changing the process's working directory.

The pinned nightly toolchain in `rust-toolchain.toml` supplies the `rustfmt`,
`clippy`, and `rust-analyzer` components the baseline and this workflow depend
on.

## Python lint gateway

`make lint` runs Interrogate first as a prerequisite, then the Rust lint
targets, then the remaining Python gates, with warnings denied. Interrogate
uses its own `INTERROGATE_TARGETS` directory list, which workflow-contract
tests check against tracked Python files. `make lint-python` runs Interrogate
and the other Python gates on their own, and `make all` includes
`make typecheck`. The same discovered Python file inventory feeds Ruff, Pylint
with the df12 plugin, ambrleaks, and ty; the typecheck gateway runs ty over
that inventory. After Interrogate and the Rust lint targets, the Python tools
run in this order:

- Ruff (`ruff check`), pinned by `RUFF_VERSION` (0.17.8).
- Pylint 4.0.9 and the df12 house lints in one Pylint invocation on a managed
  CPython 3.14 interpreter. The plugin from `leynos/df12-python-lints` is
  pinned by the commit in `DF12_PYTHON_LINTS_REF` (release `v0.3.0`). `uv`
  resolves a commit from its cache without the network, so the gate works
  offline, and a moved tag cannot change what runs. Pylint's default
  diagnostics remain enabled; the invocation does not globally disable Pylint
  messages. `DF12_PYLINT_MESSAGES` enables all 13 message IDs published by the
  pinned v0.3.0 plugin release; the workflow contract test keeps that list
  complete when the pinned release changes.
- `ambrleaks`, from the same df12 package and ref.

Interrogate is pinned by `INTERROGATE_VERSION` (1.7.0) and runs with
`--fail-under 100`. Every module, class, function, nested function, and test
needs a docstring.

Rule sets differ between releases, so each tool is pinned exactly. To bump one,
change its Makefile variable and fix the new findings in the same commit.

`pyproject.toml` configures these linters and declares the default `dev`
dependency group consumed by the coverage action's `uv sync`. It has no
`[project]` or `[build-system]` table, so no Python distribution can be built
or published from it. The group includes PyYAML because workflow-contract tests
import it during coverage. Makefile tests install PyYAML separately through the
`--with` options of the helper's `tool` verb. The file mirrors the Ruff and
Pylint configuration of `leynos/netsuke`, which itself mirrors
`leynos/episodic`; only path-shaped settings are local.

Repository-owned Python scripts, linting, typechecking, and pytest run on
managed CPython 3.14 through `uv`; `uv` fetches the interpreter, so
contributors need `uv` but not a system Python 3.14. The shared CV-005 contract
CLI also uses the managed Python 3.14 baseline. The Python baseline is
`PYTHON_BASELINE` in the `Makefile`; CI and audit use literal `3.14`
`setup-python` inputs, which workflow contract tests check against that
baseline. The baseline must also agree with Ruff's `target-version` (`py314`)
and Pylint's `py-version` in `pyproject.toml`.

The shared discovered inventory covers Python files recursively throughout
`.github/` (including workflows and actions), `tests/`, `scripts/`,
`benchmarks/`, and `benches/`. Only files that exist are passed to the tools,
so new workflow, action, script, and benchmark modules are covered as soon as
they are added. Today only `tests/workflow_contracts/` holds Python.

Do not silence a Python lint in source: no `# noqa`, `# pylint: disable`, or
`# type: ignore`. Fix the code. Ruff has two narrowly documented
`extend-ignore` entries for last-resort conflicts between its docstring rules:
D211 conflicts with D203, and D212 conflicts with D213. These rule-level
exceptions are separate from the only two per-file exemptions, both configured
in `pyproject.toml`:

- Ruff's `assert` rule (`S101`) for files under `tests/`, because pytest relies
  on plain `assert` statements and rewrites them to report the compared values.
- Ruff's subprocess import and call rules (`S404` and `S603`), plus the
  type-checking import rule (`TC003`), for
  `tests/workflow_contracts/command_runner.py` alone. No code change satisfies
  the subprocess rules, and some contracts can only be proved by running the
  real tools, so all process spawning goes through that one helper. It uses no
  shell, takes a fixed argument list, and resolves the executable itself;
  `command_runner_test.py` holds those properties. Every other module that
  imports `subprocess` fails the gate. The collection ABC import remains
  available at runtime because coverage inspects the annotations and CPython
  3.12 evaluates them when importing the module. The helper accepts
  `collections.abc.Sequence[str]` for `command`, `str | os.PathLike[str]` for
  `cwd`, and an optional `collections.abc.Mapping[str, str]` for `environment`.
  Its regression test checks the command, environment, and cwd annotations.
  `build_tools_script_support.py` owns fixtures only for installer, preflight,
  and Clang-wrapper contracts. It runs those scripts through
  `command_runner.py`; it is not a general shell-test framework.

Docstrings follow the numpy convention (Ruff's `D` and `DOC` rules). The line
length is 88, and a module may have at most 400 lines, matching the
repository's file-size ceiling.

`tests/workflow_contracts/python_lint_gateway_test.py` guards the wiring. It
fails if a Python file sits outside the source roots, if the three baseline
settings disagree, if `lint` stops depending on `lint-python`, if a tool is
missing from the recipe, or if a tool version or the df12 ref is not an exact
pin. It also guards the [Python typecheck](#python-typechecking).

## Python typechecking

`make typecheck` runs the build-tools preflight, so a missing pinned tool stops
the gate before any type check, then type-checks the Python sources with ty,
then runs the Rust `cargo check` over all targets and features.
`make typecheck-python` and `make typecheck-rust` run only one half; the Rust
contract tests that run the Cargo route for real use `typecheck-rust`, so ty
output cannot reach the output they compare. CI runs `make typecheck` in a
`Typecheck` step right after `Lint` in `.github/workflows/ci.yml`.

ty is pinned exactly by `TY_VERSION` (0.0.74) in the `Makefile`. It is pre-1.0
and its diagnostics shift between releases, so to bump it, change `TY_VERSION`
and fix any new diagnostics in the same commit. It runs through the helper's
`tool` verb on CPython 3.14 (`PYTHON_BASELINE`), with `--python-version` set to
the same baseline. `TY_DEPENDENCIES` installs the packages the sources import
(pytest 9.0.2 and PyYAML) into the tool environment so ty can resolve them.

The check covers `PYTHON_SOURCES`, built from the same `PYTHON_SOURCE_ROOTS` as
the linters, so a Python file cannot be linted yet left untyped. The modules in
`tests/workflow_contracts/` import their siblings through the directory pytest
puts on `sys.path`, which ty does not follow. `PYTHON_IMPORT_ROOTS` therefore
passes each existing source root as an `--extra-search-path` root.

Do not silence a type error: no `# type: ignore`, no `# ty: ignore`, and no
`typing.Any` escape hatches. Workflow YAML loads as loosely typed objects, so
tests narrow it with the runtime-validated helpers in
`tests/workflow_contracts/workflow_contract_support.py`:

- `mapping_at(node, *path)` returns the live mapping reached by following the
  keys in `path`.
- `sequence_at(node, *path)` returns the live list reached the same way.

Both raise `WorkflowError` naming the path when a hop is missing or of the
wrong kind. Ordinary `isinstance` narrowing is also acceptable; bind the value
to a local first. Use `typing.cast` only directly after a runtime check that
proves the type. `workflow_contract_support_test.py` covers the two helpers.

`python_lint_gateway_test.py` fails if `typecheck` stops depending on
`typecheck-python`, if `TY_VERSION` is not an exact pin, if the
`typecheck-python` recipe loses ty, the pin, the baselines, or the shared
source roots, or if CI stops running `make typecheck`.

## Spelling policy

`make all` and `make markdownlint` enforce en-GB-oxendict spelling by running
`make spelling`, which invokes the `typos-config-builder` gate pinned by the
release tag in `TYPOS_CONFIG_BUILDER_VERSION` in the `Makefile` (`v0.1.4`),
because the concordat spelling baseline requires a release tag, not a commit.
The gate regenerates `typos.toml` from the live shared dictionary and this
repository's overlay on every run. It runs Typos across tracked files in
`scope all`; a separate phrase stage checks eligible tracked text files for
multi-word corrections that single-word spelling checks cannot express. The
builder requires CPython 3.14 or newer, so `make spelling` passes
`--python 3.14` and `uv` fetches that interpreter when the host lacks one.

The shared dictionary is maintained in `leynos/agent-helper-scripts` and is
fetched by the gate; `typos.toml` is a generated artefact, so CI never
drift-checks it against the checked-in copy.

Do not edit `typos.toml` by hand. Put only repository-specific proper nouns,
quoted upstream titles, fixtures, stems or exclusions in `typos.local.toml`,
then rerun:

```bash
make spelling
```

Keep upstream API spellings in inline or fenced code where practical. The
spelling gate deliberately ignores code spans and fenced code blocks.

## Workflow pins and Dependabot

Dependabot owns the upgrade of GitHub Actions and reusable workflows, including
calls into `leynos/shared-actions`. Contract tests that assert a caller's exact
commit SHA create a lockstep dependency: every time Dependabot opens a bump PR,
the test fails until a human edits the pinned constant to match. That defeats
the purpose of automated dependency updates and turns a routine bump into a
manual chore.

Contract tests may still verify the *shape* of a reusable-workflow caller. They
must not verify the specific SHA value.

- Do assert the workflow references the correct reusable workflow path.
- Do assert the ref is pinned to a full 40-character commit SHA, not a
  mutable branch such as `main` or `rolling`.
- Do assert the expected `on:` triggers, least-privilege `permissions:`, and
  the inputs the caller relies on.
- Do not hard-code the current SHA value as an expected string. Match it with
  a pattern instead.
- Do not fail a test purely because Dependabot bumped the pinned SHA.

The Rust build-standard and Makefile route contracts share the test-only `Host`
enum in `tests/build_standard_support/host.rs` and `MakeTarget` enum in
`tests/build_standard_support/make_target.rs`. They represent only the host
combinations and Make targets covered by the route contracts. The Makefile
contract also uses the closed `MakeVariable` and `CargoTargetOption` enums in
`tests/makefile_contract_support/route_input.rs`; reuse those types for
supported variables and native/cross target forms instead of passing
unrestricted strings. Its private `MakeTargetName` runner accepts shared
`MakeTarget` values and the route-only `ClippyTarget`, keeping the Clippy
target out of the build-standard contract's target set.

Build-standard reader tests keep raw syntax in named scenario cases in
`config_reader_contract.rs` and `make_reader_contract.rs`. Each case binds the
fixture to its expected result; these are test-only data bundles, not validated
runtime parser types.

```python
import re

SHA_RE = re.compile(r"^[0-9a-f]{40}$")

def test_uses_pinned_full_sha(caller_step):
    ref = caller_step["uses"].split("@")[-1]
    assert SHA_RE.match(ref), f"expected a 40-hex commit SHA, got {ref!r}"
```

If a workflow's behaviour genuinely depends on a feature only present from a
particular commit onwards, express that as a comment or a changelog note, not
as a test assertion on the SHA string.

## Coverage publication

Pull-request continuous integration (CI) uses the mixed Rust/Python coverage
action to generate Cobertura coverage and ratchets it against the baseline
written by `coverage-main.yml`. The local `make coverage` target remains LCOV
and writes `lcov.info`. The pull-request lane publishes no coverage artefact,
never contacts CodeScene, and never receives `CS_ACCESS_TOKEN`, so a change in
CodeScene's application programming interface (API) cannot hold a pull request.

Both coverage action calls explicitly select CPython 3.14 through their
`python-version` input, matching `PYTHON_BASELINE` and the repository's
annotation semantics. The selection in `.github/cv005.toml` holds both lanes to
that interpreter; the Python gateway contract checks it against the Makefile.
Without this input, a publisher runner can select its system Python 3.12, which
evaluates annotations containing type-only imports during collection. The
shared action keys Python ratchet baselines by interpreter version, so this
selection also keeps baseline measurements on the same runtime.

`coverage-main.yml` is the only publisher. On each push to `main` it refreshes
the ratchet baseline and uploads the report to CodeScene. It also runs on
demand through `workflow_dispatch`, for merges that fire no push event: a
dispatch on `main` uploads a fresh report, but the shared action advances the
baseline only on a push, so the ratchet catches up at the next push to `main`.
No `env` binds `CS_ACCESS_TOKEN`: a check step writes whether the secret is
set, from an expression evaluated before its shell runs, and the upload step
receives the token only as its `access-token` input, because the uploader is a
composite action that would pass its step's `env` to its nested steps. The
upload runs only when the token is present and the ref is `refs/heads/main`, so
a dispatch from a branch cannot publish that branch's coverage as the trunk's.

The publisher's concurrency group is keyed on the ref alone and never cancels a
run in progress, so runs on `main` never overlap, and a newer trigger replaces
an older pending run rather than queueing behind it. GitHub does not promise to
start runs in trigger order, so this does not guarantee commit order: an older
run that starts late can publish its commit's coverage after a newer one, and
the next push supersedes it. A manual re-run of an older run keeps its SHA and
its run id: it republishes that commit's coverage to CodeScene, but replaces no
ratchet baseline while the original run's cache entry survives, because the
shared action saves each baseline under a key that includes the run id. If that
entry is gone, never saved or since evicted, a re-run of a push saves the older
commit's baseline again, the shared action restores the newest entry under the
key prefix, and later ratchets read the older baseline until the next push
saves a newer one. That stale-order risk is accepted. A re-run of a dispatch
saves no baseline, since the shared action saves one only on a push.

Two gaps are known and accepted, and both are tracked in
[shared-actions issue 518](https://github.com/leynos/shared-actions/issues/518):

- Merges made by the Dependabot automerge workflow use `GITHUB_TOKEN` and fire
  no push event, so they are measured only at the next push to `main` or a
  manual dispatch.
- A dispatch that replaces a pending push writes no baseline, since the shared
  action saves one only on a push, so the ratchet baseline stays behind until
  the next push. A dispatch made before a push can also reach the concurrency
  group after it, replace it and upload the older commit; that is part of the
  stale-order risk accepted above.

No other workflow a push starts, directly or through a local call, may generate
coverage outside the pull-request guard, and none, the publisher included, may
run a local action, whose `action.yml` the contract does not read, so the
publisher is the only baseline writer. Both coverage steps select the same
inputs at the same `shared-actions` pin because the pull-request ratchet is
only meaningful against a baseline measured the same way.

The repository-specific build-standard tests use
`tests/workflow_contracts/workflow_contract_support.py` only for strict YAML
reading and workflow-shape access. Keep build, coverage, and route assertions
in their corresponding `*_rules.py` modules; do not extend the helper with
another copy of shared CV-005 policy.

### Workflow contract helper boundaries

Keep workflow-shape access in `workflow_contract_support.py`: only
`read_workflows` calls `_read_workflow`, and only `steps` calls
`_iter_job_steps`. Policy checks stay in their `*_rules.py` consumers.
Cargo-output parsing stays in `cargo_selection_test.py`; only
`_evert_rustc_command` composes `_cargo_running_tokens` and
`_evert_rustc_arguments`.

In `whitaker_provisioning_inputs.py`, `read_provisioning_inputs` is the only
reader of the Makefile and Cargo configuration for Whitaker contracts. It
translates read, decoding and TOML parse failures to `WorkflowError` and passes
the parsed Make graph and Cranelift selection to the policy checks. The rules
module parses supplied Makefile text and inspects parsed TOML data; its policy
functions do not read repository files. In `whitaker_provisioning_rules.py`,
only `make_lint_step_status` calls `_make_invocation_arguments`, and only
`lint_job_action_violations` calls `_action_order_violations`.

In `build_tools_rules.py`, `_job_violations` checks mutation jobs first, then
delegates non-mutation routing to `_non_mutation_job_violations`. That helper
checks reusable workflows before direct-suite handling and is the only caller of
`_direct_suite_violations`, which validates all step shapes and scans the
complete list before selecting the first suite. This prevents a malformed later
step from being hidden by an earlier test command. `_direct_suite_violations`
is the only caller of `step_provisioning_violations` in
`build_tools_step_provisioning.py`. That module owns setup-rust action
validation, Make-installer validation, and their diagnostic ordering.
`_CandidatePolicy` pairs candidate discovery, the valid-predecessor check, and
diagnostics; the single `step_provisioning_violations` entry point applies
those policies in order. Keep candidate and diagnostic helpers private there;
only `_setup_rust_problems` may call `_setup_rust_input_problems`. The shared
`_continues_on_error` predicate may also be called by `_mutation_violations` in
`build_tools_rules.py`.

Keep `_setup_commands` and `_install_order_problem` private to the mutation
workflow path, `_optional_text` private to suite-step inspection, and
`_local_workflow_problem` private to reusable-workflow routing. Other
workflow-policy modules must not import these helpers.

Keep matrix-value and runner-status helpers in `build_tools_runner.py`, where
they compose the module's matrix readers and callers. Provisioning requirements
and diagnostics remain in their existing consumers. In
`coverage_toolchain_rules.py`, only `_setup` calls `_setup_order_problems` and
`_setup_step_problems`. If release-command checks move to
`supported_route_command_rules.py`, keep its helper private there and permit
only `_release_command_errors` to call it.

Within that module, the private `_construct_workflow_yaml` helper owns the
single-document `SafeLoader` lifecycle, duplicate-key validation, and document
construction. `load_workflow` is its only permitted caller and owns the
filename-prefixed errors and root-shape check. Policy modules must use
`load_workflow` or `read_workflows`; they must not call the constructor helper.

`make test-workflow-contracts` holds this shape by running
`cv005-contracts check`, the shared contract library in `leynos/shared-actions`
(`packages/cv005-contracts`), from a full commit named by `CV005_CONTRACTS_REF`
in the Makefile, and CI runs it as its own step. A fix to the rules is
therefore a pin bump. The target needs `uv`, which fetches the managed Python
3.14 baseline used to run the library. The repository's parameters are in
`.github/cv005.toml`: its `repository` name and `[selection]` inputs are the
baseline measured by the publisher's generator and every pull-request lane. The
library's own suite proves each rule refuses the shape it exists to refuse, so
this repository keeps no copy of the readers or the refusal cases. Its rules
read every workflow a pull request can start, from its own events, reviews and
comments, a merge queue, or a push not confined to `main` or tags, following
local reusable-workflow calls, `workflow_run` chains and local composite
actions, and refuse any mention of the CodeScene host, uploader, client, or
token there. They also refuse `continue-on-error` wherever it would turn a
failed ratchet or upload green, and they read workflows strictly, so a
duplicate key is refused rather than silently resolved.

The publisher job declares `environment: codescene`. That environment admits
deployments from `main` alone and is where the CodeScene token lives, so only
the trunk publisher can read it. The shared library holds the placement: every
uploading job declares the environment, as a string or as `{name: codescene}`;
no other job declares it; and no workflow a pull request can start declares it
in any job.

## The build standard

Development, test, lint, and typecheck builds on Linux use the parallel `rustc`
frontend (`-Zthreads=8`) and the pinned `mold` linker
(`-Clink-arg=-fuse-ld=mold`). The `cfg(target_os = "linux")` table in
`.cargo/config.toml` applies the defaults across Linux architectures. macOS and
Windows keep their platform linker.

An assigned `RUSTFLAGS` replaces the configuration's flags, so the Makefile
recipes that set it compose the standard's flags onto any inherited value (CI's
`setup-rust` exports one). Coverage and release preserve caller-supplied
`RUSTFLAGS` while omitting the development flags; coverage adds its own `lld`
route. A direct `cargo build --release` still takes the configuration's flags,
so use `make release` for the release route.

On Linux, install `mold` before building: the configuration names it, so a
build without it fails at link time. CI installs it through `setup-rust`'s
`install-mold` input. `tests/build_standard_contract.rs` holds the standard. It
reads the configuration sources, the commands `make -n` prints for each
development target on Linux x86_64, Linux aarch64, and macOS hosts (each
keeping the caller's own `RUSTFLAGS`) and for each coverage and release target
on Linux, and the `setup-rust` steps of the CI workflows (each must pass
`install-mold`), so a flag lost through a recipe or workflow edit fails there.
The text readers take fixture input and never start Make. The separate
`make_execution` adapter is reserved for repository integration checks that
must inspect the real target expansions.

Keep build-contract readers within their owning test modules. In
`build_standard_support/config.rs`, `Pin` owns channel parsing and calls only
its private channel-classification helpers. Make-output folding and Cargo
command recognition stay in `makefile_contract.rs`; development-flag scoping
and the release route's flag isolation stay in `build_backend_contract.rs`.
Shell wrapper and quoted `RUSTFLAGS` parsing remain in
`build_standard_support/make.rs`. Keep the parameterized cross-route
linker-argument regression with its caller-flag contract in
`makefile_contract_support/cross_caller_flags.rs`. These readers and regression
cases are module-local; do not make them shared cross-module helpers. The
assignment and inheritance helpers (`shell_wrapper_assignment`,
`quoted_assignment`, `has_glued_inherited_flags`, and `inherits_caller_flags`)
are private to `make.rs`; they have no production callers outside that module.
Within it, `assigned_rustflags` alone dispatches to the wrapper and quoted
readers, and `quoted_assignment` alone calls the inheritance predicates. The
child test module exercises the helpers directly.

The Cargo configuration and TOML readers accept raw source text because their
contracts are parser boundaries. Keep their `&str` inputs direct rather than
wrapping syntax fragments in types that add no validation. CodeScene's
string-heavy argument rule is disabled only for these two reader files because
it treats required parser inputs as domain arguments. Other paths retain the
default rule. Reassess this exception if either module starts accepting typed
domain values instead of source text.

### Development build footprint

The development profile sets `incremental = false` and `debug = 0` in
`Cargo.toml`, so a dev build keeps no incremental state or debug information.
To debug, set `CARGO_PROFILE_DEV_DEBUG=true`; to rebuild incrementally, set
`CARGO_INCREMENTAL=1`. `.cargo/config.toml` also sets
`[unstable] embed-metadata = false`, the native Cargo key for nightlies from
2026-07-31, so Cargo coordinates metadata output itself. No raw rustc metadata
flags are used, and the pin is not moved to suit the key.
`tests/build_footprint_contract.rs` holds all three settings.

### Whitaker isolation

`make lint-whitaker` runs `unset CARGO_ENCODED_RUSTFLAGS;` and then assigns the
literal `RUSTFLAGS="-D warnings"` before it invokes Whitaker. Whitaker runs
under the toolchain its installer manages, not the repository's pin, so it
takes none of the development standard: no `-Zthreads=8`, no `mold` linker
flag, no Cranelift backend and no inherited caller flags. Cargo gives
`CARGO_ENCODED_RUSTFLAGS` precedence over `RUSTFLAGS`, so unsetting it is what
lets the literal `RUSTFLAGS` govern; the `unset` is a separate command, not an
`env -u` wrapper, so the Concordat build-defaults rule reads the recipe as the
isolation boundary rather than as a gate build that lost the fast flags.
`tests/makefile_contract.rs` holds the boundary
(`whitaker_does_not_inherit_development_flags`).

Whitaker also gates cognitive complexity. Clippy's `cognitive_complexity`
scores code after macro expansion, so it counts branching a macro generated,
and neither `Cargo.toml` nor `clippy.toml` enables it. Whitaker's experimental
`macro_aware_cognitive_complexity` gates it at `max_complexity = 9`,
CodeScene's ceiling. `dylint.toml` opts in with
`[whitaker] experimental = ["macro_aware_cognitive_complexity"]`. Fix a finding
by extracting named helpers, never by raising the threshold.

### Cranelift backend support

The estate standard is LLVM, so LLVM is the default backend here. The Cranelift
selection in `.cargo/config.toml` is commented out; the
`[unstable] codegen-backend = true` key and the
`rustc-codegen-cranelift-preview` component in `rust-toolchain.toml` stay for
an opt-in. See the
[concordat decision record](https://github.com/leynos/concordat/blob/main/docs/adrs/adr-0004-cranelift-is-not-part-of-the-rust-build-standard.md),
with review due 14 May 2027. An inherited `CARGO_PROFILE_*_CODEGEN_BACKEND`
variable can still select Cranelift.

`make coverage` and the coverage workflows set
`CARGO_PROFILE_DEV_CODEGEN_BACKEND=llvm` because `-Cinstrument-coverage` is
LLVM-only. `make lint-whitaker` runs the installer-managed `whitaker` with
`CARGO_PROFILE_DEV_CODEGEN_BACKEND=llvm`, and CI installs Whitaker with
`cranelift: true`.

The Cranelift component does not unwind, so no test may rely on a caught panic
under an opt-in: assert on a returned error instead. The earlier `catch_unwind`
and joined-thread probes were removed on 2026-11-13 (see the superseded plan in
`docs/debugging/`); they checked the toolchain, not the product. The
[tracking issue #80](https://github.com/leynos/evert/issues/80) can close.

## Tooling

The LLVM and pinned `mold` development route applies to native Linux x86_64 and
aarch64 hosts; other targets use LLVM and their platform linker. Run
`make install-build-tools` to provision the pinned nightly and local build
tools, including `mold` 2.41.0 and the `evert-clang-mold` wrapper. Standard
Make targets add the install directory to `PATH` and check prerequisites before
compiling. Bare Cargo commands on a supported Linux target need the same
directory on `PATH`. The wrapper source is `scripts/clang-linker.sh`; it checks
the pinned linker and passes its directory to Clang so the system linker cannot
take precedence. Coverage uses LLVM and `lld` for compatibility with coverage
tooling. The pinned nightly includes the `llvm-tools-preview` component.

Install `clang`, `lld`, `mold`, `python3`, and `cargo-audit` before running the
full generated workflow locally on Linux.

On native Linux x86_64 and aarch64, development, test, lint, and typecheck use
this LLVM and pinned-linker route. Cargo's target table also applies to direct
cross builds to Linux targets from another host. That cross-host development
route is unsupported because the linker wrapper and pinned `mold` installation
target the Linux build host. Use a supported Linux host for development builds;
the Cross release workflow handles explicit release targets.

## Design workflow

Treat `docs/references/` as historical input rather than normative
specification. Promote decisions from those references into the terms of
reference, design, roadmap, ECLP files, or ADRs before implementing them.

Create implementation tasks from the roadmap. A task is ready when it names its
design source, dependency, success condition, and relevant validation target.
If implementation reveals a design mismatch, update the design before expanding
the code to work around the mismatch.

### Security audit ignores

Security audit jobs may set `CARGO_AUDIT_IGNORES` for narrowly scoped RustSec
advisories that affect unused or tooling-only dependency paths. Keep each
ignore tied to a documented runtime impact analysis, and remove it when the
affected dependency leaves the graph or the project starts using the advised
runtime path.

## YAML lint

`make lint` runs `make yamllint` and `make actionlint` as prerequisites.
`make yamllint` runs `yamllint --strict` over every tracked `.yml` and `.yaml`
file, reading `.yamllint.yml`, which extends the estate base
`.yamllint-estate.yml` (a verbatim copy of the concordat canon; do not edit
it). The base ignores Helm chart templates (`**/charts/**/templates/`), so a
tracked file there is passed to yamllint but not checked, and a local `ignore`
in `.yamllint.yml` replaces that entry rather than adding to it. Run it from
the repository root, because yamllint resolves `extends` against the current
directory. `make actionlint` checks the GitHub Actions workflows, accepting the
runner labels in `.github/actionlint.yaml`, and runs ShellCheck over their Bash
and `sh` `run:` scripts when it is on `PATH` (it skips PowerShell steps).

Install the tools locally at the versions CI uses:
`uv tool install yamllint==1.38.0`, and the `actionlint` 1.7.12 and
`shellcheck` 0.11.0 release binaries (a package manager's builds can differ and
change what the lint reports). CI installs the same pinned versions with the
`install-yaml-lint` action of `leynos/shared-actions` before it runs
`make lint`. The `YAMLLINT` and `ACTIONLINT` variables name the commands when
they are not on `PATH`.

## Running uv through the helper

Every `uv` call in the Makefile goes through `scripts/uv_gate.py`, a copy of
the helper in
[shared-actions](https://github.com/leynos/shared-actions/tree/main/uv_gate),
with one exception, which does not use the helper: the spelling baseline
requires typos-config-builder at a release tag to be called directly. The
helper cleans the environment, uses the global uv cache, runs offline first,
and goes online at most once, only when uv proves a cache entry, a managed
Python or a Git source is missing. The copy is vendored byte for byte and is
never edited in place: the concordat `uv-gate-baseline` rule audits its digest,
so the repository's file-length and scripting-stack conventions do not apply to
it, and Ruff excludes it. A caller's `UV=/path/to/uv` is honoured by putting
that uv's directory on `PATH`, so the executable must be named `uv`. A
Git-sourced tool that is not cached yet needs uv 0.11.28 or newer; with an
older uv, running the tool once with `uvx` warms the cache.
