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

Care should