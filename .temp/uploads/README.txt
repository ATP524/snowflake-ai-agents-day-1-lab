# Bootcamp Git Automation Workflow (`bclone`, `binit`, `gsave`, `gsync`)

A lightweight set of Zsh shell functions to streamline your bootcamp workflow:
1. Clone a starter repository (`upstream`).
2. Automatically create a new repository on your personal GitHub (`origin`) and push the baseline code.
3. Save/push your daily work and pull future instructor updates in one command.

---

## Prerequisites

1. **Git** installed on your machine.
2. **GitHub CLI (`gh`)** installed and authenticated:
   ```bash
   brew install gh
   gh auth login
   ```
   *(Follow the prompts: select **GitHub.com** → **HTTPS** → **Login with a web browser**.)*
3. **Auto-setup remote branches** so `gsave` automatically links and pushes newly created local branches (`git switch -c <branch>`) to your GitHub (`origin`):
   ```bash
   git config --global push.autoSetupRemote true
   ```
## Setup Instructions

### Step 1: Set Your Repositories Folder (Required for Both Workflows)

Add your local repositories folder path to `~/.zshrc` once as your single source of truth so both workflows know where your projects live *(replace `/path/to/your/repos` with your actual folder, such as `$HOME/Documents/gitRepos`):*

```bash
echo 'export REPOS_DIR="$HOME/path/to/your/repos"' >> ~/.zshrc
source ~/.zshrc
```

---

### Step 2 Workflow: Public Repo Helpers
Skip this section if you only want the `reposync` zip-to-GitHub script.

1. Open your terminal configuration file (`~/.zshrc` on macOS):
   ```bash
   nano ~/.zshrc
   ```
2. Copy and paste the code block below at the bottom of your `~/.zshrc` file *(they automatically use the `REPOS_DIR` you set in Step 1)*:

```bash
# ==========================================
# Bootcamp Git Workflow Helpers
# ==========================================


# 1. Clone bootcamp repo, set upstream, create personal GitHub repo (public by default), and push
bclone() {
  if [ -z "$1" ]; then
    echo "Usage: bclone <FULL_REPO_URL> [OPTIONAL_CUSTOM_NAME] [--private]"
    return 1
  fi

  local repo_url="$1"
  local visibility="--public"
  local custom_name=""

  # Check optional 2nd and 3rd arguments for a custom name or --private flag
  for arg in "$2" "$3"; do
    if [ "$arg" = "--private" ]; then
      visibility="--private"
    elif [ -n "$arg" ]; then
      custom_name="$arg"
    fi
  done

  mkdir -p "$BOOTCAMP_DIR"
  cd "$BOOTCAMP_DIR" || return
  git clone "$repo_url" || return

  # Move into the cloned folder
  local repo_dir=$(basename "$repo_url" .git)
  cd "$repo_dir" || return

  # Rename bootcamp remote to 'upstream'
  git remote rename origin upstream

  # Use custom repo name if provided, otherwise match the bootcamp folder name
  local new_repo_name="${custom_name:-$repo_dir}"

  # Create the repo on your GitHub, set it as 'origin', and push starting code
  gh repo create "$new_repo_name" "$visibility" --source=. --remote=origin --push

  # Dynamically detect your GitHub username and set your repo as default for 'gh'
  local gh_user=$(gh api user -q .login)
  gh repo set-default "$gh_user/$new_repo_name"

  echo "✅ Setup complete! Created ($visibility) '$new_repo_name' on your GitHub. You are inside $(pwd)"
}
# Initialize an ALREADY-CLONED repo: set upstream, create personal GitHub repo, and push
binit() {
  if ! git rev-parse --is-inside-work-tree > /dev/null 2>&1; then
    echo "❌ Error: Run this command from inside an existing Git repository folder."
    return 1
  fi

  # Rename existing 'origin' to 'upstream' and create personal GitHub repo as origin
  git remote | grep -q "^origin$" && git remote rename origin upstream
  local repo_dir=$(basename "$(pwd)")
  gh repo create "${2:-${1:-$repo_dir}}" ${1:---public} --source=. --remote=origin --push
  gh repo set-default "$(gh api user -q .login)/${2:-${1:-$repo_dir}}"
  echo "✅ Setup complete! Linked existing folder to your GitHub."
}
# 2. Stage all changes, commit with a message, and push to personal GitHub (origin)
gsave() {
  local msg="${1:-Update bootcamp work}"
  git add .
  git diff --cached --quiet || git commit -m "$msg"
  git push -u origin HEAD
}

# 3. Pull updates from bootcamp (upstream) and push to personal GitHub (origin)
gsync() {
  local current_branch=$(git branch --show-current)
  git pull upstream "$current_branch" && git push origin "$current_branch"
}
```

