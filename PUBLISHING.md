# Publishing the Wiki

GitHub Wikis are backed by a separate Git repository.

For the project:

```text
UltiWebAlt/email-management-agent
```

the Wiki repository is normally:

```text
git@github.com:UltiWebAlt/email-management-agent.wiki.git
```

or over HTTPS:

```text
https://github.com/UltiWebAlt/email-management-agent.wiki.git
```

## Publish these pages

Extract this ZIP, then copy these Markdown files into the Wiki repository:

```text
Home.md
Getting-Started.md
Configuration.md
Profiles-and-Operation.md
Testing-and-Validation.md
_Sidebar.md
```

`PUBLISHING.md` is packaging documentation and does not need to be committed to the Wiki.

Example:

```bash
git clone git@github.com:UltiWebAlt/email-management-agent.wiki.git
cd email-management-agent.wiki

cp /path/to/extracted/wiki/*.md .
rm -f PUBLISHING.md

git add .
git commit -m "Update application usage wiki"
git push
```

The content in this bundle reflects the updated application behavior documented on `main`, including dashboard reply generation, development imports, runtime profiles, and troubleshooting-relevant operational behavior.
