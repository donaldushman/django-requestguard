# django-requestguard

[![PyPI version](https://img.shields.io/pypi/v/django-requestguard.svg)](https://pypi.org/project/django-requestguard/)
[![Python versions](https://img.shields.io/pypi/pyversions/django-requestguard.svg)](https://pypi.org/project/django-requestguard/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

Lightweight, configurable request filtering middleware for Django projects.

`django-requestguard` rejects common scanner requests and unwanted crawler traffic early in Django's request-processing lifecycle, reducing unnecessary application processing.

## Features

- Built-in protection against common sensitive file and directory requests.
- Optional, centrally managed path rules stored in Amazon S3.
- Opt-in user-agent filtering.
- Case-insensitive path and user-agent matching.
- Validated and atomic activation of remote path rules.
- Structured logging of blocked requests.
- No database queries or remote service calls during request filtering.
- No database models or migrations required.

The package is designed to complement existing security measures. It is not intended to replace a web application firewall (WAF), rate limiting, DDoS protection, or Django's built-in security mechanisms.

## Requirements

- Python 3.10 or later.
- Django 4.2 or later.

Amazon S3 configuration is optional. The package works with its built-in rules without AWS credentials or an S3 bucket.

## Installation

```bash
pip install django-requestguard
```

## Django Configuration

Add the application to `INSTALLED_APPS`:

```python
INSTALLED_APPS = [
    # ...
    "django_requestguard",
]
```

Add the middleware near the beginning of `MIDDLEWARE`:

```python
MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "django_requestguard.middleware.BlockBotsMiddleware",
    # ...
]
```

Placing the middleware before session and authentication middleware allows unwanted requests to be rejected before unnecessary downstream application processing occurs.

No additional configuration is required to enable the built-in path protections.

## Default Behavior

By default:

- Built-in path protections are enabled.
- Remote path rules are optional.
- User-agent filtering is disabled.
- Blocked paths return HTTP 404.
- Blocked user agents return HTTP 403.

### Built-in Path Rules

The following path segments are blocked wherever they appear in the request path:

| Path segment | Match type |
|---|---|
| `.env` | Exact |
| `.aws` | Exact |
| `.ssh` | Exact |
| `.htaccess` | Exact |
| `.htpasswd` | Exact |
| `manage.py` | Exact |
| `settings.py` | Exact |
| `.env.` | Segment prefix |

For example, requests for `/.env`, `/backup/.env.local`, and `/config/settings.py` are blocked.

All path matching is case-insensitive. Remote rules supplement these built-in protections rather than replacing them.

## Configuration

Configuration values are resolved in the following order:

1. Django settings.
2. Environment variables.
3. Built-in defaults.

This allows configuration to be managed through Django's settings module or through environment variables provided by hosting platforms such as Heroku.

Collection-based settings, such as custom user-agent patterns, should be defined as Python collections in Django settings.

## Optional S3 Path Rules

Additional blocked-path rules can be stored in a JSON file in Amazon S3.

This is particularly useful when maintaining multiple Django applications that share a common set of request-filtering rules. Rules can be maintained centrally without modifying each application's source code.

### S3 Settings

| Setting | Default |
|---|---|
| `BLOCKED_PATHS_BUCKET` | Not configured |
| `BLOCKED_PATHS_KEY` | `django/security/blocked-paths.json` |
| `BLOCKED_PATHS_AWS_REGION` | `us-east-2` |
| `BLOCKED_PATHS_MAX_DOWNLOAD_BYTES` | `1048576` (1 MiB) |
| `BLOCKED_PATHS_CONNECT_TIMEOUT` | `3` seconds |
| `BLOCKED_PATHS_READ_TIMEOUT` | `5` seconds |
| `BLOCKED_PATHS_AWS_ACCESS_KEY_ID` | Not configured |
| `BLOCKED_PATHS_AWS_SECRET_ACCESS_KEY` | Not configured |
| `BLOCKED_PATHS_AWS_SESSION_TOKEN` | Not configured |

To enable remote rules, configure an S3 bucket:

```bash
BLOCKED_PATHS_BUCKET=my-security-configs
BLOCKED_PATHS_KEY=django/security/blocked-paths.json
BLOCKED_PATHS_AWS_REGION=us-east-2
```

The same values can be configured in Django settings:

```python
BLOCKED_PATHS_BUCKET = "my-security-configs"
BLOCKED_PATHS_KEY = "django/security/blocked-paths.json"
BLOCKED_PATHS_AWS_REGION = "us-east-2"
```

If package-specific AWS credentials are not provided, boto3 uses its standard credential provider chain.

Explicit access and secret keys must be configured together. A package-specific session token requires both keys.

The AWS identity used by the application should have only the permissions necessary to retrieve the configured S3 object, typically `s3:GetObject` for that object. The bucket does not need to be publicly accessible.

### Rule Format

The JSON configuration uses the following structure:

```json
{
    "schema": 1,
    "rules": {
        "contains": [
            "/.git/",
            ".sql"
        ],
        "starts_with": [
            "/private/"
        ]
    }
}
```

Two additional rule types are supported:

- `contains`: Matches a substring anywhere in the request path.
- `starts_with`: Matches a prefix at the beginning of the request path.

Patterns are normalized to lowercase, surrounding whitespace is removed, and duplicate patterns are consolidated.

These are literal string matches, not regular expressions.

### Rule Validation

Remote configurations are validated before activation.

Validation includes:

- Supported schema version.
- Supported rule types.
- Valid JSON structure.
- String-based rule values.
- Maximum download size.
- Maximum of 10,000 rules per rule type.
- Maximum pattern length of 500 characters.

If validation fails, the existing rules remain active.

Care should be taken when defining broad patterns, as they may also match legitimate application URLs.

### Rule Loading and Updates

Remote rules are downloaded when the middleware is initialized and stored in memory.

With Gunicorn, `--preload` loads the application and its rules before worker processes are forked. Without preloading, workers normally load their own copies during initialization.

If S3 is unavailable, credentials are invalid, or the configuration cannot be validated, the application continues using its existing rules. For a newly started process, this means the built-in rules remain active.

Changes to the S3 configuration require application process reinitialization, typically through a restart or redeployment. Rules are not automatically refreshed during request processing.

## Optional User-Agent Filtering

User-agent filtering is disabled by default.

To enable it, add the following to Django settings:

```python
REQUESTGUARD_BLOCK_USER_AGENTS = True
```

Alternatively, set the environment variable:

```bash
REQUESTGUARD_BLOCK_USER_AGENTS=true
```

The package includes a small curated list of unwanted crawler identifiers:

- `Bytespider`
- `SemrushBot`
- `ExaSearchBot`
- `SEOJuice-SearchBot`
- `RecordedFuture Global Inventory Crawler`
- `RealCyber-enricher`

Matching is case-insensitive and uses substrings of the request's user-agent header.

User-agent headers are self-reported and are not proof of crawler identity.

### Additional Blocked User Agents

Additional patterns can be configured in Django settings:

```python
REQUESTGUARD_EXTRA_BLOCKED_USER_AGENTS = [
    "MyUnwantedCrawler",
]
```

### Excluding Blocked Patterns

Individual patterns can be removed from the combined blocklist:

```python
REQUESTGUARD_ALLOWED_USER_AGENTS = [
    "semrushbot",
]
```

The allowed list removes exact, normalized patterns from the combined blocklist. It does not bypass sensitive-path rules or provide a general-purpose trusted-user-agent allowlist.

Both settings must contain Python collections of strings. Environment variable strings must be parsed into collections in Django settings before use.

## Request Processing

Requests are evaluated in the following order:

1. Built-in exact path segment rules.
2. Built-in path segment prefix rules.
3. Additional path substring rules.
4. Additional path prefix rules.
5. Optional user-agent rules.

The first matching rule determines the response.

| Result | Behavior |
|---|---|
| Blocked path | HTTP 404 |
| Blocked user agent | HTTP 403 |
| No matching rule | Normal Django request processing |

Path rules take precedence over user-agent rules.

Filtering is performed locally using in-memory path rules and configured user-agent patterns. No database queries, S3 requests, or external service lookups are required by the filtering logic during normal request processing.

## Blocked-Request Logging

Every blocked request emits an `INFO` message to the `django_requestguard` Python logger.

For example:

```text
blocked_request reason=blocked_user_agent path=/events/ rule=bytespider status=403
```

The following fields are also available as `LogRecord` attributes for structured logging:

| Attribute | Description |
|---|---|
| `requestguard_reason` | `blocked_path` or `blocked_user_agent` |
| `requestguard_rule` | Matched blocking rule |
| `requestguard_path` | Request path |
| `requestguard_status` | HTTP response status |

Request bodies, query strings, IP addresses, cookies, and complete user-agent headers are not intentionally logged.

The request path itself may still contain sensitive values. Applications should avoid embedding secrets in URL paths.

### Logging Configuration

Use Django's standard logging configuration to route or suppress blocked-request messages.

For example, to include them in Heroku application logs:

```python
LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "handlers": {
        "console": {
            "class": "logging.StreamHandler",
        },
    },
    "loggers": {
        "django_requestguard": {
            "handlers": ["console"],
            "level": "INFO",
            "propagate": False,
        },
    },
}
```

Merge this example into your existing `LOGGING` dictionary rather than replacing the application's logging configuration.

Logging does not change which requests are blocked or their HTTP response status.

## Design Philosophy

`django-requestguard` is intentionally focused on a small set of responsibilities:

- Reject unwanted requests before unnecessary application processing occurs.
- Keep configuration straightforward.
- Support centralized rule management without introducing a runtime dependency on a remote service.
- Avoid unnecessary infrastructure and application complexity.
- Preserve normal application behavior when optional services are unavailable.

It is intended to be a lightweight component of a broader application security strategy rather than a comprehensive security platform.

## Development

Clone the repository and install the package with its development dependencies:

```bash
git clone https://github.com/donaldushman/django-requestguard.git
cd django-requestguard

python -m venv .venv
source .venv/bin/activate

python -m pip install -e ".[dev]"
```

### Running Tests

```bash
python -m pytest
```

The test suite covers built-in path protections, remote rule validation and loading, user-agent filtering, and blocked-request logging.

## Project Links

- [GitHub Repository](https://github.com/donaldushman/django-requestguard)
- [PyPI](https://pypi.org/project/django-requestguard/)
- [Changelog](https://github.com/donaldushman/django-requestguard/blob/main/CHANGELOG.md)
- [Issue Tracker](https://github.com/donaldushman/django-requestguard/issues)

## License

Released under the MIT License. See [LICENSE](https://github.com/donaldushman/django-requestguard/blob/main/LICENSE) for details.
