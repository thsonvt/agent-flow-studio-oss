# Supabase agent tracing · Builder Day Singapore

This is the after-7 p.m. contribution for 10 December 2026 (Singapore time). The Python workflow explorer, support agents, and order lookup tool already existed. The event work added a Supabase run and span store, SDK streaming, a live run picker, a demo and tests. The public landing page is a recorded illustration. Font files are third-party assets and include their licenses.

## What to review

- `agent_flow_studio/supabase_store.py` contains the Supabase Data API reader and writer. The schema and row-level security settings are in `supabase/migrations/`.
- `integration/` contains the edits to the existing SDK recorder, Studio server and interface, demo, and tests. Each file is a standard `ed` change script against the original baseline. It contains added or replacement text and line numbers for edits or deletions.
- `tests/` contains the new tests. The store tests can run from the submission directory with `python3 -m unittest discover -s tests -p test_supabase_store.py`. The SDK and Studio integration tests require the baseline.
- The hosted demonstration recorded 11 spans including three model calls and one `lookup_order` call. Both the database and Studio returned the same trace ID, `trace_d9b096d22d504e37bd7ca6b5dcfc1088`.

## Run the submission check

In a GitHub Actions job on an Ubuntu runner, add `- uses: thsonvt/agent-flow-studio-oss@main` under `steps`. The [composite action](action.yml) tests the Supabase store with simulated Data API responses. It requires only Python 3 and runs without credentials.

## Provenance and reproduction

The [baseline](https://github.com/thsonvt/agent-flow-studio/tree/08e3bc093da661f063ffd084ea0f011693c8d96a) was published on 6 December. The [Supabase implementation](https://github.com/thsonvt/agent-flow-studio/commit/94874278d5bb14b46e4f64e419936b7b47b31737) was committed at 20:27 SGT on 10 December. The 20:35 OSS import also collected earlier work. This submission excludes those older framework and HubSpot features. Original commit dates remain in the source repository.

To reproduce the integrated demo, use Git, Python and POSIX ed in a separate directory.

```sh
submission_dir="$(pwd)"
git clone https://github.com/thsonvt/agent-flow-studio.git studio-demo
cd studio-demo
git switch --detach 08e3bc093da661f063ffd084ea0f011693c8d96a
cp "$submission_dir/agent_flow_studio/supabase_store.py" agent_flow_studio/
cp -R "$submission_dir/supabase" .
cp "$submission_dir"/tests/*.py tests/
find "$submission_dir/integration" -type f -name '*.ed' | while IFS= read -r script; do
    target=${script#"$submission_dir/integration/"}
    { cat "$script"; echo w; } | ed -s "${target%.ed}" || exit 1
done
```

### Trace a live agent with Supabase

Use the Supabase migration once in your own project. Set `SUPABASE_URL` and `SUPABASE_SECRET_KEY` in both terminal sessions. Install `openai-agents==0.26.2` in a virtual environment. Start `python -m agent_flow_studio examples/support --supabase` and run `python -m examples.trace_demo --supabase --scripted` in the second terminal. For live inference with an installed Ollama tool-calling model, replace `--scripted` with `--ollama MODEL`.
