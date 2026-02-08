# NVG Terminal - Complete Package

Advanced multi-platform terminal interface with JavaScript window API and custom command syntax.

## 📦 What's Included

### HTML Files
1. **terminal.html** (v1.0)
   - Original feature-rich terminal
   - Window management system
   - Variable storage
   - 10+ utility commands

2. **terminal_advanced.html** (v2.1)
   - Latest version with custom commands
   - Direct HTML/Blob loading
   - JavaScript window.open() API compatibility
   - Three custom command types

### Documentation
1. **TERMINAL_GUIDE.md**
   - Basic feature guide for v1.0
   - Variable system
   - Window operations
   - Plugin system

2. **ADVANCED_GUIDE.md**
   - Full JavaScript window API
   - Complete plugin documentation
   - Workflow examples
   - Comprehensive command reference

3. **CUSTOM_COMMANDS_GUIDE.md**
   - New custom command syntax
   - nvg-git-launch, nvg-fetch-html, nvg-open-raw
   - Practical use cases
   - Technical details

## 🚀 Quick Start

### Option 1: Use Latest Version (Recommended)
1. Open `terminal_advanced.html` in your web browser
2. Type `help` to see all available commands
3. Start with: `$\:nvg:{ nvg-git-launch { HTML[`git://kbsigmaboy67/mc/1.8.html`] blob }`

### Option 2: Use Original Version
1. Open `terminal.html` in your web browser
2. Type `help` for command list
3. Explore basic features and plugins

## 💻 System Requirements
- Modern web browser (Chrome, Firefox, Safari, Edge)
- JavaScript enabled
- Internet connection (for fetching from URLs)
- Popups allowed in browser settings

## 🎯 Key Features

### Custom Commands (v2.1)
```bash
# Direct Git HTML to blob
$\:nvg:{ nvg-git-launch { HTML[`git://user/repo/file.html`] blob }

# Fetch HTML with target
$\:nvg:{ nvg-fetch-html { git://user/repo/index.html html-blob }

# Open raw content
$\:nvg:{ nvg-open-raw { api://jsonplaceholder/posts/1 popup }
```

### Variable System
```bash
$\:nvg:{ var myUrl = git://kbsigmaboy67/mc/1.8.html
$\:nvg:{ var apiEndpoint = api://jsonplaceholder/posts/1
```

### Plugin Support
- `git://` - GitHub Pages
- `github://` - GitHub Raw Content
- `vercel://` - Vercel Deployments
- `railway://` - Railway Platform
- `netlify://` - Netlify Sites
- `local://` - Local Servers
- `api://` - API Endpoints

## 📝 Common Commands

### Help & Info
```bash
$\:nvg:{ help              # Show all commands
$\:nvg:{ about             # About terminal
$\:nvg:{ plugins           # List plugins
```

### Variables
```bash
$\:nvg:{ var name = value  # Set variable
$\:nvg:{ var name          # Get variable
$\:nvg:{ var list          # List all
```

### Utilities
```bash
$\:nvg:{ echo Hello        # Print text
$\:nvg:{ clear             # Clear terminal
$\:nvg:{ math 2+2          # Calculate
$\:nvg:{ base64 encode text # Encode
$\:nvg:{ random 1 100      # Random number
```

## 🔗 Plugin Examples

### GitHub Pages
```bash
$\:nvg:{ nvg-git-launch { HTML[`git://octocat/Hello-World/index.html`] blob }
```

### GitHub Raw Content
```bash
$\:nvg:{ nvg-fetch-html { github://nodejs/node/main/README.md text-popup }
```

### API Testing
```bash
$\:nvg:{ nvg-fetch-html { api://jsonplaceholder/posts/1 text-blob }
```

### Local Development
```bash
$\:nvg:{ nvg-git-launch { HTML[`local://localhost:3000/index.html`] popup }
```

## 🎮 Getting Started Examples

### Example 1: View Web App from Git
```bash
# Launch directly in blob (no iframe)
$\:nvg:{ nvg-git-launch { HTML[`git://kbsigmaboy67/mc/1.8.html`] blob }
```

### Example 2: Check API Response
```bash
# Fetch and view as formatted text
$\:nvg:{ nvg-fetch-html { api://jsonplaceholder/posts/1 text-popup }
```

### Example 3: View README Files
```bash
# GitHub RAW content as text
$\:nvg:{ nvg-fetch-html { github://nodejs/node/main/README.md text-blob }
```

### Example 4: Multiple Deployments
```bash
# Compare production versions
$\:nvg:{ nvg-open-raw { vercel://myapp/index.html blob }
$\:nvg:{ nvg-open-raw { local://localhost:3000/index.html popup }
```

## 🔧 Troubleshooting

### Popups Not Opening
- Check browser popup blocker settings
- Allow popups for this site
- Some browsers restrict popup sizes

### URLs Not Resolving
- Ensure correct plugin format (git://, vercel://, etc.)
- Check file exists at that path
- Verify no typos in URL

### CORS Errors
- Blob URLs handle most CORS issues
- Direct popups may have restrictions
- Check browser console for details

### Large Files Taking Long
- Network speed dependent
- Large HTML files take longer to fetch
- Try smaller files first

## 📚 Documentation Files

Read the included markdown files for:
- **TERMINAL_GUIDE.md** - Complete v1.0 feature guide
- **ADVANCED_GUIDE.md** - JavaScript window API details
- **CUSTOM_COMMANDS_GUIDE.md** - Custom syntax explained

## 🌐 Browser Compatibility

| Browser | Support | Notes |
|---------|---------|-------|
| Chrome | ✓ Full | Best experience |
| Firefox | ✓ Full | Fully supported |
| Safari | ✓ Partial | Popup restrictions |
| Edge | ✓ Full | Chromium-based |

## 🔐 Security

- No data stored on servers
- All operations run locally in browser
- No tracking or analytics
- Files fetched from sources you specify
- Variable storage is in-memory only

## 🎨 Features by Version

### v1.0 (terminal.html)
- Window manager
- Variable system
- 10+ utility commands
- Plugin system (7 providers)
- Math, Base64, Random functions

### v2.1 (terminal_advanced.html)
- All v1.0 features
- Custom command syntax
- nvg-git-launch command
- nvg-fetch-html command
- nvg-open-raw command
- Direct HTML/Blob execution
- No iframe limitations

## 💡 Pro Tips

1. **Store Frequently Used URLs**
   ```bash
   $\:nvg:{ var myapp = git://username/project/index.html
   ```

2. **Test Multiple Deployments Simultaneously**
   ```bash
   $\:nvg:{ nvg-open-raw { vercel://app/page.html blob }
   $\:nvg:{ nvg-open-raw { local://localhost:3000/page.html popup }
   ```

3. **Quick API Testing**
   ```bash
   $\:nvg:{ nvg-fetch-html { api://jsonplaceholder/posts text-popup }
   ```

4. **View Source Files**
   ```bash
   $\:nvg:{ nvg-fetch-html { github://user/repo/main/src/App.jsx text-blob }
   ```

## 📞 Support

For issues or questions:
1. Check the relevant documentation file
2. Review command syntax carefully
3. Check browser console for errors
4. Verify URLs and file paths

## 📄 License

Open source. Use and modify freely.

---

**Version**: 2.1  
**Last Updated**: February 2026  
**Terminal Types**: 2 (v1.0, v2.1)  
**Total Commands**: 15+  
**Plugins Supported**: 7+  
**Lines of Code**: 1000+

Enjoy your NVG Terminal! 🚀
