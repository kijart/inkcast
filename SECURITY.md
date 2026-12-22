# Security policy

inkcast is a self-hosted server for the home network: displays connect to it, it renders the pages listed in its configuration and pushes the images back. Reports that help keep it safe on that network are very welcome.

## Supported versions

Only the latest release (the newest `x.y.z` tag on [GitHub Releases](https://github.com/kijart/inkcast/releases)) gets security fixes. The `latest` image tag follows `master`; the version tags (`0.3`, `0.3.0`) follow releases.

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub: open the **Security** tab of this repository and choose **Report a vulnerability**. Do not open a public issue or pull request for a security problem.

A useful report includes:

- what an attacker can achieve and under which conditions, for example from the network or from a display;
- steps to reproduce it, with the inkcast version (shown in the status page footer, or the image tag) and how it runs (the published image, `docker compose`, or `uv run`).

Logs and configuration attached to a report should not contain private URLs or display UUIDs you want to keep.

## What to expect

This is a personal project maintained in spare time, so replies are best effort: an acknowledgement usually within a week, then updates in the private advisory until the issue is fixed or ruled out. Once a fix is released, the advisory is published, crediting the reporter if they wish.

## Scope

In scope:

- anything reaching the display port (`11113`) or the status page (`8000`) being able to crash inkcast, run code, read files or make it fetch URLs that are not in its configuration;
- data a display reports showing up unescaped on the status page or in `about:device`;
- the container image: running as root, writing outside `/tmp`, or not working with the read-only and no-capabilities settings the README shows;
- the release pipeline and what it publishes: the GitHub workflows, the release tags and the images on ghcr.io and Docker Hub.

Out of scope:

- the limits of the Visionect protocol, documented in the README's [Security](README.md#security) section: it has no authentication, so anything on the network can claim to be any display, and the link is unencrypted;
- setups that expose inkcast's ports to the internet;
- what the pages inkcast is configured to render do: the configuration is trusted;
- vulnerabilities in [pyvisionect](https://github.com/schlarpc/pyvisionect), Chromium or Playwright themselves: please report them to those projects;
- findings in the base image that have no fix yet or do not affect inkcast.
