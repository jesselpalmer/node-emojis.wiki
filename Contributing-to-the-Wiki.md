Thank you for your interest in improving the `node-emojis` documentation! This guide will help you contribute to our GitHub Wiki.

## Getting Started

1. **Access the Wiki**: Navigate to the [node-emojis Wiki](https://github.com/jesselpalmer/node-emojis/wiki)
2. **Find the Edit Button**: Click the "Edit" button on any page you want to improve
3. **Make Your Changes**: Use GitHub's built-in editor to make your improvements
4. **Save Your Edits**: Click "Save Page" when you're done - changes are immediate!

## What to Contribute

### Types of Contributions We Welcome

- **Clarifications**: Make existing documentation clearer
- **Examples**: Add practical code examples
- **Corrections**: Fix typos, broken links, or technical errors
- **Expansions**: Add missing information or new sections
- **Translations**: Help translate docs to other languages

### Areas That Need Help

- **Recipes & Examples**: More real-world usage examples
- **FAQ**: Common questions and solutions
- **Migration Guide**: Tips for specific migration scenarios
- **Advanced Usage**: Performance optimization techniques

## Writing Guidelines

### Style Guide

- **Be Clear**: Write for developers of all experience levels
- **Be Concise**: Get to the point without sacrificing clarity
- **Be Practical**: Include working code examples
- **Be Consistent**: Follow the existing documentation style

### Formatting

- Use **Markdown** formatting
- Include code blocks with syntax highlighting:
  ```javascript
  const emojis = require('node-emojis')
  console.log(emojis.fire) // 🔥
  ```
- Use headers to organize content
- Add links to relevant sections

### Code Examples

When adding code examples:

1. **Test Your Code**: Ensure all examples work with the current version
2. **Show Common Use Cases**: Focus on practical, real-world scenarios
3. **Include Both Styles**: Show CommonJS and ES modules when relevant
4. **Add Comments**: Explain what the code does

Example:
```javascript
// CommonJS
const { search } = require('node-emojis/search')

// ES Modules
import { search } from 'node-emojis/search'

// Search for happy emojis
const results = search('happy')
console.log(results[0]) // { name: 'smile', emoji: '😊', ... }
```

## Wiki Structure

### Page Organization

- **[[Home]]**: Overview and quick links
- **[[Getting Started]]**: Installation and basic usage
- **[[API Reference]]**: Complete API documentation
- **[[Frequently Asked Questions (FAQ)]]**: Common questions
- **[[Migration Guide]]**: Upgrading guides
- **[[Advanced Usage]]**: Performance and optimization
- **[[Recipes and Examples]]**: Practical examples

### Creating New Pages

1. Use descriptive page names
2. Add new pages to relevant sections
3. Update the sidebar navigation if needed
4. Link from related pages

## Best Practices

### Do's

- ✅ Test all code examples
- ✅ Check for broken links
- ✅ Preview your changes before saving
- ✅ Keep examples up-to-date with the latest API
- ✅ Use clear, descriptive headings
- ✅ Include "See also" sections for related topics

### Don'ts

- ❌ Don't delete content without discussion
- ❌ Don't add untested code
- ❌ Don't change the overall structure without consensus
- ❌ Don't add promotional or off-topic content

## Getting Help

If you need help or have questions:

1. **Check Existing Docs**: The answer might already be documented
2. **Open a Discussion**: Use [GitHub Discussions](https://github.com/jesselpalmer/node-emojis/discussions) for questions
3. **File an Issue**: For bugs or major documentation gaps, [open an issue](https://github.com/jesselpalmer/node-emojis/issues)

## Recognition

We appreciate all contributions! Regular contributors may be:
- Mentioned in release notes
- Added to the contributors list
- Given additional permissions for wiki maintenance

---

Thank you for helping make `node-emojis` documentation better for everyone! 🎉

---

Last updated: July 2025 | Version: 1.0.0
