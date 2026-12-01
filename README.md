# Ansible Hackathon

This repository contains the use-case descriptions and documentation for the Computacenter Ansible Hackathon.  

[![Linting](https://github.com/computacenter-com/ansible-hackathon/actions/workflows/ci.yml/badge.svg)](https://github.com/computacenter-com/ansible-hackathon/actions/workflows/ci.yml) [![Zensical Badge](https://img.shields.io/badge/Made_with_Zensical-grey?logo=zensical)](https://zensical.org/about/) [![prek](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/j178/prek/master/docs/assets/badge-v0.json)](https://github.com/j178/prek)

## Development

> Use the provided `Makefile` to setup the development environment!

The `all` target creates a Python VE with all requirements and installs the provided *pre-commit* hooks:

```console
make all
```

Running without specifying a target displays a *help* message.

Use the `clean` target to remove the development environment again after you are finished.

### Manual setup

Create a Python virtual environment:

```bash
python3 -m venv ve-mkdocs-dev
```

Activate VE:

```bash
source ve-mkdocs-dev/bin/activate
```

Install requirements from project directory:

```bash
pip3 install -r requirements.txt
```

Install *pre-commit* package and hooks:

```bash
pip3 install pre-commit
```

```bash
pre-commit install
```

You can run all hooks at any time:

```bash
pre-commit run -a
```

Get IP address:

```bash
hostname -I
```

Start MkDocs built-in dev-server for live-preview:

```bash
mkdocs serve -a 172.26.220.226:8080
```

## Pull Request Guidelines

Before opening a *pull request* make sure you followed the next couple of steps.

1. Use the provided `Makefile` to create a development environment!
2. Always **preview** the changes you made thoroughly, only commit your changes if everything looks as intended!
3. Use the provided *pre-commit* configuration, it will lint your Markdown files and also check for spelling errors!

## Build and publish guide manually

Use the provided `Containerfile` if you want to publish the Hackathon guide yourself.

Build the image:

```bash
podman build -t ansible-hackathon-guide .
```

Run a container from the previously build image, the webserver is available at Port 8080:

```bash
podman run -d -p 8080:8080/tcp --name workshop ansible-hackathon-guide
```
