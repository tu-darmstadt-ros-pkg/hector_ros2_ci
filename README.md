# hector_ros2_ci

Reusable GitHub Actions CI for Hector ROS 2 packages: lint, build and test against prebuilt dependencies from [deb.teamhector.de](http://deb.teamhector.de).

Only your repository is built from source. Everything else is installed as binary packages via `rosdep`, unless you list unreleased dependencies in a `.repos` file (see [Dependencies from source](#dependencies-from-source)).

## Usage

There are two reusable workflows. Use one or both:

| Workflow             | Does                                                    |
| -------------------- | ------------------------------------------------------- |
| `pre-commit.yml`     | Runs [pre-commit](https://pre-commit.com) on all files (needs a `.pre-commit-config.yaml`). |
| `build-and-test.yml` | Installs dependencies with `rosdep`, then `colcon build` and `colcon test`. |

Add `.github/workflows/ci.yml` to your repository:

```yaml
name: CI

on:
  push:
    branches: [jazzy]
  pull_request:

jobs:
  pre-commit:
    uses: tu-darmstadt-ros-pkg/hector_ros2_ci/.github/workflows/pre-commit.yml@v1
  build-and-test:
    uses: tu-darmstadt-ros-pkg/hector_ros2_ci/.github/workflows/build-and-test.yml@v1
```

Lint only? Just remove the `build-and-test` job (and vice versa).

Make sure all dependencies are declared in your `package.xml` files.

### Options for `build-and-test.yml`

| Input        | Default          | Description                                                               |
| ------------ | ---------------- | ------------------------------------------------------------------------- |
| `rosdistro`  | `lyrical`        | ROS 2 distribution, or a JSON list of several (`'["jazzy", "lyrical"]'`). |
| `runner`     | `ubuntu-24.04`   | Runner label, e.g. `ubuntu-24.04-arm` for arm64.                          |
| `build-type` | `RelWithDebInfo` | `CMAKE_BUILD_TYPE` of the build, e.g. `Debug`.                            |
| `cmake-args` |                  | Extra CMake arguments in shell syntax, quote values with spaces.          |
| `ctest-args` |                  | Arguments for `ctest`, e.g. `-j$(nproc)` to run tests in parallel or `-L <label>` for a subset. |
| `clang-tidy` | `false`          | Run `clang-tidy` on the repository's sources after the build. Any finding fails the job. |
| `repos`      | `ci.repos`       | Paths of `.repos` files with dependencies to build from source, separated by spaces. |

With a list, each distribution runs as its own job in parallel (a matrix); one failing distribution does not cancel the others.

```yaml
  build-and-test:
    uses: tu-darmstadt-ros-pkg/hector_ros2_ci/.github/workflows/build-and-test.yml@v1
    with:
      rosdistro: '["jazzy", "lyrical"]'
      runner: ubuntu-24.04-arm
```

Call the workflow twice for a second configuration, e.g. a subset of the tests under AddressSanitizer next to the normal build. Both jobs run in parallel:

```yaml
  asan:
    uses: tu-darmstadt-ros-pkg/hector_ros2_ci/.github/workflows/build-and-test.yml@v1
    with:
      cmake-args: '"-DCMAKE_CXX_FLAGS=-fsanitize=address -fno-omit-frame-pointer"'
      ctest-args: -j$(nproc) -L concurrency
```

`clang-tidy` reads the `.clang-tidy` files of the repository, without one it runs its default checks. Tests running in parallel must not share a ROS domain, see `ament_add_ros_isolated_gtest` in `ament_cmake_ros`.

### Dependencies from source

A dependency that is not on the build server yet can be built from source. List it in a [vcstool](https://github.com/dirk-thomas/vcstool) file `ci.repos` in the root of your repository:

```yaml
repositories:
  hector_stability_metrics:
    type: git
    url: https://github.com/tu-darmstadt-ros-pkg/hector_stability_metrics.git
    version: 9f12ab3be73888831e206d0905659350a5f2ce89
```

Pin a tag or commit, so a rerun builds the same sources.

- Each path in `repos` is looked up in your repository and in every imported git repository, level by level, so dependencies of dependencies come along. Each file is imported once, so cycles end. Other `.repos` files are ignored.
- A repository that names the file differently can be followed by adding its path, e.g. `repos: ci.repos deps.repos`. An empty `repos` imports nothing.
- The first pin of a path wins, so your file overrides the pins of your dependencies. Name each entry after its repository, so a cycle back to a repository finds it already there.
- Only the packages your repository needs are built, and only your repository's packages are tested. Dependencies are built with their tests and your `cmake-args`, so rosdep needs their test dependencies too.
- Git submodules are cloned.
- The repositories must be public.

Remove the file once the dependencies are released.

## What `build-and-test` does

In a `ros:<rosdistro>-ros-base` container it

1. adds the Hector apt repository and rosdep rules,
2. imports the `repos` files, if any, installs `hector_workspace` and runs `rosdep install` for the repository's packages and their dependencies in the workspace,
3. runs `colcon build`, optionally `clang-tidy`, then `colcon test` and `colcon test-result` for the repository's packages.

Builds go through [ccache](https://ccache.dev). Its cache is kept per distribution, architecture and configuration (`build-type` and `cmake-args`), so a second push to a pull request compiles only what changed. Pull requests start from the cache of their base branch.

Hector packages are installed to `/opt/hector/<rosdistro>` and take precedence over `/opt/ros/<rosdistro>`, just like in the Hector workspace. Build and test source `/opt/hector/<rosdistro>/setup.bash`, so package environment hooks apply.

## Good to know

- **Dependencies come from the latest released packages** on the build server, not from source, unless listed in `repos`. If you change two repositories at once (e.g. a `*_msgs` package and its user), the second one can only pass after the build server has published the first.
- **`Cannot locate rosdep definition for [xyz]`** means `xyz` is neither in rosdistro nor on the Hector build server. Add the package to the build server, or fix the name in `package.xml`.
- Both workflows need no secrets and only read access.

## Maintenance

Changes are tested by [ci.yml](.github/workflows/ci.yml), which runs both workflows from the current branch on this repository (building the smoke package in [test/](test/hector_ci_smoke)). Run `pre-commit install` to lint locally.

Callers use the `v1` tag. After merging a change to `main` with green CI, move the tag:

```bash
git tag -f v1 && git push -f origin v1
```

Use a new major tag (`v2`) for changes that require callers to adapt.
