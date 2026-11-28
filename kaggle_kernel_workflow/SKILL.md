# Kaggle Kernel Workflow

## Reuse one kernel per task

- Push a new version onto the same kernel for the same task, and pass `--id` with the existing kernel id so the push updates it instead of creating a new kernel.

- Create a new kernel only when the purpose of the script genuinely changes, because a new kernel loses the version history that ties runs to one task.

- Read the returned ref after every push and use that ref for status and output calls, because the slug comes from the title and can differ from the slug you sent.

## Archive outputs before a new version

- Download and store the previous version outputs in a durable home before you push a new version, because the kernel output call returns only the newest version outputs.

- Treat a model file as lost once a new version lands, unless you already copied it to Hugging Face or another durable store, and confirm the copy byte for byte before you push.

- Record the kernel version, the output file names and their sizes in the run record, so a later reader can tell which version produced which file.

## Verify the GPU before a long run

- Start with a short smoke run with `--gpu` that prints the device and the compute library version, and read its log before you launch the full job.

- Check that the log shows a GPU in use and that the run is not silently falling back to CPU, because a CPU fallback can burn tens of minutes before anyone notices.

- Stop a run that shows zero GPU use, fix the build or the flags, and rerun the smoke test instead of letting the long job grind on.

## Check the config and the flags first

- Audit the script config against the model files before you push, and confirm token counts, file names and paths match, because a mismatch can waste a whole queued run.

- Pass `--internet` when the kernel needs to download packages or data, because the helper leaves internet off by default and a kernel without it fails DNS inside the run.

- Prefer the official prebuilt tool binary over building from source inside the kernel, and test the prebuilt binary with no arguments first, because a no argument call can exit nonzero even when the binary works.

- Save a compiled tool and the original model files as a dataset or model store after a successful build, so the next version reuses them instead of rebuilding.

## Available connectors

- [Kaggle](~/workspace/custom-connectors/custom.kaggle/CONNECTOR.md) for pushing kernels, checking status and fetching outputs.

- [Huggingface](~/workspace/custom-connectors/custom.huggingface/CONNECTOR.md) for archiving model outputs in a durable store.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Split a GPU job across both available T4 devices when the work divides cleanly, because two devices shorten the wall time and the weekly GPU quota.

- Keep the weekly GPU quota in mind and use a CPU kernel for work that does not need a GPU, because GPU hours are limited and a CPU run leaves them for heavier jobs.
