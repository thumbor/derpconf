# AGENTS.md

derpconf is a small Python library that loads configuration files for an
application. It was extracted from
[thumbor](https://github.com/thumbor/thumbor), which still builds all of its
settings on it. Applications register settings with `Config.define`, load
Python-syntax `.conf` files with `Config.load`, and can generate a commented
sample file from the registered defaults. The whole library lives in
`derpconf/config.py`.

## Dev environment setup

- **Prerequisites:** Python 3.11 to 3.15, the versions listed in the
  `pyproject.toml` classifiers and in the CI matrix, and
  [uv](https://docs.astral.sh/uv/). There are no runtime dependencies.
- Create `.venv` with the package in editable mode and the `dev` dependency
  group, at the versions in `uv.lock`:

  ```
  make setup
  ```

  Equivalent to: `uv sync`

- The Makefile targets go through `uv run`. Use `uv run ...` for commands
  you run directly, so they use the same environment as CI.

## Running tests

- Run the full suite:

  ```
  make test
  ```

  Equivalent to: `uv run pytest --cov=derpconf --cov-report=term-missing`

- Tests use pytest and live in `tests/test_config.py`; `testpaths` in
  `pyproject.toml` points pytest at `tests/`, and `pythonpath` makes the
  working tree win over any derpconf installed in the virtualenv. Coverage is
  reported but no threshold is enforced.
- Fixtures live in `tests/fixtures/`. `conf.d/` covers directory loading. Its
  `.bak` file checks that only `*.conf` files are executed, and its
  `04-dir.conf/` subdirectory checks that directories are skipped.
- `Config` keeps defaults, groups, aliases and the environment variable flag
  and prefix in class attributes, the `defined_only` choice included. The
  autouse `isolated_config` fixture gives each test fresh ones, so tests may
  call `Config.define`, `Config.alias` and
  `Config.allow_environment_variables()` freely. Set environment variables
  with `monkeypatch.setenv` so they are removed afterwards.
- The suite used to run on pyVows. Older branches and open pull requests that
  still touch `vows/config_vows.py` need their vows ported to
  `tests/test_config.py`: each `should_*` method becomes a test, its topic
  becomes the test body or a fixture, and each `expect(...)` becomes a plain
  `assert` or `pytest.raises`.
- Test another Python version by setting `UV_PYTHON`, which makes `uv sync`
  recreate `.venv` with that interpreter: `UV_PYTHON=3.12 make setup test`.
- CI (`.github/workflows/test.yml`) runs `uv sync --locked` and `make test` on
  Python 3.11, 3.12, 3.13, 3.14 and 3.15 on every push to `master` and on
  every pull request when it is opened, gets new commits or is reopened, fork
  or not. Pushing a branch without opening a pull request runs nothing.

## Code style

- black, flake8, isort and pylint use the same rules as libthumbor:
  `[tool.black]` in `pyproject.toml` (88 columns, Python 3.11 target),
  `.flake8`, `[tool.isort]` in `pyproject.toml` (black profile, 88 columns)
  and `.pylintrc`, which only turns off the docstring checks. Run all four
  with:

  ```
  make lint
  ```

  `make black`, `make flake8`, `make isort-check` and `make pylint` run one
  at a time; every one of them only checks. `.github/workflows/lint.yml`
  runs each as its own job on Python 3.11, with the same triggers as the
  test workflow.
- black formats the code, so let it decide quoting and line breaks: it
  normalizes strings to double quotes. Format with
  `uv run black derpconf tests`. Write f-strings, except in `logging`
  calls, which take `%s` placeholders and the values as arguments.
- `.pre-commit-config.yaml` runs the same four tools plus trailing
  whitespace, end-of-file and YAML checks before each commit, through
  `uv run --no-sync` so they use `.venv`. `make pre-commit-install`
  installs the hook once per clone and `make pre-commit` runs it on every
  file.
- Non-empty modules start with the `coding: utf-8` line and the
  MIT license header (`# derpconf`, repository URL, license link, copyright).
  Copy it into new modules.

## Project structure

```
derpconf/
  config.py              ← Config, ConfigurationError, verify_config,
                           generate_config and the sample-text formatters
  version.py             ← __version__, read by setuptools at build time
  __init__.py            ← empty
tests/
  test_config.py         ← pytest suite
  fixtures/              ← sample.conf, missing.conf, conf.d/
pyproject.toml           ← package metadata, the `tests` extra, the `dev`
                           dependency group, black and isort settings
uv.lock                  ← locked versions of the `dev` group and the
                           `tests` extra
MANIFEST.in              ← sdist extras: README, tests and their fixtures
Makefile                 ← setup, test, lint, pre-commit
.pre-commit-config.yaml  ← pre-commit hooks: black, isort, flake8, pylint
.flake8                  ← flake8 settings
.pylintrc                ← pylint settings
.github/workflows/       ← unittests matrix, lint jobs and PyPI release
```

## How loading works

- `Config.load(path, conf_name=None, lookup_paths=None, defaults=None)` loads
  `path`. When `path` is `None`, it uses the first entry of `lookup_paths`
  that contains `conf_name`; with neither, it returns a `Config` holding only
  defaults. A path that does not exist raises `ConfigurationError`. So does
  a `conf_name` that names a lookup path itself, such as `""` or `"."`,
  which would otherwise load that whole directory. A single path given as
  `lookup_paths` is searched as a list of one, never character by character.
- A file is compiled under its own path and executed with the built-in
  `exec` in a fresh namespace holding only `__name__` (`"configuration"`)
  and `__file__`. Every top-level name for which `str.isupper()` holds
  becomes a setting, in `load` and in `verify` alike. That takes at least
  one cased letter, so lowercase and mixed-case names, `_`, `_1` and names
  in a script without case are ignored.
- Any exception from reading, compiling or executing a file,
  `UnicodeDecodeError` and `SyntaxError` included, is raised as
  `ConfigurationError` naming the file, with the original as `__cause__`.
  The namespace is a plain dict, not a `ModuleType`, because a module's
  `__spec__ = None` makes linecache warn on Python 3.15.
- Files are read as UTF-8, whatever the locale.
- A directory loads every `*.conf` file in it in sorted order, later files
  overriding earlier ones. `config_folder` keeps the directory and
  `config_file` ends up pointing at the last file, or is unset when the
  directory has none. Only regular files are read: subdirectories, named
  pipes and other special files are skipped whatever their names, and so are
  names that start with a dot, as a shell's `*.conf` would skip them.
  Symlinks are followed: a link to a file is loaded, a link to a directory
  or to a special file is skipped, and a dangling link raises
  `ConfigurationError` unless its name starts with a dot.
- `load` records the path, joined to the working directory when it is
  relative so that a later `chdir` cannot make `reload()` execute another
  file, and without collapsing `..` as `abspath` would, which names another
  file when the part before it is a symlink. It then calls `reload()`, which
  re-reads `config_folder` when set and `config_file` otherwise, taken from the
  instance itself and never from the environment or the defaults, since
  either would choose which file gets executed. Both reach their own
  state through the class and the instance dict, and `__setattr__` and
  `__getattr__` read the class through `type(self)`, so an environment
  variable named `reload`, `_items` or `__class__` cannot break a load.
  `reload()` executes every file before changing the object, so a failure
  leaves it as it was, then drops the settings the previous read set and
  the new one does not, and applies the rest in file order.
- Reading a setting checks, in order: the environment (only after
  `allow_environment_variables()` and only for uppercase names, with its
  `prefix` prepended to the name, then to each of its aliases in the order
  they were registered), values from the loaded files, the `defaults` passed
  to `load`, the default from `Config.define`, and finally raises
  `AttributeError`.
- `Config.alias(old_name, new_name)` makes `old_name` a deprecated alias:
  reading or setting it logs a warning on the `derpconf.config` logger and
  redirects to `new_name`. Aliases of aliases resolve to the final name.
  `__getattribute__` looks an alias up in the environment through its final
  name, so both names see the same variables, even for a value the instance
  stored under the alias before it was registered; a value taken from an
  alias's variable logs a warning too. Only uppercase names are looked up,
  the final name and each alias alike.
  `Config.alias` raises `ValueError` for an alias that would resolve to
  itself, directly or through a chain, so code that follows aliases never
  has to guard against a cycle.
- `conf.items` is a dict of every name from `Config.define`, the `defaults`
  and the instance itself, which holds what the constructor, the files and
  assignments in code set. A name from the first two goes under the final
  name of its alias. Each value is what reading the setting gives, so the
  environment applies. Names that never read as a setting are left out: the
  instance state in `Config._instance_state`, a name `Config` itself has,
  such as `get`, a key that is not a string and a default stored under an
  alias. A new instance attribute that is not a setting has to join
  `_instance_state`. `Config` copies the `defaults` it is given into a plain
  dict, so a mapping with lookup rules of its own loses them.
- `get_config_text()` (printed by `generate_config()`) renders every group and
  setting, with its description, aliases and default, as a commented sample
  file. For a default made of literals, uncommenting its lines must give it
  back: strings go through `repr()`, and lists, tuples and sets are written
  one item per line inside their own brackets, with an empty set as `set(`
  and `)`. Other values go through `str()`, so `float("inf")` prints `inf`.

## Contribution guidelines

- Keep changes focused and add or update a test whenever behavior changes.
- The sdist ships `tests/` with `tests/fixtures/`, as thumbor's does, so
  downstream packagers can run the suite from it. `MANIFEST.in` lists every
  `.py` under `tests/` and everything under `tests/fixtures/`; a test helper
  that is not a `.py` file, or a fixture outside that directory, needs its
  own line there. The release workflow runs the suite from the unpacked sdist
  on every pull request, so a file left out fails CI. Locally, check with
  `uv build --sdist` and `tar tzf dist/*.tar.gz`.
- The `tests` extra holds what that suite needs, which is pytest, so
  `pip install "derpconf[tests]"` followed by `pytest` in the unpacked sdist
  runs it without uv. The release workflow installs only that extra before
  it runs the sdist suite, so a test that needs a package from the `dev` group
  fails CI until the extra lists it. 0.8.4 had the extra too: removing it
  would make installers warn about `derpconf[tests]`. The `dev` group repeats
  the pytest range, so change both together.
- thumbor pins `derpconf>=0.8.4,<1.0.0` and calls `Config.define`,
  `Config.alias`, `Config.load`, `Config.allow_environment_variables`,
  `validates_presence_of` and `generate_config`. Treat their behavior as
  public API: a change to the lookup order, the uppercase filter or the sample
  text format changes thumbor too.
- Declare every dependency in `pyproject.toml` as a `>=X.Y.Z,<N.0.0` range,
  where `N` is the next major, the same style thumbor uses. derpconf is
  installed next to thumbor's own dependencies, so never pin an exact
  version. `uv.lock` pins the `dev` group and the `tests` extra for CI and
  local work only and is not shipped in the package. After changing a range,
  run `uv lock` and commit `uv.lock`: CI runs `uv sync --locked`, which fails
  on a stale lock. Dependabot's uv ecosystem keeps `uv.lock` current.
- `.github/workflows/release.yml` publishes releases. A maintainer bumps
  `__version__` in `derpconf/version.py` in a `Release X.Y.Z` commit, merges
  it into `master` and pushes an `X.Y.Z` tag, without a `v` prefix, at that
  commit. The workflow builds the sdist and wheel with `uv build`, fails when
  the tag does not match `__version__`, and stores both as an artifact before
  it installs the `tests` extra and runs the suite from the unpacked sdist,
  so no dependency or test code runs before the files to publish are stored.
  The publish job uploads that artifact to PyPI with trusted publishing only
  when the suite passes. It also builds and tests the sdist, without
  uploading, on every pull request to `master`. Do not bump the version in
  feature or fix changes.
- New work targets `master`.

## Security considerations

- Configuration files are Python code. `load`, `reload`, `verify` and
  `verify_config` execute them with the privileges of the process. Any change
  that widens which files get executed (new extensions, recursive directory
  walks, extra lookup paths) is a security change and needs a test.
- Once `allow_environment_variables()` is called, it and its `prefix` apply to
  every `Config` in the process. `__getattribute__` checks the environment only
  for names where `name.isupper()` holds and that are not attributes of the
  class, so methods such as `get` and `reload` and internals such as
  `config_file` and `defaults` never come from it; letting them through made
  `config_file` in the environment turn `reload()` into executing any file. The
  value it returns is cast to the type of the `Config.define` default (aliases
  resolved, keyed on the unprefixed name) through `_ENVIRONMENT_PARSERS`; a
  `None`, `str` or other default, or no definition at all, keeps the raw
  string, and so do an empty value and a `bool` value that is not a recognized
  boolean (thumbor uses a `False` default to switch off string settings). Any
  other value that does not parse raises `ConfigurationError` naming the
  variable, never echoing the value, since it may be a secret.
- Any uppercase name is read from the environment whether or not it was
  defined, which is how a setting required with `validates_presence_of` can
  come from the environment alone. `allow_environment_variables` called with
  `defined_only=True` narrows the lookup to names in `class_defaults` or
  `class_aliases`, the final names aliases point to. An alias is read
  through its final name, so it follows the same rule.
- `verify_config` prints the default used for each missing key, and
  `generate_config` prints every default. Never put real secrets in
  `Config.define` defaults, fixtures or examples.
- Report vulnerabilities privately as described in
  [SECURITY.md](SECURITY.md), never in a public issue.