3. Save and exit `nano`:
   * Press **`Control + O`**, then **`Enter`** to save.
   * Press **`Control + X`** to exit.
4. Reload your terminal settings:
   ```bash
   source ~/.zshrc
   ```

---

### Step 3 Workflow: Workspace Zip to GitHub (`reposync.sh` Script Setup)
Skip this section if you only want the public repo helpers above. Because `REPOS_DIR` is already loaded from Step 1, this block works independently.

Create `reposync.sh` to interactively unpack downloaded `.zip` archives from your Downloads folder (sorted by Date Added descending, stripping hidden `.snowflake` workspace cache folders) and push them to either an existing repo (with automatic `origin` verification and optional renaming) or a net-new GitHub repo.

1. Run this command to create the script (`reposync.sh`) and make it executable (registers the `reposync` alias)

```bash
mkdir -p "$REPOS_DIR"
cat << 'EOF' > "$REPOS_DIR/reposync.sh"
#!/bin/bash
set -e

BASE_DIR="${REPOS_DIR:-$HOME/repos}"
DOWNLOADS_DIR="$HOME/Downloads"
EXTRACT_DIR="$DOWNLOADS_DIR/reposync_tmp"


echo "=========================================="
echo "🔄  RepoSync: Workspace Zip to GitHub"
echo "=========================================="

# ==========================================
# STEP 0: SELECT ZIP FILE IN DOWNLOADS
# ==========================================
ZIPS=()
ZIP_DATES=()
while IFS=$'\t' read -r ts display_date zfile; do
  if [ -n "$zfile" ]; then
    ZIPS+=("$zfile")
    ZIP_DATES+=("$display_date")
  fi
done < <(
  for f in "$DOWNLOADS_DIR"/*.zip; do
    [ -f "$f" ] || continue
    added=$(mdls -raw -name kMDItemDateAdded "$f" 2>/dev/null || true)
    if [[ "$added" =~ ^[0-9]{4}- ]]; then
      ts=$(date -j -f "%Y-%m-%d %H:%M:%S %z" "$added" "+%s" 2>/dev/null || stat -f "%B" "$f")
    else
      ts=$(stat -f "%B" "$f")
    fi
    display_date=$(date -r "$ts" "+%b %d, %Y %I:%M %p")
    printf '%s\t%s\t%s\n' "$ts" "$display_date" "$f"
  done | sort -rn
)

if [ ${#ZIPS[@]} -gt 0 ]; then
  echo "Zip files found in $DOWNLOADS_DIR (newest first):"
  for i in "${!ZIPS[@]}"; do
    printf "  %d) %-40s (%s)\n" "$((i+1))" "$(basename "${ZIPS[$i]}")" "${ZIP_DATES[$i]}"
  done
  echo ""
  read -p "Enter zip number OR type the filename (with or without .zip): " ZIP_INPUT
else
  read -p "Enter the zip filename in Downloads (with or without .zip): " ZIP_INPUT
fi

if [ -z "$ZIP_INPUT" ]; then
  echo "❌ No file specified. Exiting."
  exit 1
fi

# Resolve numeric selection or typed filename
if [[ "$ZIP_INPUT" =~ ^[0-9]+$ ]] && [ "$ZIP_INPUT" -ge 1 ] && [ "$ZIP_INPUT" -le ${#ZIPS[@]} ]; then
  ZIP_FILE="${ZIPS[$((ZIP_INPUT-1))]}"
else
  CLEAN_ZIP_NAME="${ZIP_INPUT%.zip}.zip"
  ZIP_FILE="$DOWNLOADS_DIR/$CLEAN_ZIP_NAME"
fi

if [ ! -f "$ZIP_FILE" ]; then
  echo "❌ Error: $ZIP_FILE not found in Downloads."
  exit 1
fi

ZIP_BASENAME=$(basename "$ZIP_FILE" .zip)
echo "✅ Selected: $(basename "$ZIP_FILE")"

# Extract cleanly
rm -rf "$EXTRACT_DIR"
unzip -q "$ZIP_FILE" -d "$EXTRACT_DIR"
rm -rf "$EXTRACT_DIR/.snowflake"

# ==========================================
# STEP 1: CHOOSE WORKFLOW ROUTE
# ==========================================
echo ""
echo "Is this workspace for:"
echo "  1) An EXISTING local repo in gitRepos"
echo "  2) A NET-NEW repo to create on GitHub"
read -p "Enter 1 or 2: " WORKFLOW_CHOICE

# ==========================================
# CASE 1: EXISTING REPOSITORY
# ==========================================
if [ "$WORKFLOW_CHOICE" = "1" ]; then
  echo ""
  echo "Scanning $BASE_DIR for repositories (most recent first)..."

  REPOS=()
  REPO_DATES=()
  while IFS=$'\t' read -r ts display_date rdir; do
    if [ -n "$rdir" ]; then
      REPOS+=("$rdir")
      REPO_DATES+=("$display_date")
    fi
  done < <(
    find "$BASE_DIR" -maxdepth 3 -name ".git" -type d | while IFS= read -r gitdir; do
      rdir=$(dirname "$gitdir")
      ts=$(git -C "$rdir" log -1 --format=%ct 2>/dev/null || true)
      if [ -z "$ts" ]; then
        ts=$(stat -f "%m" "$rdir")
      fi
      display_date=$(date -r "$ts" "+%b %d, %Y %I:%M %p")
      printf '%s\t%s\t%s\n' "$ts" "$display_date" "$rdir"
    done | sort -rn
  )

  if [ ${#REPOS[@]} -eq 0 ]; then
    echo "❌ No Git repositories found in $BASE_DIR."
    rm -rf "$EXTRACT_DIR"
    exit 1
  fi

  for i in "${!REPOS[@]}"; do
    REL_PATH="${REPOS[$i]#$BASE_DIR/}"
    printf "  %d) %-45s (%s)\n" "$((i+1))" "$REL_PATH" "${REPO_DATES[$i]}"
  done

  read -p "Select repo number: " REPO_NUM
  REPO_DIR="${REPOS[$((REPO_NUM-1))]}"

  if [ -z "$REPO_DIR" ] || [ ! -d "$REPO_DIR/.git" ]; then
    echo "❌ Invalid selection."
    rm -rf "$EXTRACT_DIR"
    exit 1
  fi

  cd "$REPO_DIR"
  CURRENT_NAME=$(basename "$REPO_DIR")
  PARENT_DIR=$(dirname "$REPO_DIR")

  # Ensure 'origin' points to your personal GitHub (mirrors binit if cloned directly)
  GH_USER=$(gh api user -q .login)
  ORIGIN_URL=$(git remote get-url origin 2>/dev/null || true)

  if [[ "$ORIGIN_URL" != *"$GH_USER"* ]]; then
    echo ""
    echo "⚠️  'origin' is currently set to: ${ORIGIN_URL:-<none>}"
    echo "   Linking this repository to your personal GitHub ($GH_USER) first..."
    if [ -n "$ORIGIN_URL" ]; then
      git remote | grep -q "^upstream$" && git remote remove upstream
      git remote rename origin upstream
    fi
    read -p "Make your personal GitHub repo private? (y/N): " PRIV_CHOICE
    VISIBILITY="--public"
    if [[ "$PRIV_CHOICE" =~ ^[Yy]$ ]]; then
      VISIBILITY="--private"
    fi
    gh repo create "$CURRENT_NAME" "$VISIBILITY" --source=. --remote=origin --push
    gh repo set-default "$GH_USER/$CURRENT_NAME"
    echo "✅ Linked! Starter repo moved to 'upstream' and your GitHub set as 'origin'."
  fi

  # Optional Rename Flow (Local Folder + Personal GitHub Repo)
  echo ""
  read -p "Current repo name is '$CURRENT_NAME'. Rename it? (y/N): " RENAME_CHOICE
  if [[ "$RENAME_CHOICE" =~ ^[Yy]$ ]]; then
    read -p "Enter new repository name [$ZIP_BASENAME]: " INPUT_NEW_NAME
    NEW_NAME="${INPUT_NEW_NAME:-$ZIP_BASENAME}"
    if [ -n "$NEW_NAME" ] && [ "$NEW_NAME" != "$CURRENT_NAME" ]; then
      gh repo rename "$NEW_NAME" --yes
      cd "$PARENT_DIR"
      mv "$CURRENT_NAME" "$NEW_NAME"
      REPO_DIR="$PARENT_DIR/$NEW_NAME"
      cd "$REPO_DIR"
      echo "✅ Renamed local folder and GitHub repo to '$NEW_NAME'."
    fi
  fi

  # Replace files while keeping .git intact
  find . -maxdepth 1 ! -name '.' ! -name '.git' -exec rm -rf {} +
  cp -R "$EXTRACT_DIR/." .

  # Commit and push (mirrors gsave)
  read -p "Commit message [Sync latest workspace changes]: " INPUT_MSG
  COMMIT_MSG="${INPUT_MSG:-Sync latest workspace changes}"

  git add .
  if git diff --cached --quiet; then
    echo "ℹ️  No new changes detected since your last push."
  else
    CURRENT_BRANCH=$(git branch --show-current)
    git commit -m "$COMMIT_MSG"
    git push origin "$CURRENT_BRANCH"
    echo "✅ Success! Changes pushed to GitHub ($CURRENT_BRANCH)."
  fi

# ==========================================
# CASE 2: NET-NEW REPOSITORY
# ==========================================
elif [ "$WORKFLOW_CHOICE" = "2" ]; then
  echo ""
  read -p "Enter name for the new repository [$ZIP_BASENAME]: " INPUT_REPO_NAME
  NEW_REPO_NAME="${INPUT_REPO_NAME:-$ZIP_BASENAME}"

  read -p "Optional subfolder inside gitRepos (leave blank for root gitRepos): " SUBFOLDER
  if [ -n "$SUBFOLDER" ]; then
    TARGET_DIR="$BASE_DIR/$SUBFOLDER/$NEW_REPO_NAME"
  else
    TARGET_DIR="$BASE_DIR/$NEW_REPO_NAME"
  fi

  if [ -d "$TARGET_DIR" ]; then
    echo "❌ Error: Directory $TARGET_DIR already exists."
    rm -rf "$EXTRACT_DIR"
    exit 1
  fi

  read -p "Make GitHub repo private? (y/N): " PRIV_CHOICE
  VISIBILITY="--public"
  if [[ "$PRIV_CHOICE" =~ ^[Yy]$ ]]; then
    VISIBILITY="--private"
  fi

  mkdir -p "$TARGET_DIR"
  cp -R "$EXTRACT_DIR/." "$TARGET_DIR/"
  cd "$TARGET_DIR"

  # Initialize git and push to personal GitHub (mirrors binit/bclone)
  git init -b main
  git add .
  git commit -m "Initial workspace export"

  gh repo create "$NEW_REPO_NAME" "$VISIBILITY" --source=. --remote=origin --push
  GH_USER=$(gh api user -q .login)
  gh repo set-default "$GH_USER/$NEW_REPO_NAME"

  echo "✅ Setup complete! Created ($VISIBILITY) '$NEW_REPO_NAME' at $TARGET_DIR and pushed to GitHub."

else
  echo "❌ Invalid choice. Exiting."
  rm -rf "$EXTRACT_DIR"
  exit 1
fi

# ==========================================
# CLEANUP
# ==========================================
rm -rf "$EXTRACT_DIR" "$ZIP_FILE"
echo "🧹 Cleaned up temporary files and removed $(basename "$ZIP_FILE") from Downloads."
EOF
chmod +x "$REPOS_DIR/reposync.sh"
grep -qxF 'alias reposync="$REPOS_DIR/reposync.sh"' ~/.zshrc || echo 'alias reposync="$REPOS_DIR/reposync.sh"' >> ~/.zshrc
```

