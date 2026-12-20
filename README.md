# ENSO Walker Circulation Project!

Hi! This repo is set up to help you get started with some of the important packages for meteorology/atmos sci research as a whole (and uses some of Unidata's own stuff too!). The objective of this project is to **diagnose the Walker circulation induced by SST differences in the equatorial Pacific Ocean, and find the differences in the circulations in El Nino and La Nina events.** Once you're set up, you'll do most of your work in [tutorial.ipynb](tutorial.ipynb).

Ok, let's get started!

# Setting up your codebase

If you are reading this from GitHub, you will want to first get this onto your computer.

## 1. Install Git and VS Code

Firstly, if you don't have git yet, download it [here](https://gitforwindows.org/) (on MacOS/Linux you may already have it, or you can grab it from [git-scm.com](https://git-scm.com/downloads)). If you haven't installed VS Code yet, grab it [here](https://code.visualstudio.com/) — you should pretty much always use VS Code.

## 2. Clone this repo

Next, you will want to clone this whole repo into whatever folder you want to keep it in on your computer. Open a terminal (or Command Prompt / PowerShell on Windows), navigate to the folder where you want this to live (for example, `cd Documents`), and run:

```bash
git clone https://github.com/lj-dunphy/enso-circulation.git
```

*(You can also grab this link anytime from the green `<> Code` button at the top of the GitHub page.)*

Git is a very commonly used tool when coding, especially in collaborative spaces. There is much more to git than just cloning repos (short for repositories if you're new to the stream, just using slang), and you should probably learn it at some point (at least the concepts of version control, git's main function) as it will be very useful down the line and could be helpful to list as something you know for any applications.

Anyway, enough about that, let's get the rest of this codebase set up.

## 3. Open the folder and install VS Code extensions

Open VS Code, click `File` -> `Open Folder...`, and select the `enso-circulation` folder you just cloned (this makes sure VS Code and its terminal start in the right place).

Since this uses Python notebooks, you'll want to install the **Jupyter** extension in VS Code. You can search for it on the left sidebar on the icon that looks like 4 squares with one tilted. You should also install the **Python** extension (or the **Python Extension Pack**) if you haven't yet.

## 4. Set up the virtual environment with `uv`

Open a terminal inside VS Code (`Terminal` -> `New Terminal`, or press `` Ctrl+` ``). You can double-check you're in the right folder by making sure the prompt ends in `enso-circulation`.

You will notice a couple files in the folder other than just `tutorial.ipynb`. The most important ones for setup are `pyproject.toml` and `uv.lock`. These tell `uv` very specifically what to install in order to create the "virtual environment" (or `venv`) where all the packages/libraries you install will live.

It should be pretty easy to make the `venv` here because of the `uv.lock` file. Just run:

```bash
uv sync
```

and it should work! (The first time might take a minute while it downloads Python 3.14 and the packages.)

If it doesn't work, make sure you have `uv` installed by running the command:

```bash
uv --version
```

If you don't have it installed, reference the email I sent you (or check out the [official `uv` install guide](https://docs.astral.sh/uv/getting-started/installation/)). If you do have it installed and `uv sync` still doesn't work, reach out to me because idk why that would be happening.

## 5. Activate your virtual environment

Next, you need to activate the `venv` that you just created. Note that this command is different on Windows compared to MacOS or Linux, so pick the one that matches your computer:

- **Windows (PowerShell or Command Prompt):**
  ```powershell
  .venv\Scripts\activate
  ```
- **MacOS / Linux:**
  ```bash
  source .venv/bin/activate
  ```

You should see `(enso-circulation)` show up at the start of your terminal prompt once it's active.

> **Windows tip:** If PowerShell gives you a red error about "running scripts is disabled on this system", you can either switch your VS Code terminal to `Command Prompt` (click the little dropdown arrow next to the `+` in the terminal panel), or run `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser` once and try again.

## 6. Select your kernel in VS Code

Finally, open `tutorial.ipynb` in VS Code. At the top right of the notebook, it may ask you to `Select Kernel` or already have a Python version like `Python 3.14`. Either way, click on it, select `Python Environments`, then select the one called `enso-circulation` located at `.venv\Scripts\python.exe` (or `.venv/bin/python` on MacOS/Linux).

Run the first couple cells (including the `import` cell) to make sure everything loads without errors — if it runs fine, your `uv` venv works! You should now be all good to go!

# What's in this folder?

- `tutorial.ipynb` — The main walkthrough notebook with instructions, example code, and the project report details.
- `pyproject.toml` — Lists the project's Python version (`>=3.14`) and required packages (`xarray`, `cartopy`, `metpy`, `matplotlib`, `siphon`, etc.).
- `uv.lock` — Locks exact package versions so everyone gets the same setup when running `uv sync`.
- `.python-version` — Tells `uv` which Python version to use (`3.14`).
- `main.py` — A default starter script created by `uv` (you can ignore it for now, or use `.py` files later if you prefer that format over notebooks).

Happy coding :)
