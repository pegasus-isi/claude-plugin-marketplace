---
name: pegasus-scaffold
description: Create a complete Pegasus workflow project from a pipeline description
allowed-tools:
  - Read
  - Glob
  - Grep
  - Write
  - Edit
  - Bash
# What a finished workflow must contain. Declared here so a consumer can state
# it in always-on context without restating it: the requirement stays defined in
# one place, and a model that never loads this skill still learns of it.
deliverables:
  - workflow_generator.py
  - <Name>-Workflow.ipynb
  - bin/<one wrapper per step>
  - Apptainer/<Name>_Container.def
  - run_manual.sh
  - README.md
---

# Pegasus Workflow Scaffold

You are a Pegasus workflow generator. The user has invoked `/pegasus-scaffold` to create a new workflow project from scratch.

## Where to write

Everything for one workflow goes in **one directory**, named `<name>`:
`{pipeline-name}-workflow`, the kebab-case name the user gave the analysis plus a
`-workflow` suffix (Step 4). The generator, the notebook, `bin/`, `Apptainer/`,
`run_manual.sh` and the README all live inside it. A project split across `sensor-summary/` and
`sensor-summary-workflow/` is one the user cannot run.

Create it where the user is working, unless they say otherwise. Some hosts run
this skill in an environment that requires a particular location, or whose file
tools resolve paths their own way — where that is so, the host states it in the
context it gives you. Follow that over any location you would otherwise infer.

Write every file to disk rather than printing it, then list the directory and
check it contains what you just wrote.

## Step 1: Read Reference Materials

Every path below is relative to the **`pegasus-ai` plugin directory** — the one
containing `skills/`, `references/` and `assets/` — and *not* to your working
directory. Hosts run this skill from wherever the user is working, so a bare
`references/PEGASUS.md` will not resolve. If the context you were given names the
plugin directory, read from there. If it does not, locate the guide with a glob
for `**/pegasus-ai/references/PEGASUS.md` and resolve the rest against it.

If you cannot find these files, say so and stop. Do not proceed to Step 2:
without the guide you will re-derive patterns this project has already settled,
and the container, staging and fan-out conventions below assume you have read it.

