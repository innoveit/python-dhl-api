# Changelog

## 3.0.2
- Require `certifi>=2026.10.18`, `urllib3>=2.8.0`, `requests>=2.33.0` and `idna>=3.15` to address known security vulnerabilities in the HTTP client dependencies.
- Move `build` and `twine` to development dependencies and require patched versions of Docutils and Pygments. Run `pipenv sync --dev` before building a release.

## 3.0.1
- Update example addresses and email addresses in the README.

## 3.0.0
- Require Python 3.12+.
- Add an explicit `urllib3>=2.6.2` dependency to address security updates.
- Document DHL service availability lookup notes.
