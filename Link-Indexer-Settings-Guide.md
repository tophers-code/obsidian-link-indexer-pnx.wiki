## Key Settings and Their Interactions

### Display Control Settings

These settings control what appears in your index and how it's formatted:

#### "Nonexistent files only"

- **Purpose**: Controls WHICH links appear in the index
- **When ON**: Only links that don't have corresponding notes will be included
- **When OFF**: All links will be included, whether they have notes or not
- **Use case**: Turn ON to find "orphaned" links - references to pages that don't exist yet

#### "Only link existing files"

- **Purpose**: Controls HOW links are formatted in the index
- **When ON**: Only terms with existing notes will be formatted as wiki-links `[[like this]]`, while terms without notes will appear as plain text
- **When OFF**: All terms follow the same formatting rule based on "Link to files"
- **Use case**: Turn ON for visual distinction between existing and non-existing pages

#### "Link to files"

- **Purpose**: Determines basic link formatting
- **When ON**: Links will be formatted as wiki-links `[[like this]]` (subject to "Only link existing files" setting)
- **When OFF**: Links will appear as plain text
- **Use case**: Turn OFF if you don't want to include active links in your index

### Recommended Configurations

For different use cases, we recommend these settings combinations:

#### Finding pages to create

- "Nonexistent files only" = ON
- "Only link existing files" = OFF
- "Link to files" = OFF
- This shows only terms that don't have pages yet, to help you identify content to create

#### Complete glossary with visual distinction

- "Nonexistent files only" = OFF
- "Only link existing files" = ON
- "Link to files" = ON
- This shows all terms, with existing ones as clickable links and non-existing ones as plain text

#### Graph-ready reference without polluting graph

- "Nonexistent files only" = OFF
- "Only link existing files" = ON
- "Link to files" = ON
- "Include Graph View links" = ON
- This format lets you view the graph for existing notes without creating misleading connections

### Troubleshooting

If terms disappear from your index after you create notes for them, check that "Nonexistent files only" is turned OFF. This setting specifically excludes terms that have corresponding notes.