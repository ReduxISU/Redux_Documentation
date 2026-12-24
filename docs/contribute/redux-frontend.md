---
description: How to run and test Redux_Frontend, the website planned to replace Redux_GUI.
sources:
  - Redux_Frontend:README.md
  - Redux_Frontend:CONTRIBUTING.md
  - Redux_Frontend:package.json
  - Redux_Frontend:.env.example
  - Redux_Frontend:rbs.toml
  - Redux_Frontend:.devcontainer/**
  - Redux_Frontend:.github/workflows/**
---

# Redux_Frontend

[Redux_Frontend][repo-frontend] is the new website for Redux, in development. It is planned to
replace [Redux_GUI](redux-gui.md), which runs [redux.isu.edu][redux-site] today. It is built around
browsing: a searchable catalog of problems with filters, a page for each problem, and a graph of the
reductions between them. Both websites call the same Redux API.

- **Default branch:** `main`
- **Port:** 3000, the same as Redux_GUI, so run one at a time
- **Check:** `build-test / ci`, which **reports only** for now and is planned to become required
- **Node:** 24 or newer
- **License:** BSD 3-Clause

The steps every repository shares are in [How to contribute](index.md). This page covers what's
particular to Redux_Frontend.

## Run it

The devcontainer has Node, rbs, and access to Docker, and publishes port 3000. Open it as described
in [Open the devcontainer](index.md#open-the-devcontainer).

!!! warning "It uses the live site's API unless you say otherwise"

    `.env.example` points at the **live site's API**. Edit `.env.local` to use a local API instead,
    so your work never touches the live site.

1. Start a local API from its published image:

    ```bash
    docker run -d --name redux-api -p 27000:27000 ghcr.io/reduxisu/redux:latest
    ```

2. Copy the settings file:

    ```bash
    cp .env.example .env.local
    ```

3. In `.env.local`, set the API's address. Keep the slash at the end:

    ```text
    REDUX_BASE_URL=http://localhost:27000/
    ```

    That address is for running on your computer. Inside a container, `localhost` is the container
    itself, so use `http://host.docker.internal:27000/` with Docker Desktop.

4. Install the dependencies and start the site:

    ```bash
    npm install
    npm run dev
    ```

Open <http://localhost:3000>. If pages load but show no data, check `REDUX_BASE_URL` first.

## Test it

```bash
npm test                # the unit tests
npm run lint            # ESLint
npm run format:check    # formatting; npm run format fixes it
npm run test:e2e        # the browser tests, with Playwright
```

The browser tests need Playwright's browsers, which `npx playwright install` downloads.

## What the check runs

Redux_Frontend's `rbs.toml` uses the `npm` engine. It audits, checks formatting, lints, runs the unit
tests, builds the image, and runs the browser tests against it with a Redux API beside it.

It runs rbs with `soft: true`, so the check reports problems without failing. Read the report on your
pull request even when the check is green. The plan is for problems to block a merge. No image is
published yet.

## Branches

Branch from `main`, and open your pull request into `main`. A `production` branch will hold the
deployed code once the site is officially deployed. It doesn't exist yet, and it won't take pull
requests: the project owner will move finished work to it from `main`.

## Where labels come from

The filter values and tag labels come from the API's `/Navigation/TagVocabulary`, and the names of
gadget kinds from `/Navigation/GadgetKinds`. To change that wording, change it in Redux, not here.
See [Discovery](../reference/api.md#discovery).
