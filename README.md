# Todoist Readme

🚀 Automatically update your Todoist stats in your GitHub profile README using GitHub Actions!

## Setup Guide

### 1. Prerequisites
- A Todoist account (sign up at https://todoist.com)
- A Todoist API Token (found in Account Settings → Integrations)
- A GitHub repository (ideally your username/username profile repo)

### 2. Repository Secrets
Go to **Settings > Secrets > Actions** and create a secret:
```
Name: TODOIST_API_KEY
Value: <your-Todoist-API-token>
```

### 3. Update `README.md`
Insert the following placeholders where you want your Todoist stats to appear:
```
# Todoist Stats
<!-- TODO-IST:START -->
<!-- TODO-IST:END -->
```

### 4. Workflow Configuration
Create a new workflow (e.g., `.github/workflows/todoist.yml`) with:
```
name: Todoist Readme
on:
  schedule:
    - cron: "* * * * *"
  workflow_dispatch:

jobs:
  update-readme:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: abhisheknaiidu/todoist-readme@master
        with:
          TODOIST_API_KEY: ${{ secrets.TODOIST_API_KEY }}
          PREMIUM: true
```

This job runs every minute and automatically updates your README with current Todoist stats.

### 5. License
To the extent possible under law, **Abhishek Naidu** has waived copyright and related rights to this work.

Inspired by `yg/todoist-box` and `gautamkrishnar/blog-post-workflow`.
```

This structure allows your GitHub README to display live activity from your Todoist account by connecting Todoist's API through GitHub Actions.[1]
