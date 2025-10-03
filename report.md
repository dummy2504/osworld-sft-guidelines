# OSWorld-SFT Training Guide – Summary

## Part 1 – Local Installation

- **Repository clone**: Start by cloning the OSWorld‑SFT repository and changing into its directory: `git clone https://github.com/asad-a1-tr/OSWorld-SFT.git`.
- **Python version**: OSWorld‑SFT requires Python 3.10.  The system may still point to an older version (e.g., 3.9) so check with `python3 --version`.  On macOS the guide recommends installing Python 3.10 via Homebrew and linking it.
- **Virtual environment**: Use [uv](https://uv-toolchain.readthedocs.io/en/latest/) to create a reproducible virtual environment: `uv venv .venv --python=python3.10` then `source .venv/bin/activate`.
- **Dependency fixes**:
  - The `borb==3.0.2` wheel on PyPI is corrupted.  Instead install directly from GitHub: `git+https://github.com/jorisschellekens/borb.git@master`【281979601691683†L54-L65】.
  - The maintainers cleaned up `requirements.txt` to loosen strict pins and add missing dependencies (e.g., `numpy>=1.26.0`, `Pillow>=10.0.0`, `gymnasium>=0.29.0`, `requests>=2.31.0`, `torch>=2.2,<2.6`, `transformers>=4.38.0`)【281979601691683†L68-L77】.
- **Installing dependencies**: From the repository root run `uv pip install -r requirements.txt`.  This installs all standard dependencies, a compatible PyTorch wheel and Playwright (auto‑installed via `setup.py`).
- **Verification**: Verify the installation with `python -c "import desktop_env; print('OSWorld‑SFT ready ✅')"`【281979601691683†L99-L106】.

## Part 2 – VMware Setup

- **Why VMware?** OSWorld tasks run inside an isolated virtual desktop environment (Ubuntu desktop with applications like Word, Excel, Notepad and a browser).  VMware is used to ensure reproducibility【281979601691683†L120-L130】.
- **Install VMware on macOS**:
  1. Sign up for a Broadcom account (VMware is now distributed by Broadcom).
  2. Download VMware Fusion 13.6.2 (direct link provided in the guide)【281979601691683†L133-L150】.
  3. Install by opening the `.dmg` and dragging VMware Fusion into Applications.  Grant permissions in System Preferences.
  4. Verify that VMware Fusion launches and shows the “Create a New Virtual Machine” screen【281979601691683†L161-L165】.
- **Install VMware on Windows**:
  1. Download VMware Workstation 17.6.3.
  2. Run the installer and follow on‑screen instructions; reboot if prompted【281979601691683†L167-L177】.
  3. Start VMware once to accept the EULA and allow modules to download【281979601691683†L187-L194】.
- **Download the VM image**: After cloning the repo and installing requirements, run `python Turing_tooling/run_manual.py --provider_name vmware` to download a ≈12 GB ISO and start the VM【281979601691683†L204-L211】.

## Part 3 – Using Hugging Face for File Hosting

- **Rationale**: Google Drive links used in earlier versions of OSWorld can hit download limits.  The guide recommends hosting files on Hugging Face Datasets (or ModelScope) for stable, versioned access【281979601691683†L223-L235】.
- **Account & dataset**:
  1. Sign up for a Hugging Face account.
  2. Create a new dataset repository (e.g., `osworld_tasks_files`), choose public visibility and leave the default license【281979601691683†L256-L270】.
- **Uploading files**:
  - **Web UI**: Navigate to your dataset repo → *Files and Versions* → *Add file* → *Upload from computer* and commit the changes【281979601691683†L274-L284】.
  - **Git LFS (recommended for many files)**: Install `git-lfs`, clone the dataset repo, copy your files into it, run `git add`, `git commit -m "Add initial task files"`, and `git push`【281979601691683†L286-L306】.
- **Download links**: Each file can be referenced via `/resolve/main/filename`.  Example: `https://huggingface.co/datasets/<user>/<repo>/resolve/main/budget.xlsx`【281979601691683†L308-L325】.  Use these links in your task configuration.
- **Best practices**: Keep initial and golden files together; use clear filenames like `taskname_init.xlsx` and `taskname_golden.xlsx`【281979601691683†L331-L341】.

## Part 4 – Selecting a Domain and Writing Instructions

- **Choose a domain**: Pick a predefined domain and prompt from the provided sheet (e.g., libreoffice_calc, libreoffice_writer, vs_code).  Write your name next to your chosen prompt in the sheet【281979601691683†L360-L366】.
- **Instruction guidelines**:
  - Write a clear, human‑readable task instruction that matches the environment state; avoid ambiguity【281979601691683†L367-L398】.
  - The instruction should not tell the user to open a file if your config already opens it.  Instead, describe the next step (e.g., “Save the opened file as ‘jsonformatter.json’ on the Desktop”)【281979601691683†L370-L395】.
  - Ensure the instruction aligns with the actions performed by the agent; mismatches lead to evaluation failures.

## Part 5 – Task Configuration and JSON Structure

Tasks are defined in JSON files under `evaluation_examples/examples/<domain>/`.  Key fields include【281979601691683†L2663-L2704】:

- `id`: Unique identifier (UUID).
- `snapshot`: VM snapshot to use (e.g., `os`, `chrome`, `libreoffice_calc`, `libreoffice_writer`).
- `instruction`: Human‑readable task description.
- `source`: Reference or URL describing the data source.
- `trajectory`: Path to store trajectories.
- `config`: A list of configuration steps executed before the task begins, such as:
  - `download`: Download files to specified paths【281979601691683†L2560-L2569】.
  - `open`: Open a file with an application (e.g., open a spreadsheet).
  - `launch`: Launch an application.
  - Other specialized actions (e.g., `chrome`, `run_code`).
- `related_apps`: List of applications used.
- `evaluator`: Defines how to verify task success (e.g., `check_include_exclude` which checks presence/absence of strings in output【281979601691683†L2692-L2701】).
- `proxy`: Indicates if a proxy is required (usually false).
- `tag`: Category of the task (e.g., “data‑visualization”, “document‑formatting”).
- `model_pass_rate`: Pass rate for the baseline model (placeholder values until measured).
- `annotator_hints`: Step‑by‑step hints to help annotators perform the task【281979601691683†L2698-L2701】.
- `knowledge_points` and `coverage`: Describe the skills covered and capability addressed by the task.

## Part 6 – Executing and Evaluating Tasks (Pass@16)

- **Run tasks**: Use the `run.py` script to run tasks 16 times using a model (e.g., Claude 4 Sonnet) and record pass/fail results.  Use flags like `--provider_name vmware`, `--action_space pyautogui`, `--task_file evaluation_examples/manual_task.json`, `--model claude-4-sonnet-20250514`, and `--result_dir run_N`【281979601691683†L2392-L2400】.
- **Calculate pass@16**: Divide the number of successful runs by 16.  If the pass rate is low, simplify the task; if it’s high, increase complexity【281979601691683†L2401-L2407】.

## Part 7 – Generating Golden Solutions and Annotator Trajectories

- **Golden solution**: Use `Turing_tooling/run_manual.py` with `--provider_name vmware` and `--task_file` to manually perform the task and record the optimal sequence of actions.  This produces an SFT trajectory (video, screenshots and a .ipynb notebook)【281979601691683†L2410-L2423】.
- **Annotator trajectories**: Generate at least three additional trajectories: two incorrect solutions and one alternative valid solution.  These are used to test the evaluator’s robustness【281979601691683†L2423-L2456】.

## Part 8 – Packaging and Submission

- **Organize results**: Create a directory named `<domain>-<short_task_name>` and place the task JSON (`<task_id>.json`) at the root.  Inside, include subfolders for the 16 model runs, the golden SFT trajectory, and annotator trajectories, each with their trajectories and logs【281979601691683†L1470-L1517】.
- **Evaluator checks**: Ensure your evaluator correctly accepts the golden and alternate valid trajectories and rejects the two invalid ones【281979601691683†L1526-L1542】.
- **Submission**: Upload the folder to the designated OSWorld shared drive and submit via the Turing labeling tool【281979601691683†L1545-L1563】.

## Additional Notes

- The guide provides detailed command‑line options for scripts (`--provider_name`, `--task_file`, `--observation_type`, `--domain`, `--headless`, `--result_dir`, etc.)【281979601691683†L2564-L2601】.
- Always reset the VM snapshot before each run and ensure the presence of `result.txt` and `runtime.log` in each trajectory folder【281979601691683†L1465-L1517】.
- Evaluators are modular; choose the correct evaluator for your task to avoid false negatives.  The document references an *Evaluator Functions Guide* for details on available evaluators and usage【281979601691683†L1604-L1617】.

This summary captures the core workflow described in the OSWorld‑SFT training guide, from local setup and VMware configuration through dataset hosting, task definition, execution, evaluation and final submission.
