# Best Invidious 4 FreeTube

`invidious-best` finds a currently available, fast public Invidious instance with API support. It is intended as a fallback in case FreeTube's Local API crashes.

## Quick Start

```
wget -qO- https://raw.githubusercontent.com/actionschnitzel/invidious-best/refs/heads/main/invidious-best | python3
```
In FreeTube select Invidious as Background API. Set the script's output aus default and reload.

## How the Best Instance Is Selected

1. The script downloads the official instance list from `https://api.invidious.io/instances.json?sort_by=health`.
2. It checks all listed instances in parallel. Only instances with HTTPS, API support, and CORS enabled are considered.
3. For each matching instance, it requests `/api/v1/stats`. An instance is considered reachable if it responds within the timeout and returns valid Invidious statistics.
4. Response times are sorted. By default, the script outputs the URL of the fastest instance. Using `--list` displays all reachable instances along with their measured response times.

The measurement is only a snapshot: network conditions and instance availability can change at any time. Furthermore, the response time of the statistics endpoint is not a comprehensive speed test of all an instance's features.

## Requirements

- Python 3
- An internet connection

The script uses only modules from the Python standard library. No additional packages need to be installed.

## Usage

From the project's directory:

```sh
./invidious-best
```

The script outputs the URL of the fastest reachable instance, for example:

```text
https://example.org
```

Display all reachable instances along with their response times:

```sh
./invidious-best --list
```

Adjust the timeout per instance and the maximum number of parallel checks:

```sh
./invidious-best --timeout 5 --workers 20
```

- `--timeout SECONDS`: Timeout for each instance. Default: `8`.
- `--workers NUMBER`: Maximum number of parallel checks. Default: `10`.
- `--list`: Display all reachable instances, sorted by response time.
- `--help`: Display help for the available options.

If invalid timeout or worker values are provided (values less than or equal to `0`), if fetching the instance list fails, or if no suitable instance is reachable, the script displays an error message and exits with a non-zero status code.
