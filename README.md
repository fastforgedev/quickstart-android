# Quickstart Android

[![Release](https://github.com/fastforgedev/quickstart-android/actions/workflows/release.yml/badge.svg)](https://github.com/fastforgedev/quickstart-android/actions/workflows/release.yml)

Minimal native [Android](https://developer.android.com) (Kotlin + Gradle Kotlin DSL) quickstart template preconfigured for building, packaging, and publishing with [Fastforge](https://fastforge.dev).

## What's Included

- Native Android app with `app/build.gradle.kts` and Gradle Wrapper (`./gradlew`)
- [`.fastforge/config.yaml`](.fastforge/config.yaml) project metadata & icon (`assets/icon.png`)
- [`.github/workflows/release.yml`](.github/workflows/release.yml) GitHub Actions workflow using `fastforgedev/actions/setup@main`, `fastforgedev/actions/package@main`, and `fastforgedev/actions/publish@main`

## Local Usage

```sh
fastforge package --platform android --targets apk,aab
```

## CI/CD with GitHub Actions

- Every push to `main` and pull request builds and packages Android `apk` and `aab` artifacts.
- Pushing a version tag (`git tag v0.1.0 && git push origin v0.1.0`) automatically publishes all packaged artifacts to GitHub Releases.

## Documentation

- [Fastforge Gradle Builder Guide](https://github.com/fastforgedev/fastforge/blob/main/docs/en/builders/gradle.md)
- [Fastforge GitHub Actions](https://github.com/fastforgedev/actions)

## License

[MIT](LICENSE)
