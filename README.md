# Paperpod-Test

A simple Python hello world application featuring a Richard Feynman story.

## Description

This project contains a simple Python script that prints "Hello, World!" and shares an inspiring story about physicist Richard Feynman's approach to understanding and teaching complex concepts.

## Prerequisites

- Python 3.x installed on your system (if running locally)
- Docker installed (if using Docker)

## Running Locally

To run this project locally:

```bash
python hello_world.py
```

Or using Python 3 explicitly:

```bash
python3 hello_world.py
```

## Docker Usage

### Building the Docker Image

To build the Docker image for this project:

```bash
docker build -t paperpod-test .
```

### Running the Container

To run the container:

```bash
docker run paperpod-test
```

### Running with Custom Tag

You can tag the image with a specific version:

```bash
docker build -t paperpod-test:latest .
docker run paperpod-test:latest
```

## Project Structure

```
Paperpod-Test/
├── hello_world.py    # Main Python script
├── Dockerfile        # Docker configuration
└── README.md         # This file
```

## Future Development

This repository is set up to be easily containerized and can be extended with additional features as needed.

