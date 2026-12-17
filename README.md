# BlobStore

A horizontally scalable, distributed blob storage service built for the IRIO course.

Clients upload, download and delete binary blobs. Metadata lives in an external database
(assumed always available), while blob data is spread across storage nodes in multiple zones.
Users authenticate with Firebase.

## Architecture

| Component | Role |
|-----------|------|
| **Load balancer** | Spreads client traffic across Coordinators and fails over to other zones. |
| **Coordinator** | Verifies Firebase ID tokens, deduplicates blobs by hash, picks a storage node with enough free space, issues short-lived upload/read tokens, and records state in the metadata DB. |
| **Storage Node** | Stores and serves blob data directly to clients, confirms writes/deletes to the Coordinator. |
| **Replicator** | Consumes replication tasks and keeps the right number of replicas of each blob. |
| **Metadata DB** | Tables: `Users`, `Blobs`, `UserBlobs`, `StorageNodes`, `BlobLocations`. |
| **Task queue (Kafka)** | At-least-once delivery for `replication` and `deletion` topics. |

### Request flow

- **Write:** client sends `blob_hash` + `blob_size` to a Coordinator → gets back `blob_id`, a storage
  node address and an upload token → uploads directly to the storage node → node confirms to the
  Coordinator, which marks the blob `AVAILABLE` and queues replication. Already-stored blobs (same hash)
  are deduplicated and simply linked to the user.
- **Read:** Coordinator checks ownership, returns a storage node address and a read token; the client
  downloads directly from the node.
- **Delete:** removes the user's link to the blob; the data itself is deleted from all nodes only when
  no other user references it.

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
