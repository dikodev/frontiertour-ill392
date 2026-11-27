# Optional exercise: HorizonDB diagnostics

In this exercise, you will check database connectivity, managed model aliases, AI Pipeline state, sink integrity, and DiskANN readiness after completing data setup.

## Before you begin

1. Complete [Part 2: Data setup](2-data-setup.md).
1. Open [3-diagnostics.ipynb](../code/3-diagnostics.ipynb) in VS Code and select your lab Python kernel.
1. Keep this guide open beside the notebook. These optional checks inspect the existing database; they do not repair its configuration.

## Setup and scope

Run these optional checks after Notebook 1. They are read-only except for opening database
connections. The notebook reports managed model aliases, AI Pipeline state, sink integrity,
DiskANN readiness, and source/sink linkage.

1. Run **Task 1 Cell 1** to load the environment and configure the database connection before the connectivity checks.

## Task 1: Connectivity, extensions, and managed aliases

**Notebook cell: Task 1 Cell 2.** Run this cell when instructed below.

The first referenced cell begins with `with psycopg.connect(**DB_CONFIG, autocommit=True) as conn, conn.cursor() as cur:`.

Expected lab aliases are `lab-chat` and `lab-embedding`, registered in Notebook 1.

## Task 2: Pipeline definition and run state

**Notebook cell: Task 2 Cell 1.** Run this cell when instructed below.

The first referenced cell begins with `with psycopg.connect(**DB_CONFIG, autocommit=True) as conn, conn.cursor() as cur:`.

`ai.status()` is the primary troubleshooting surface. Durable-instance history is printed only
when `pg_durable` is installed and `df.instances` is available.

## Task 3: Sink rows, embeddings, and linkage

**Notebook cell: Task 3 Cell 1.** Run this cell when instructed below.

The first referenced cell begins with `with psycopg.connect(**DB_CONFIG, autocommit=True) as conn, conn.cursor() as cur:`.

Healthy output has nonempty chunks, one 1536-dimension embedding per chunk, no missing copied
filter fields, no source cases without chunks, and no orphaned `doc_id` values.

## Task 4: DiskANN index readiness

**Notebook cell: Task 4 Cell 1.** Run this cell when instructed below.

The first referenced cell begins with `with psycopg.connect(**DB_CONFIG, autocommit=True) as conn, conn.cursor() as cur:`.

The vector index should be attached to `public.case_opinion_chunks.embedding` and report both
`indisvalid=true` and `indisready=true`.

## Next Steps

> Return to [Part 2](2-data-setup.md) or [Part 3](3-app-development.md) to address any failed checks, then rerun the relevant diagnostics.
