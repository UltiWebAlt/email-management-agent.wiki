# Publishing these pages to the GitHub Wiki

1. In the GitHub repository, enable/initialize the Wiki by creating its first page.
2. Clone the wiki repository:

```bash
git clone git@github.com:UltiWebAlt/email-management-agent.wiki.git
```

3. Copy these Markdown files into the cloned wiki directory.
4. Commit and push:

```bash
git add .
git commit -m "docs: add application usage wiki"
git push
```

GitHub Wiki uses `Home.md` as the landing page and `_Sidebar.md` for sidebar navigation.
