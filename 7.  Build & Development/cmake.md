# CMAKE — Exhaustive Command & Flags Reference

Complete subcommands, flags, examples, and short explanations for **cmake** command on **Ubuntu 22.04 (Jammy)** with **Linux kernel 6.8** environments.

---

## 1) `cmake` — Description

CMake is a cross-platform build system generator. It processes configuration files (`CMakeLists.txt`) to generate build systems such as Makefiles, Ninja, Visual Studio projects, and more.

---

## 2) Global Flags Examples & Explanation

* `-S <path>` : Source directory

```bash
cmake -S . -B build
# Sets current directory as source
```

* `-B <path>` : Build directory

```bash
cmake -S . -B build
# Uses build/ folder for generated build files
```

* `-G <generator>` : Specify build generator (Unix Makefiles, Ninja)

```bash
cmake -S . -B build -G "Ninja"
# Generates Ninja build files
```

* `-D<var>=<value>` : Set cache variables

```bash
cmake -S . -B build -DDEBUG_MODE=ON
# Enables DEBUG_MODE in the build config
```

* `-C <initial_cache>` : Pre-load a script with cache entries

```bash
cmake -S . -B build -C init.cmake
# Loads initial configuration values
```

* `--build <dir>` : Build the project

```bash
cmake --build build
# Builds using the generated build system
```

* `--install <dir>` : Install compiled output

```bash
cmake --install build --prefix /usr/local
# Installs to /usr/local directory
```

* `--log-level=<level>` : Set log verbosity (`TRACE`, `DEBUG`, `STATUS`, etc.)

```bash
cmake -S . -B build --log-level=DEBUG
# Verbose CMake processing
```

* `--trace`, `--trace-expand` : Debug project evaluation

```bash
cmake -S . -B build --trace
# Shows each command executed during configuration
```

* `--version` : Display version info

```bash
cmake --version
# Shows installed CMake version
```

---

## 3) Subcommands Examples & Explanation

### Project Configuration

* **Configure project**

```bash
cmake -S . -B build
# Generate build system files in build/ directory
```

* **Using presets**

```bash
cmake --preset release
# Applies preset from CMakePresets.json
```

* **Show targets**

```bash
cmake --build build --target help
# Lists all available compilation targets
```

---

### Build Operations

* `cmake --build`

```bash
cmake --build build --config Release
# Builds project in Release mode
```

* Parallel build

```bash
cmake --build build -j8
# Builds using 8 threads
```

* Build specific target

```bash
cmake --build build --target myapp
# Builds only the selected target
```

---

### Install Operations

* `cmake --install`

```bash
cmake --install build --prefix ./dist
# Installs files to custom dist directory
```

---

### Test Operations

* Enable testing inside CMake:

```bash
ctest --test-dir build
# Executes all tests associated with CMake project
```

* Run a specific test:

```bash
ctest --test-dir build -R my_test
# Executes tests matching "my_test"
```

* Verbose test output:

```bash
ctest --test-dir build -V
# Detailed test logs
```

---

### Cache & Debugging

* List cache entries

```bash
cmake -L build
# Shows CMake cached variables
```

* Remove the build directory and reconfigure

```bash
rm -rf build && cmake -S . -B build
# Clean configuration and re-run
```

* Debug variables

```bash
cmake -S . -B build --trace-expand
# Shows expanded trace output
```

---

### Generator Examples

* **Unix Makefiles**

```bash
cmake -S . -B build -G "Unix Makefiles"
make -C build
```

* **Ninja**

```bash
cmake -S . -B build -G Ninja
ninja -C build
```

---

## Notes & Best Practices

* Keep separate source (`-S`) and build (`-B`) directories for clean workflows.
* Use presets via `CMakePresets.json` to standardize build configurations.
* Always pass `-D` flags to configure project-specific options.
* Use Ninja for faster parallel builds.
* Enable unit testing using `ctest`.
* Use `--trace` or `--debug-output` when diagnosing configuration problems.
* Never edit `CMakeCache.txt` manually — use `-D` or GUI tools.

---

## Sources & Verification

Derived from `cmake --help`, `cmake --help-full`, and official CMake documentation on Ubuntu 22.04.
