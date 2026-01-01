# 📚 Neorg Tutorial - Learn Neorg by Example

A comprehensive collection of example files to help you master [Neorg](https://github.com/nvim-neorg/neorg), the powerful organizational tool for Neovim.

## 🎯 What is This?

This repository contains carefully crafted example files that demonstrate every aspect of Neorg's syntax and capabilities. Whether you're a complete beginner or looking to discover advanced features, these examples will help you learn Neorg efficiently through practical demonstrations.

## ✨ What is Neorg?

Neorg is a powerful note-taking and organization tool built for Neovim. It combines the best features of:
- **Markdown** - Simple and readable syntax
- **Org-mode** - Powerful task management
- **LaTeX** - Mathematical expressions
- **And more** - Unique features for knowledge management

## 📖 Tutorial Files

Each file focuses on specific aspects of Neorg:

| File | Description | What You'll Learn |
|------|-------------|-------------------|
| `00-index.norg` | **Learning Hub** | Overview and navigation guide |
| `01-basic-syntax.norg` | **Basic Syntax** | Headings, formatting, lists, quotes, code blocks |
| `02-advanced-formatting.norg` | **Advanced Features** | Nested formatting, complex tables, modifiers |
| `03-task-management.norg` | **GTD & Tasks** | Task states, project management, GTD methodology |
| `04-links-and-references.norg` | **Linking System** | File links, anchors, references, navigation |
| `05-metadata-and-tags.norg` | **Organization** | Metadata, tagging, document structure |
| `definition-examples.norg` | **Definition Lists** | Creating glossaries, FAQs, documentation |

## 🚀 Quick Start

### Prerequisites

1. **Neovim** (0.8.0 or higher)
2. **Neorg plugin** installed
3. **Treesitter** with `norg` parser

### Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/neorg-tutorial.git
cd neorg-tutorial
```

2. Open any file with Neovim:
```bash
nvim 00-index.norg
```

3. Start learning! Press `Enter` on any link to navigate between files.

### Setting up Neorg (if not installed)

Using [lazy.nvim](https://github.com/folke/lazy.nvim):

```lua
{
  "nvim-neorg/neorg",
  build = ":Neorg sync-parsers",
  dependencies = { "nvim-lua/plenary.nvim" },
  config = function()
    require("neorg").setup {
      load = {
        ["core.defaults"] = {},
        ["core.concealer"] = {},
        ["core.dirman"] = {
          config = {
            workspaces = {
              notes = "~/notes",
              tutorial = "~/neorg-tutorial",  -- Add this tutorial as a workspace!
            },
          },
        },
      },
    }
  end,
}
```

## 🎓 Learning Path

### Beginner
1. Start with `00-index.norg` - Get an overview
2. Learn `01-basic-syntax.norg` - Master the fundamentals
3. Practice basic formatting and list creation

### Intermediate
4. Explore `02-advanced-formatting.norg` - Advanced techniques
5. Study `03-task-management.norg` - Productivity features
6. Try creating your own task lists and projects

### Advanced
7. Master `04-links-and-references.norg` - Build connected knowledge
8. Understand `05-metadata-and-tags.norg` - Organize effectively
9. Create your own knowledge management system

## 📝 Key Features Covered

### Syntax & Formatting
- **Text styles**: Bold, italic, underline, strikethrough
- **Lists**: Ordered, unordered, nested, mixed
- **Code blocks**: Syntax highlighting for multiple languages
- **Quotes**: Standard, nested, literal
- **Tables**: With alignment and formatting

### Task Management
- **9 task states**: Todo, done, in-progress, urgent, and more
- **GTD methodology**: Contexts, projects, waiting-for
- **Time tracking**: Track time spent on tasks
- **Recurring tasks**: Daily, weekly, monthly habits

### Organization
- **Metadata**: Document properties and categorization
- **Tags**: Flexible labeling system
- **Workspaces**: Separate document collections
- **Links**: Connect ideas and navigate efficiently

### Advanced Features
- **Footnotes**: Academic-style references
- **Math blocks**: LaTeX mathematical expressions
- **Diagrams**: ASCII diagrams and charts
- **Templates**: Reusable document structures

## 🔑 Essential Keybindings

| Key | Action |
|-----|--------|
| `<CR>` (Enter) | Follow link under cursor |
| `<M-CR>` (Alt+Enter) | Open link in vertical split |
| `<C-Space>` | Cycle task state |
| `<leader>nn` | Open Neorg index |

## 🤝 Contributing

Found an error or want to add more examples? Contributions are welcome!

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/new-example`)
3. Commit your changes (`git commit -m 'Add new example for X'`)
4. Push to the branch (`git push origin feature/new-example`)
5. Open a Pull Request

## 📚 Additional Resources

- [Neorg GitHub Repository](https://github.com/nvim-neorg/neorg)
- [Neorg Wiki](https://github.com/nvim-neorg/neorg/wiki)
- [Neorg Discord](https://discord.gg/T6EgTAX7ht)
- [Neovim](https://neovim.io)

## 📄 License

This tutorial collection is released under the MIT License. Feel free to use, modify, and share!

## 🙏 Acknowledgments

- The Neorg development team for creating this amazing tool
- The Neovim community for continuous support
- All contributors who help improve these examples

## 💡 Tips for Learning

1. **Practice Daily**: Use Neorg for your daily notes
2. **Start Simple**: Don't try to learn everything at once
3. **Experiment**: Try different features in test files
4. **Build Gradually**: Start with basic notes, add features over time
5. **Join Community**: Get help and share tips with other users

---

**Happy Learning!** 🚀 Start your Neorg journey with `00-index.norg`