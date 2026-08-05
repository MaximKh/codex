# Граф Codex (graphify)

Знаниевый граф репозитория, построенный [graphify](https://github.com/safishamsi/graphify).
Код проекта не меняется — эта ветка только дополняет его результатами графа.

## Что здесь лежит

- `graph.html` — интерактивный граф, открыть в браузере
- `GRAPH_REPORT.md` — отчёт: God Nodes, кластеры, выводы
- `graph.json.gz` — сырые данные графа (141 MB сжаты до ~6 MB, чтобы пройти лимит GitHub 100 MB)
- `manifest.json`, `cost.json`, `.graphify_chunks.json`, `.graphify_labels.json` — служебные данные

## Как подхватить на другом ПК

```bash
git clone https://github.com/MaximKh/codex.git
git checkout graph
gunzip -k graphify-out/graph.json.gz
```

После этого графу можно задавать вопросы:

```bash
graphify query "Как устроен запуск агента?"
```

## Как обновить граф

```bash
graphify . --update                    # инкрементальное перестроение
gzip -kf graphify-out/graph.json       # пересобрать graph.json.gz
git add graphify-out
git commit -m "Update knowledge graph"
git push origin graph
```

## Что не попадает в git

- `graph.json` (141 MB) — не проходит лимит GitHub 100 MB, хранится только как `graph.json.gz`
- `cache/` — регенерируется при `--update`, привязана к машине
- `.graphify_python`, `.graphify_root` — абсолютные пути этой машины
