# OpenRelik worker for THOR Lite

This worker uses [THOR Lite](https://www.nextron-systems.com/thor-lite/) from [Nextron Systems](https://nextron-systems.com/) to scan files and directories for malicious content.

![OpenRelik THOR Lite Worker Artifacts](img/openrelik-worker-thor-lite-artifacts.png?raw=true)

## Prerequisites

You need a valid THOR Lite license to use this worker. You can get a free license for non-commercial use from the [Nextron Systems website](https://www.nextron-systems.com/thor-lite/#get-thor).

## Installation Instructions

> Note: Last tested with OpenRelik `0.18`. Use `OPENRELIK_VERSION=0.18` in your `config.env` file (the default of the OpenRelik installer for 0.18).

Add this to your `docker-compose.yml` file:
```yaml
  openrelik-worker-thor-lite:
    container_name: openrelik-worker-thor-lite
    image: ghcr.io/nextron-labs/openrelik-worker-thor-lite:latest
    restart: always
    environment:
      - REDIS_URL=redis://openrelik-redis:6379
      - OPENRELIK_PYDEBUG=0
      - OPENRELIK_PYDEBUG_PORT=5678
      - THOR_LICENSE=<your license key, base64 encoded>
    volumes:
      # Indicate shared mount for SELinux; :z is ignored on platforms without SELinux.
      - ./data:/usr/share/openrelik/data:z
    command: "celery --app=src.app worker --task-events --concurrency=2 --loglevel=INFO -Q openrelik-worker-thor-lite"
```

### License

To get your THOR Lite license file as a base64-encoded string in one line (on macOS or Linux), you can do:

```bash
cat thor-lite-56fe90b8-3c3864bb-20230131-20240208.lic | base64
```

Then copy the output and paste it into the `THOR_LICENSE` environment variable in your `docker-compose.yml` file.

### HTML Report

The THOR 11 HTML report is an interactive report that needs JavaScript. OpenRelik cannot show it as an embedded preview: download `Thor_Lite_HTML_report.html` from the workflow results and open it in your browser.

#### Embedded Preview (OpenRelik up to 0.7.0)

> Note: You need to add `openrelik:worker:thor-lite:html_report` to `[ui] allowed_data_types_preview` in your `settings.toml` to get embedded previews of the HTML reports that the worker generates. This only works for static HTML reports (THOR 10): the preview frame does not run JavaScript, and since OpenRelik 0.18 the server also strips scripts and styles from previewed HTML.

![OpenRelik THOR Lite Worker HTML Report](img/openrelik-worker-thor-lite-html-report.png?raw=true)