2. Reload terminal settings so the newly created `reposync` alias command is ready to use:
  ```bash
  source ~/.zshrc
  ```
---

## Command Reference & Usage

| Command | Syntax | Description |
| :--- | :--- | :--- |
| **`bclone`** | `bclone <FULL_REPO_URL> [CUSTOM_NAME] [--private]` | Clones starter code, sets `upstream`, creates a **public** repo on your GitHub as `origin` (unless `--private` is passed), and pushes initial code. |
| **`binit`** | `binit [CUSTOM_NAME] [--private]` | Run inside an **already-cloned** repo to rename `origin` to `upstream`, create your personal GitHub repo as `origin`, and push existing work. |
| **`gsave`** | `gsave "Commit message"` | Stages all modified/new files, commits them (defaults to `"Update bootcamp work"`), and pushes to your GitHub (`origin`). |
| **`gsync`** | `gsync` | Pulls instructor updates from `upstream` and pushes them to your GitHub (`origin`). |
| **`reposync`** | `reposync` | Interactive prompt to pick a `.zip` from `~/Downloads` (newest first), verify/link your personal GitHub remote, sync to an existing repo (with optional rename) or create a net-new repo, push, and clean up `~/Downloads`. |

---

### Examples

* **Start a new module (creates a public repo matching the starter repo's name):**
  ```bash
  bclone <FULL_REPO_URL>
  ```
* **Start a new module with a custom name or private visibility:**
  ```bash
  bclone <FULL_REPO_URL> my-module-1
  bclone <FULL_REPO_URL> --private
  ```
* **Link an already-cloned local repo (run from inside the project folder):**
  ```bash
  cd /path/to/your-existing-repo
  binit
  # or: binit my-custom-name --private
  ```
* **Save and back up your daily progress:**
  ```bash
  gsave "Complete day 1 exercises"
  ```
* **Sync future updates or solutions from the bootcamp/starter repo:**
  ```bash
  gsave "Save local work before sync"
  gsync
  ```
* **Sync an exported workspace .zip from ~/Downloads to GitHub:**
  ```bash
  reposync
  ```

---

## Useful Troubleshooting Commands

* **Verify remotes (`origin` = your GitHub, `upstream` = bootcamp/starter):** `git remote -v`
* **Check modified files before saving:** `git status`
* **Switch an existing repo from public to private (or vice versa):**
  ```bash
  gh repo edit --visibility private --accept-visibility-change-consequences
  gh repo edit --visibility public --accept-visibility-change-consequences
  ```
