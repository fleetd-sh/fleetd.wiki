# fleetd Documentation Wiki

This directory contains the fleetd documentation organized for GitHub Wiki.

## Structure

- `Home.md` - Wiki homepage
- `_Sidebar.md` - Navigation sidebar
- Individual documentation pages organized by category

## Publishing to GitHub Wiki

To publish this documentation to the GitHub wiki:

1. **Create the wiki on GitHub** (if not already created):
   - Go to https://github.com/fleetd-sh/fleetd
   - Click on the "Wiki" tab
   - Create the first page to initialize the wiki

2. **Clone the GitHub wiki** (one-time setup):
   ```bash
   cd ..
   git clone git@github.com:fleetd-sh/fleetd.wiki.git fleetd-wiki-temp
   ```

3. **Copy the documentation**:
   ```bash
   cp -r wiki/* ../fleetd-wiki-temp/
   cd ../fleetd-wiki-temp
   ```

4. **Commit and push**:
   ```bash
   git add .
   git commit -m "Update wiki documentation"
   git push
   ```

## Alternative: Set up as submodule

Once the wiki is created on GitHub, you can set it up as a submodule:

```bash
# Remove the local wiki directory
rm -rf wiki

# Add as submodule
git submodule add git@github.com:fleetd-sh/fleetd.wiki.git wiki
git commit -m "Add wiki as submodule"
```

Then you can work directly in the wiki submodule:

```bash
cd wiki
# Make changes
git add .
git commit -m "Update documentation"
git push
```

## Local Preview

To preview the wiki locally, you can use a tool like [gollum](https://github.com/gollum/gollum):

```bash
gem install gollum
cd wiki
gollum
# Open http://localhost:4567
```

## Documentation Guidelines

- Use descriptive page names with hyphens (e.g., `Quick-Start.md`)
- Keep the sidebar (`_Sidebar.md`) updated when adding new pages
- Use relative links between pages (e.g., `[link text](Page-Name)`)
- Include code examples and practical use cases
- Add troubleshooting sections where relevant