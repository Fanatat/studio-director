<p align="right"><a href="README.md">Русский</a></p>

# Studio automation examples

Three importable n8n workflows show the approach on synthetic data.

| Workflow | Input | Result |
| --- | --- | --- |
| [Weekly report](workflows/weekly-report.json) | Session counts for two example games | 205 starts, 114 completions, 56% and a summary |
| [Error triage](workflows/error-triage.json) | A sample event stream | Two error groups with repeat timeouts counted together |
| [Handbook search](workflows/handbook-search.json) | Three sample excerpts and a fixed query vector | A release checklist excerpt and its source |

The first two workflows check the results inside n8n. The third indexes excerpts in Qdrant, runs the query and verifies the returned source. The vectors are set by hand for reproducibility. This demonstrates retrieval for RAG without a model key.

Run from the `examples` directory with Docker Compose.

```sh
docker compose up -d qdrant
docker compose run --rm n8n import:workflow --separate --input=/demo
docker compose run --rm n8n execute --id=studioDemoReport
docker compose run --rm n8n execute --id=studioDemoErrors
docker compose run --rm n8n execute --id=studioDemoSearch
docker compose down
```

The containers communicate over an internal network and publish no ports. You can run the search again. The collection is kept and sample points are updated under their original IDs.