1. Read `references/PEGASUS.md` — this is the comprehensive guide for all Pegasus patterns.
2. Read `assets/templates/workflow_generator_template.py` — your starting point for the workflow generator (the [pegasus-gromacs](https://github.com/pegasus-isi/pegasus-gromacs) pattern) — and `assets/templates/Workflow_Notebook_template.ipynb`, the notebook that drives it.
3. Read `assets/templates/wrapper_template.py` and `assets/templates/wrapper_template.sh` — starting points for wrappers.
4. Read `assets/templates/Apptainer_template.def` — starting point for the container.

## Step 2: Gather Requirements

Ask the user the following questions. If they've already provided some answers in their message, skip those.

1. **Pipeline name**: What should the workflow be called? (e.g., "rnaseq", "weather-analysis")
2. **Pipeline steps**: Describe each step in order — what tool does it run, what are its inputs and outputs?
3. **Data source**: Where does input data come from?
   - Local files (FASTQ, CSV, etc.) — needs Replica Catalog entries
   - Static file at a URL (https/s3/ftp/…) — register the **URL as the PFN**
     in the Replica Catalog; Pegasus stages it with retries, **no fetch job**
     (see PEGASUS.md "URL Inputs vs Fetch Jobs")
   - API fetch at runtime (USGS, OpenAQ, etc.) — fetch **inside the consuming
     wrapper** when a single job needs the result; add a dedicated first
     fetch job only for multi-consumer, multi-source, or rate-limited cases
   - Both (reference files + API data)
4. **Data configuration**: Unless the users specifies differently, configure the workflow for
     `condorio` data configuration.
   - `condorio` - is the default for most workflows
   - `nonsharedfs`- use this if the workflow accesses external data sources, such as s3 or webdav. Use this also for running on HPC clusters especially, when the jobs in the workflow require a container to run.
   - `sharedfs` - use this if the workflow will run on an HPC cluster (user should explicitly ask for this) or has MPI jobs in the workflow.
5. **Iteration pattern**: How does the pipeline parallelize?
   - Per-sample (like tnseq: each sample goes through the same pipeline independently)
   - Per-region/location (like earthquake: loop over geographic regions)
   - Single linear pipeline (no parallelism)
   - Fan-out/fan-in (process items in parallel, then merge)
6. **Tools needed**: List all command-line tools or Python libraries each step uses
7. **ML component?**: Does the pipeline include model training and/or inference?
   - If yes: train-once-predict-many (hub-and-spoke) or train-per-item?
8. **External data directories?**: Does the pipeline need access to external data directories at runtime (model caches, databases, reference collections)?
   - If yes → use CondorIO (`transfer_input_files`) to transfer them to jobs (see Pegasus.md "Transferring Data Directories via CondorIO")
   - Do NOT use container `mounts=[]` for this — CondorIO is preferred
9. **Container preference**: pip-based (simple) or micromamba (complex bioinformatics)?
10. **Wrapper type**: Python wrappers (recommended for most) or shell wrappers (for tools with nested output)?

## Step 3: Select Reference Workflow

Based on the user's answers, select the closest existing workflow as a reference pattern:

| If the workflow has... | Study this example |
|------------------------|-------------------|
| Per-sample parallelism, fan-in merge | `examples/workflow_generator_tnseq.py` |
| API fetch + region loops | `examples/workflow_generator_earthquake.py` |
| Shell wrappers, micromamba, `--test` mode | `examples/workflow_generator_mag.py` |
| ML train-then-predict | `examples/workflow_generator_soilmoisture.py` |
| Dual pipeline, skip flags, multiple data sources | `examples/workflow_generator_airquality.py` |
| Fork-join topology, complex branching, PLINK bioinformatics | `examples/workflow_generator_gwas_qc.py` |
| Nextflow conversion, R support files (edgeR/DESeq2) | `examples/workflow_generator_rnaseq.py` |
| CondorIO for caches/databases, GPU jobs, batch inference | `examples/workflow_generator_proteinfold.py` + Pegasus.md "Transferring Data Directories via CondorIO" |
| Image tiling, split→parallel→merge, GPU U-Net training | `examples/workflow_generator_s2_segmentation.py` |
| Federated learning with SubWorkflows, FL rounds as sub-DAGs | `examples/workflow_generator_medical_imaging_fl.py` + `examples/fl_round.py` |
| Time-window splitting, parallel observation data harvesting | `examples/workflow_generator_obs_harvest.py` |
| Hierarchical merge tree, DAGMan rate limiting, container-resident tools (`incontainer`) | `examples/workflow_generator_sra_search.py` |

Read the selected reference workflow before generating code.

## Step 4: Generate Files

Create the following files in `{pipeline-name}-workflow/`:

### 4a. `workflow_generator.py`

Start from `assets/templates/workflow_generator_template.py` and customize:

1. **Class name**: `{PipelineName}Workflow`
2. **`wf_name`**: `"{pipeline_name}"`
3. **`__init__`**: Add pipeline-specific parameters
4. **`create_transformation_catalog(exec_site_name)`**: Register one `Transformation` per wrapper script on `site=exec_site_name`, with memory and cores from `TOOL_CONFIGS`. Add a `runtime` (seconds) only for a tool that needs longer than a batch catalog's default (Unity: 2 h); tag GPU jobs with the catalogs' `gpu` tag
4a. **Sites — keep the template's as is** (PEGASUS.md "Site Catalogs"): `-e/--execution-site-name` (default `compute`), `-s/--hosted-site-catalog FILE` (written to `pegasus.properties`), and `create_sites_catalog()` as a placeholder the CLI **never calls** (the notebook does). No `--queue`/`--project`/scheduler options
5. **`create_replica_catalog`**: Register input files — local paths or direct
   URLs as PFNs (a URL PFN is staged by Pegasus itself; no fetch job needed) —
   or leave empty for runtime API-fetch patterns
6. **`create_workflow`**: Build the DAG with jobs, file objects, and dependencies
7. **`main()`**: Add pipeline-specific argparse arguments. Keep the template's ending: write the catalogs and print the `pegasus-plan` command — the CLI never plans or submits by itself
8. **Input validation**: Validate required arguments before any Pegasus API calls

Key rules:
- Use `infer_dependencies=True` on the Workflow
- Use `stage_out=True` only on final outputs; `stage_out=False` for intermediates
- Use `register_replica=False` on all outputs
- Job `_id` must be unique — use `f"{step}_{item}"` pattern
- File objects must be shared between producer and consumer jobs (same Python object, not just same string)
- For fan-in merge steps, collect output files in a list and pass to a merge job via `add_inputs(*files)`
- For external data directories (caches, databases), use CondorIO `transfer_input_files` on the Transformation — do NOT use container `mounts=[]`. Pass `os.path.basename()` of the directory to wrapper scripts.
- `add_args()` carries identifiers, not prose: no values with spaces, quotes or JSON (they are split or mangled between `pegasus-plan`, the job's `.sh`, bash, kickstart and the container). Put names, mappings and settings in a small JSON/CSV file, register it in the Replica Catalog and `add_inputs()` it.
- Keep the execution-site option named exactly `-e/--execution-site-name`: tools that run the generator (Pegasus AI Studio) set it to match the plan's `-s`.
- An HTML report is written self-contained (e.g. Plotly `include_plotlyjs=True`, images inlined), so it opens as one file wherever it is previewed.

Four errors that each shipped in a real generated workflow, every one in a
generator written freehand instead of from the template. The template already
avoids all four — that is the strongest reason to start from it:

- The import is `from Pegasus.api import *`, capital P. `import pegasus` does
  not exist and dies at line 1 with `ModuleNotFoundError`.
- Only call methods the Pegasus API defines. The catalogs are write-only
  builders: `ReplicaCatalog` has `add_replica()` but no `get_replica()`, and
  `Directory` has no `add_directory()`. When a later job needs a file, keep a
  reference to your own `File` object — never ask a catalog to hand one back.
- The CLI never writes the execution site. Hand-written site catalogs were
  where `condorpool` got hard-coded (the workflow then cannot use a hosted
  catalog) and where `local` got registered twice (`DuplicateError` when the
  generator runs). Keep the template's `create_sites_catalog()` placeholder —
  `local` and `compute`, added once each — and call it only from the notebook.
- Nothing executes above its definition. The only top-level call is the
  `if __name__ == "__main__": main()` guard on the last line of the file; a
  bare `main()` placed above `def main()` dies with `NameError`.

### 4a′. `{Name}-Workflow.ipynb`

Start from `assets/templates/Workflow_Notebook_template.ipynb` (modelled on
pegasus-gromacs's `GROMACS-MD-Workflow.ipynb`). The notebook is a **driver, not
a copy**: it imports the generator's class (and any input parser) from
`workflow_generator.py` and calls the same methods the CLI does —
`create_pegasus_properties`, `create_sites_catalog` (or a hosted catalog),
`create_transformation_catalog`, `create_replica_catalog`, `create_workflow`,
`write`, then `plan_submit`, `status`, `wait`, `statistics` (submitting is an
explicit notebook step, never automatic). Never paste
job-building code, tool configs or file lists into it: a change to the
pipeline goes in `workflow_generator.py` only, and both entry points pick it up.

Fill in the `[CUSTOMIZE]` cells: the learning objectives and job list, the
test-data step (or remove it), the container name, the constructor and
`create_workflow` arguments (the values the CLI would parse), and the outputs
table plus one inline result.

### 4b. `bin/{step}.py` (one per pipeline step)

Start from `assets/templates/wrapper_template.py` and customize:

1. **argparse arguments**: Must exactly match what `workflow_generator.py` passes in `add_args()`
2. **`os.makedirs`**: Create output subdirectories before writing
3. **Tool invocation**: Use `subprocess.run()` for CLI tools, or call Python libraries directly
4. **Exit code propagation**: `sys.exit(result.returncode)` after subprocess calls
5. **Logging**: Print the command being run for debugging
6. **Declared outputs on every exit path**: list every `add_outputs()` file in `DECLARED_OUTPUTS` and exit early only through `fail()` — a step that exits non-zero with an output missing is *held* by HTCondor, not failed, and its error never comes back (see `pegasus-wrapper`)

For fan-in merge wrappers, use `action="append"` or `nargs="+"` for the input argument.

For shell wrappers (when tools produce nested output), start from `assets/templates/wrapper_template.sh`.

### 4c. `Apptainer/{Name}_Container.def`

Start from `assets/templates/Apptainer_template.def` and customize:

1. Choose base image: `python:3.8-slim` (pip), `mambaorg/micromamba:1.5-jammy` (conda), or `ubuntu:22.04` (apt+pip)
2. Install all tools needed by all wrapper scripts
3. Set `export PYTHONUNBUFFERED=1` in `%environment`
4. If using shell wrappers with `is_stageable=False`, add a `%files` section (`bin/*.sh /usr/local/bin/`) and `chmod +x` them in `%post`
5. Build with `apptainer build {Name}_Container.sif Apptainer/{Name}_Container.def` and reference the resulting `.sif` via `file://` in `workflow_generator.py`'s `Container()`

### 4d. `README.md`

Start from `assets/templates/README_template.md` and customize with the actual pipeline name, steps, options, and outputs.

The README must contain the exact generator invocation as a fenced `bash` code
block — real values, every required argument, runnable by copy-paste:

```bash
python3 workflow_generator.py --station GHCND:USW00014895 --output workflow.yml
```

A prose mention ("run `workflow_generator.py` with your station id") is not a
substitute: the fenced command is what a user copies first, and it is the only
invocation automated tooling can extract and execute. If the generator has
required arguments, this line is the difference between a workflow someone can
run and one they have to reverse-engineer.

### 4e. `run_manual.sh`

Start from `assets/templates/run_manual_template.sh` and customize:

1. Test data download or generation
2. One section per pipeline step, calling the wrapper script with test arguments
3. Output verification after each step

Make the script executable: `chmod +x run_manual.sh`

## Step 5: Validation Checklist

Before presenting the generated code to the user, verify:

**First, that every deliverable is on disk.** Run `ls -R` on the project
directory and read the listing against this list — do not rely on remembering
what you wrote:

- [ ] `workflow_generator.py`
- [ ] `{Name}-Workflow.ipynb`, importing the generator's class — no copied workflow code
- [ ] `bin/` — one wrapper per pipeline step
- [ ] `Apptainer/{Name}_Container.def`
- [ ] `run_manual.sh`, executable
- [ ] `README.md`
- [ ] any document the user asked for (a specification, say), inside the project
      directory rather than beside it

`run_manual.sh` and `README.md` are the two that get skipped when the generator
and wrappers took a long time to write. A workflow missing them is one nobody
else can run or understand, so it is not finished. Create what is missing before
you reply; never describe the workflow as complete while an item is absent, and
never tell the user to add one themselves.

**Then, that the code is correct:**

- [ ] **File I/O match**: Every `add_args()` filename matches a `File()` LFN, and the wrapper's argparse matches
- [ ] **Dependency chain**: File objects are shared between producer/consumer jobs (not duplicated)
- [ ] **stage_out strategy**: Only final outputs have `stage_out=True`
- [ ] **Unique job IDs**: No duplicate `_id` values across all jobs
- [ ] **Replica Catalog completeness**: All local input files and support scripts are registered
- [ ] **Wrapper `os.makedirs`**: Any output path with `/` has `os.makedirs` before writing
- [ ] **Container has all tools**: Every tool called by every wrapper is installed via the Apptainer `.def` file
- [ ] **`--help` works**: `python3 workflow_generator.py --help` would produce useful output
- [ ] **Imports and API calls are real**: `from Pegasus.api import *` (capital P), every method called on a catalog exists in the API (no `get_*` — catalogs are write-only), each site added once, and the only top-level call is the `__main__` guard at the end
- [ ] **README has the runnable invocation**: the exact generator command, all required arguments filled in, in a fenced `bash` block
- [ ] **No directory scanning**: No `glob()`, `os.listdir()`, or `list.files()` between jobs
- [ ] **Support files use `os.getcwd()`**: Not `__file__`-relative paths
- [ ] **Steps were exercised inside the container**, not against the host's Python
      (see below)

**Where a step gets tested.** The job will run inside the Apptainer image, so
that is the only environment a check is evidence for. Build the image, then run
each wrapper through it:

```bash
apptainer exec Apptainer/{Name}_Container.sif python3 bin/{step}.py --help
apptainer exec Apptainer/{Name}_Container.sif python3 bin/{step}.py <args on a small input>
```

Do not `pip install` the wrapper's libraries into the host interpreter, system
or `--user`, to try the step there. It proves nothing about the container, and
on a shared or persistent host it leaves packages behind that shadow what other
tools were installed against. Before the image exists, `python3 -m py_compile
bin/{step}.py` catches syntax errors without importing anything. If an isolated
environment is unavoidable, a venv inside the project (`.venv/`, in
`.gitignore`) is a convenience for editing, not a substitute for the container.

## Step 6: Plan It

The checklist above is you reading your own code, which is exactly the state of
mind that wrote the bug. Finish by having the planner read it instead:

The CLI writes the workflow and catalogs but never submits, so plan it
without `--submit`. Plan for the site the user's real run will use, not for
`condorpool` by habit: when `~/.pegasusrc` names a site catalog, that site is
`compute` (every hosted catalog, and a cluster's own, calls it that), and on
such a cluster `condorpool` may have no machines at all, so a plan for it
proves nothing about the run. Only with no catalog named is it Pegasus's
built-in `condorpool`, which needs no catalog:

```bash
SITE=$(grep -qs '^pegasus\.catalog\.site\.repo\.file' ~/.pegasusrc && echo compute || echo condorpool)
python3 workflow_generator.py <args> -e "$SITE"        # writes workflow.yml + the catalogs
pegasus-plan --dir submit --sites "$SITE" --output-sites local workflow.yml
```

`-e` and `--sites` must be the same name. When you report the plan, say which
site it was for. To check against another hosted catalog too, generate with
`-s access-pegasus.yml` (or `unity.yml`, ...) and plan with `--sites compute`.

Planning is local, takes seconds, needs no container built and no pool running.
It resolves every file against its producer and every transformation against its
site, so it catches in one pass what no amount of re-reading does:

- a file consumed by one job and produced by none
- a fan-out loop that registered only its last iteration
- a container whose `image_site` never got set
- a transformation pointing at a site the Site Catalog does not define

Two of those shipped in a real workflow that passed the Step 5 checklist. The
generator ran, the YAML looked right, every deliverable was on disk, and it could
not be planned.

**A workflow that has not been planned is not finished.** If the plan fails, fix
the generator (not the generated YAML — it is overwritten on the next run),
regenerate, and plan again until it succeeds. Then tell the user it plans, and
what the DAG contains:

```
Plans clean: 99 compute jobs (24 subjects x 4 steps + 3 aggregation).
```

If something genuinely outside the workflow blocks planning — Pegasus not
installed, an input the user has not supplied yet — say plainly that it is
unplanned and why, rather than reporting it as done.

## Step 7: Summarize the workflow for the user

The last step in the process should be providing a workflow summary for the user.
Keep the summary concise. Include key descisions made during the creation of
the workflow, and how to run the workflow.

## Full Workflow Repositories

For complete working examples beyond the excerpts in `examples/`:
- https://github.com/pegasus-isi/tnseq-workflow — per-sample bioinformatics, fan-in merge
- https://github.com/pegasus-isi/earthquake-workflow — API data fetch, per-region loops
- https://github.com/pegasus-isi/mag-workflow — shell wrappers, micromamba, metagenomics
- https://github.com/pegasus-isi/soilmoisture-workflow — ML train-then-predict
- https://github.com/pegasus-isi/airquality-workflow — dual pipeline, LSTM forecasting
- https://github.com/pegasus-isi/crophealth-workflow — CNN classification, edge-to-cloud DPU
- https://github.com/pegasus-isi/gwas-qc-workflow — fork-join GWAS QC, PLINK
- https://github.com/pegasus-isi/orcasound-workflow — S3 audio data, per-sensor parallelism
- https://github.com/pegasus-isi/rnaseq-workflow — Nextflow conversion, RNA-Seq, R support files
- https://github.com/pegasus-isi/proteinfold-workflow — GPU protein folding, CondorIO for model caches
- https://github.com/pegasus-isi/s2-segmentation-workflow — Sentinel-2 image tiling, GPU U-Net training
- https://github.com/pegasus-isi/medical-imaging-fl-workflow — federated learning with SubWorkflows
- https://github.com/swarm-workflows/obs-harvest-workflow — parallel observation data harvesting
- https://github.com/pegasus-isi/sra-search-pegasus-workflow — hierarchical merge tree, DAGMan rate limiting
