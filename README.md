# kmpy-dependency-injector

Kotlin Multiplatform transliteration scaffold for [dependency-injector `v4.49.1`][upstream].

- **Upstream archive**: `dependency_injector-4.49.1.tar.gz`
- **SHA-256**: `b4614fa3731ffec00a381aebc1d17317b0a3a407aa679f164a3ea03c347de691`
- **License**: `BSD License`
- **Kotlin namespace**: `io.github.kotlinmania.dependencyinjector`
- **Package source root**: `tmp/dependency_injector-4.49.1/src/dependency_injector/` (9 package `.py` modules)
- **Upstream source inventory (excl. tests/docs)**: 10 `.py`, 6 `.pyi`, 5 `.pyx`/`.pxd`, 3 `.c`/`.h`
- **Sibling `kmpy-*` dependencies**: `kmpy-typing-extensions`

## Transliteration & Verification

```sh
./scripts/regenerate-python.sh
./scripts/regenerate-python.sh --check
./gradlew test
./gradlew build
```

[upstream]: https://github.com/ets-labs/python-dependency-injector
