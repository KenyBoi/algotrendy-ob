# Custom Prompts Library

This folder contains custom AI prompts optimized for use with Obsidian's Copilot plugin and other AI integrations in the vault.

## Available Prompts

### 1. **AlgoTrendy.md**
Context-specific prompt for the AlgoTrendy project. Used for generating content and documentation related to the AlgoTrendy platform and ecosystem.

### 2. **CLI File & Build Inventory & Index.md**
Professional-grade AI prompt for taking inventory of CLI project files, build systems, and code structures. Useful for generating comprehensive file indexes and build documentation.

### 3. **Create Dev Prompt.md**
Meta-prompt for creating new developer-grade AI prompts. Takes a subject/object of interest (e.g., "CLI", "API", "Database") and generates a professional prompt template for codebase analysis.

### 4. **Fix grammar and spelling.md**
Content editing prompt. Use this to automatically correct grammar, spelling, and language issues in your markdown documents.

### 5. **Generate table of contents.md**
Documentation automation prompt. Generates structured table of contents for your markdown files with proper heading hierarchy.

### 6. **Summarize.md**
Content summarization prompt. Condenses lengthy documents, notes, or code documentation into concise summaries while preserving key information.

## How to Use

### In Obsidian Copilot:
- Access via Slash Command: `/[prompt-name]`
- Access via Context Menu: Right-click and select from available prompts
- Each prompt is configured with its own model settings and execution order

### YAML Frontmatter
Each prompt includes metadata:
- `copilot-command-context-menu-enabled`: Whether it appears in right-click menu
- `copilot-command-slash-enabled`: Whether it's accessible via slash commands
- `copilot-command-context-menu-order`: Display order in menus
- `copilot-command-model-key`: Model specification (if applicable)

## Adding New Prompts

1. Create a new `.md` file in this folder
2. Include the YAML frontmatter (see existing prompts as templates)
3. Write your prompt instruction below the frontmatter
4. Reload Obsidian or manually refresh Copilot plugin to register

## Notes

- These prompts are synchronized with `.obsidian/plugins/copilot/copilot-custom-prompts/`
- Keep both locations in sync or configure Copilot to use only this folder
- Test new prompts with small samples before using on large documents
