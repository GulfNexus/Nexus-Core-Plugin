# Nexus Core Plugin

Nexus Core is a work-in-progress browser extension intended to connect AI tools with the Nexus websites.

## Current status

The current main branch is not installable: popup.html contains JavaScript, popup.js contains HTML, styles.css contains JavaScript, this README previously contained CSS, and the manifest references missing files. Repair these issues before distributing or entering API keys.

## Planned direction

- Restore a working Chrome and Brave extension with minimal permissions.
- Add optional LM Studio and supported cloud-provider connections, with clear consent before sending page content.
- Provide configurable model routing and agent teams only after provider availability and usage can be verified. Percentages describe routing targets, not merged model weights or guaranteed quota measurements.
- Evaluate proposed improvements before applying them; do not execute generated code or privileged actions automatically.

## Security

Never commit API keys or personal data. Restrict access to stored credentials and disclose where requests are sent. A public repository is not a secure place to store secrets.
