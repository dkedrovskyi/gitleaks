0. Clone repo 
```sh
git clone https://github.com/dkedrovskyi/tbot.git
```
1. Install precommit 
```sh
sudo apt-get install pre-commit
pre-commit --version
pre-commit 3.6.2
vim .pre-commit-config.yaml
add 
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.28.0
    hooks:
      - id: gitleaks

pre-commit install
pre-commit installed at .git/hooks/pre-commit
```
2. Modify .git/hooks/pre-commit to automatically install gitleaks depends on OS. Also possibilty to enable/disable gitleaks via gitconfig should be developed.
```python

# Check whether hook is enabled: 
def is_hook_enabled():
    out, _, _ = run("git config --bool hooks.gitleaks.enabled")
    return out == "true"

# Install gitleaks. For Linux - via clone and build. For MacOS - via brew.  
def install_gitleaks():
    print("gitleaks not found. Installing...")
    os_name, _, _ = run("uname -s")
    tmp_dir = tempfile.mkdtemp()
    try:
        if os_name == "Linux":
            run(f"git clone https://github.com/gitleaks/gitleaks.git {tmp_dir}/gitleaks", check=True)
            os.chdir(f"{tmp_dir}/gitleaks")
            run('go build -ldflags "-X github.com/zricethezav/gitleaks/v8/cmd.Version=$(git fetch --tags && git tag | sort -V | tail -1)" -o gitleaks', check=True)
            HOME_BIN.mkdir(parents=True, exist_ok=True)
            shutil.copy2("gitleaks", GITLEAKS_BIN)
            os.environ["PATH"] = f"{HOME_BIN}:{os.environ['PATH']}"
            print(f"gitleaks installed to {GITLEAKS_BIN}")
        elif os_name == "Darwin":
            brew_path = shutil.which("brew")
            if not brew_path:
                print("Homebrew not found. Please install Homebrew first: https://brew.sh/", file=sys.stderr)
                sys.exit(1)
            run("brew install gitleaks", check=True)
            print("gitleaks installed via brew")
        else:
            print(f"Unsupported OS: {os_name}")
            sys.exit(1)
    finally:
        shutil.rmtree(tmp_dir)

def main():
    if not is_hook_enabled():
        print("Gitleaks pre-commit hook disabled via git config.")
        sys.exit(0)
    if not gitleaks_installed():
        install_gitleaks()
    run_pre_commit()
```
3. Add to .gitleaks.toml 
```sh 
title = "Gitleaks with Telegram support"

[[rules]]
id = "telegram-bot-token"
description = "Detect Telegram Bot API tokens"
regex = '''\d{9}:[A-Za-z0-9_-]{35}'''
tags = ["telegram", "apikey", "bot"]
```
Default rules doesn't work for telegram tokens.
https://raw.githubusercontent.com/gitleaks/gitleaks/master/config/gitleaks.toml
```sh
[[rules]]
id = "telegram-bot-api-token"
description = "Detected a Telegram Bot API Token, risking unauthorized bot operations and message interception on Telegram."
regex = '''(?i)[\w.-]{0,50}?(?:telegr)(?:[ \t\w.-]{0,20})[\s'"]{0,3}(?:=|>|:{1,3}=|\|\||:|=>|\?=|,)[\x60'"\s=]{0,5}([0-9]{5,16}:(?-i:A)[a-z0-9_\-]{34})(?:[\x60'"\s;]|\\[nr]|$)'''
keywords = ["telegr"]

this regex doesn't match out token. 
So we created our own rule. 
```
4. Enable git config 
```sh
git config hooks.gitleaks.enabled true
```
5. Check whether it works 
```sh
sed -i 's/token/<YOUR_TELE_TOKEN>/g' helm/values.yaml
git add . 
git commit -m "Add test secret"

Detect hardcoded secrets.................................................Failed
- hook id: gitleaks
- exit code: 1

○
    │╲
    │ ○
    ○ ░
    ░    gitleaks

Finding:     key: "8REDACTED
Secret:      REDACTED
RuleID:      telegram-bot-token
Entropy:     4.969414
Tags:        [telegram apikey bot]
File:        helm/values.yaml
Line:        12
Fingerprint: helm/values.yaml:telegram-bot-token:12

5:11PM INF 0 commits scanned.
5:11PM INF scanned ~56 bytes (56 bytes) in 4.43ms
5:11PM WRN leaks found: 1

And our commit declined. 

Let's try to disable checking 
git config hooks.gitleaks.enabled false
git commit -m "Add test secret"
Gitleaks pre-commit hook disabled via git config.
[main c0d1583] Add trst secret
 1 file changed, 1 insertion(+), 1 deletion(-)

Let's check adding not sensitive data
git reset --hard HEAD~1
git config hooks.gitleaks.enabled true
sed -i 's/token/token_does_not_contain_secrets/g' helm/values.yaml
git add .
git commit -m "Add not a secret"
Detect hardcoded secrets.................................................Passed
[main 46d4859] Add not a secret
 1 file changed, 1 insertion(+), 1 deletion(-)
```


