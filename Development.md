# Development

Cogwork Engine targets PHP 8.3 and uses server-rendered HTML, vanilla JavaScript,
PDO, and resumable HTTP jobs. Production has no third-party runtime package
dependency; Composer is used for development tests.

## Test locally

```bash
composer install
composer test
```

Or use Docker:

```bash
docker compose --profile test run --rm test
```

Tests use isolated temporary data and do not require access to the live Modrinth
API.

## Translations

English and German dictionaries live in `lang/en_US.php` and `lang/de_DE.php`.
To add a locale, copy the English dictionary, translate values without changing
keys or named `{placeholders}`, add the locale to `Translator::SUPPORTED`, and
run the complete test suite. Translation values are plain text; templates own
HTML and escape output at its context.

## Contributions

Keep runtime data and credentials out of commits. Include tests for changed
behavior, run Composer validation and PHPUnit, and update the wiki or offline
operations guide when a workflow changes. Report vulnerabilities through
GitHub's private vulnerability reporting rather than a public issue.
