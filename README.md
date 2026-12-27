# BlobStore

A horizontally scalable, distributed blob storage service built for the IRIO course.

Clients upload, download and delete binary blobs. Metadata lives in an external database
(assumed always available), while blob data is spread across storage nodes in multiple zones.
Users authenticate with Firebase.

## Architecture

| Component | Role |
|-----------|------|
| **Load balancer** | Routes all BlobStore requests to healthy Coordinators across zones and relays their responses. |
| **Coordinator** | Verifies Firebase ID tokens and picks storage nodes. It streams blobs in chunks, deduplicates uploads and updates metadata. |
| **Storage Node** | Stores blobs on local disk. Coordinators read and write them over private gRPC streams. |
| **Replicator** | Consumes replication tasks and keeps the right number of replicas of each blob. |
| **Metadata DB** | Tables: `Users`, `Blobs`, `UserBlobs`, `StorageNodes`, `BlobLocations`. |
| **Task queue (Kafka)** | At-least-once delivery for `replication` and `deletion` topics. |

### Request flow

Each operation uses one HTTPS request to the load balancer. The client sends its Firebase
ID token in the `Authorization` header.

- For `POST /v1/blobs`, the client sets `Content-Length` to the total size and streams the raw
  bytes. The Coordinator forwards each chunk to the primary and returns the new or existing `blob_id`.
- For `GET /v1/blobs/{id}`, the Coordinator checks ownership, then streams the whole blob
  or the requested byte range back to the client.
- `DELETE /v1/blobs/{id}` removes the user's link to the blob. The Replicator deletes the
  replicas when no owners remain.

## Monitoring

Prometheus scrapes `GET /metrics` from every Coordinator, Storage Node and Replicator; each also exposes
`GET /health`. Grafana dashboards cover API performance, latency, storage node status and pending
replications. Alerts are graded critical / warning / info.

## Building the design document (Linux)

The design document is written in LaTeX (`main.tex`) and compiled to `main.pdf`.

### 1. Install TeX Live

```bash
sudo apt update
sudo apt install texlive-latex-base texlive-latex-recommended \
                 texlive-latex-extra texlive-pictures latexmk
```

### 2. Compile

```bash
latexmk -pdf main.tex
```

`latexmk` runs `pdflatex` as many times as needed for the table of contents and references.
Useful variants:

```bash
latexmk -pdf -pvc main.tex   # recompile automatically on every save
latexmk -c                   # remove build files (.aux, .log, .toc, ...), keep main.pdf
latexmk -C                   # remove build files and main.pdf
```

Without `latexmk`, run `pdflatex main.tex` twice.

## Repository layout

```
main.tex                                LaTeX source of the design document
main.pdf                                Compiled design document
```

## Status

Design phase. Tech stack, testing and infrastructure are still to be decided.
