# Personal Development Environment (PDE)

This repo defines how my development environment is set up and how to start new projects.

## Goals

- Start a new project from an idea and get to a running V1 quickly.
- Edit code from multiple tools (local IDE, Antigravity, Codex/ChatGPT, Google AI Studio).
- Run any project on any machine with minimal setup, using Docker.
- Recreate this environment easily on a new laptop.

## Local folder structure

All development work lives under my `Dev` folder (e.g. `~/Dev` or `C:\Users\<me>\Dev`):

```text
Dev/
  templates/   # local clones of template repos from GitHub
  projects/    # one folder per real project
  pde-config/  # this repo cloned locally
