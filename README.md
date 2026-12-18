# Structurizr

Structurizr is a "models as code" tool designed for the [C4 model](https://c4model.com) - you write [Structurizr DSL](https://docs.structurizr.com/dsl) to create multiple software architecture diagrams from a single model. Structurizr was created by [the author of the C4 model](https://simonbrown.je) and remains the reference implementation, making it the best choice if you are looking for compliance and compatibility with the C4 model.

- [Structurizr DSL - Example](https://docs.structurizr.com/dsl/example)
- [Structurizr DSL - Tutorial](https://docs.structurizr.com/dsl/tutorial)

## Quickstart

The two quickest ways to get started with the Structurizr tooling are:

1. Visit [playground.structurizr.com](https://playground.structurizr.com) to try Structurizr without installing any tooling.
2. Use Structurizr [local](https://docs.structurizr.com/local) via the pre-built Docker image to create diagrams on your computer - see [local - Quickstart](https://docs.structurizr.com/local/quickstart).

[![Structurizr playground](https://docs.structurizr.com/images/playground.png)](https://playground.structurizr.com)

## Documentation

See [docs.structurizr.com](https://docs.structurizr.com) for documentation, getting started guides, tutorials, etc.

## This fork

This is a private copy of [structurizr/structurizr](https://github.com/structurizr/structurizr). The `trace-animation` branch changes the diagram page:

- Animation steps flow: each new line runs a pass of marching dashes, new boxes pulse, earlier steps dim and the last step stays on screen.
- Hovering a box keeps it and its neighbours lit and dims the rest; a streak runs once along each connected line, green for outward lines and violet for inward lines, and each line keeps a glow in its colour while the hover lasts. Hovering a line glows its source cyan and its destination violet.
- Motion speed is in diagram units, so a line takes the same time to cross at any zoom or window size.
- Dark mode uses a slate palette with a near-black canvas.
- A line with Orthogonal routing meets a box level with its nearest corner point (the `perpendicular` anchor of JointJS), so several lines on one side of a box each get their own place and do not share the middle of the side.
- The diagram scripts and stylesheet are served with `Cache-Control: no-cache`, so a normal reload picks up a rebuild.

The pre-built `structurizr/structurizr` image carries a licence that forbids modifying it, so this fork is built from source. The source is Apache 2.0.

### Build and run with Docker

No local JDK or Maven is needed; the build runs in a Maven container. From the repository root:

```bash
# 1. Build the application (the named volume keeps the Maven cache between builds)
docker run --rm -v "$PWD":/src -v structurizr-m2:/root/.m2 -w /src \
  maven:3.9.11-eclipse-temurin-21 \
  mvn -B -q -DskipTests package -pl structurizr-application -am

# 2. Build the image
docker build -f structurizr-application/Dockerfiles/eclipse-temurin-noble \
  -t structurizr-local:trace .

# 3. Run local mode against a folder that holds workspace.dsl (and workspace.json, once saved)
docker run -d --name structurizr -p 127.0.0.1:8080:8080 \
  -v /path/to/your/workspace:/usr/local/structurizr \
  structurizr-local:trace local
```

Then open <http://localhost:8080>. The folder is mounted read-write: layout changes made in the browser are saved to `workspace.json` next to the DSL. If port 8080 is taken, change the host side of `-p`, for example `-p 127.0.0.1:8090:8080`.

To pick up a code change, repeat steps 1 and 2, then replace the container:

```bash
docker rm -f structurizr
docker run -d --name structurizr -p 127.0.0.1:8080:8080 \
  -v /path/to/your/workspace:/usr/local/structurizr \
  structurizr-local:trace local
```

Each rebuild leaves the previous image untagged (about 1.4 GB); `docker image prune` removes them. The `eclipse-temurin-alpine` Dockerfile in the same directory produces a smaller image. The other commands the image accepts (for example `export -f json -o <dir>`, or `help`) are those of the upstream `structurizr/structurizr` image.
