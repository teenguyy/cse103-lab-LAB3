# CSE103 Lab — GitHub Collaboration & API Interaction

![Git](https://img.shields.io/badge/Version_Control-Git-orange)
![GitHub](https://img.shields.io/badge/Platform-GitHub-black)
![Python](https://img.shields.io/badge/Language-Python-blue)
![Status](https://img.shields.io/badge/Status-Active-success)

Lab work for CSE103 (K.R. Mangalam University): Git/GitHub workflows, shell scripting, Markdown documentation and REST API interaction.

## Objectives

- Understand Git and version control.
- Create and manage local repositories and track changes.
- Commit, push, branch and resolve merge conflicts.
- Fetch JSON from a REST API with `curl` and store it.
- Write documentation in Markdown.

## Technologies and Tools Used

| Tool | Purpose |
|---|---|
| Git | Version control |
| GitHub | Remote repository hosting |
| Git Bash / Linux terminal | Run Git and shell commands |
| curl, jq | Call REST APIs and filter JSON |
| Python | Sample program in `src/` |
| Markdown | Documentation |

## Repository Structure

```text
cse103-lab-LAB3/
├── README.md           Project description (this file)
├── CHANGELOG.md        Version history
├── MARKDOWN_GUIDE.md   Markdown syntax notes
├── .gitignore          Python and OS ignore template
├── users.json          Data fetched from a REST API
├── my_resume_v1.pdf    Technical resume (Lab 4)
├── src/
│   └── main.py
├── tests/
│   └── test_main.py
└── docs/
    └── setup.md
```

## How to Run

```bash
git clone https://github.com/teenguyy/cse103-lab-LAB3.git
cd cse103-lab-LAB3
python3 src/main.py
```

See [docs/setup.md](docs/setup.md) for prerequisites.

## Git Commands Practised

| Command | Description |
|---|---|
| `git init` | Initialise a repository |
| `git status` | Check repository status |
| `git add` | Stage changes |
| `git commit` | Save changes |
| `git log --oneline` | View commit history |
| `git branch` / `git merge` | Work on branches and merge them |
| `git push` / `git pull` | Sync with GitHub |
| `git clone` | Copy a remote repository |

## Author

**Name:** Tanishk Choudhary · B.Tech CSE (AI-ML), K.R. Mangalam University
**GitHub:** [teenguyy](https://github.com/teenguyy) · **LinkedIn:** [tanishk-choudhary-275720430](https://www.linkedin.com/in/tanishk-choudhary-275720430)

## References

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Documentation](https://docs.github.com/)
- [Markdown Guide](https://www.markdownguide.org/)
