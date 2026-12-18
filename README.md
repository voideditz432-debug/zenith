# ZENITH

A responsive, browser-based assistant interface with five workspaces:

- General
- Coding
- Writing
- Study
- Practical

## Current status

This repository contains a static HTML prototype in `index.html`. It is not connected to a live AI model yet. Until a secure backend is configured, do not describe its messages as AI-generated.

## Run the prototype

Open `index.html` in a modern browser, or publish the repository using a static-site host. No software installation or build step is required.

## Safety and privacy

- Never put API keys, access tokens, passwords, or other secrets in `index.html`, browser JavaScript, public repository files, or public client-side variables.
- A browser-only static site cannot keep a provider key private.
- A real AI connection must call a separately hosted server-side backend that stores credentials privately and applies request limits.
- Do not ask visitors to submit passwords or confidential information.
- Keep the prototype clearly labelled until real inference is implemented and tested.

## Free-first development plan

1. Preserve and test the static interface.
2. Select a backend only after checking its current age requirements, free-tier limits, privacy terms, and whether it requires a payment method.
3. Have a parent or guardian supervise any cloud account, credentials, deployment, and public launch.
4. Add a server-side endpoint only when a suitable, genuinely no-payment option has been verified.
5. Test rate limits, errors, and abuse protections before inviting public users.

## Hosting note

The original Hugging Face Space and this GitHub repository are separate projects. Updating this repository does not automatically update the Hugging Face Space unless a deployment connection is configured.
