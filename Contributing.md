# Contributing to Flixet

Thank you for your interest in contributing! 🎉

## How to Contribute

### Reporting Bugs

1. Check if the bug is already reported in [Issues](https://github.com/devajuice/flixet/issues)
2. Create a new issue with:
   - Clear title
   - Detailed description
   - Steps to reproduce
   - Expected vs actual behavior
   - Screenshots if applicable
   - Environment details (browser, OS)

### Suggesting Features

1. Open a new issue with label `enhancement`
2. Describe the feature clearly
3. Explain why it would be useful
4. Provide examples if possible

### Pull Requests

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Make your changes
4. Test thoroughly
5. Commit: `git commit -m 'Add amazing feature'`
6. Push: `git push origin feature/amazing-feature`
7. Open a Pull Request

## Development Guidelines

### Code Style

- Use ESLint configuration
- Follow Next.js best practices
- Write clean, readable code
- Add comments for complex logic
- Use meaningful variable names

### Commit Messages

Format: `type: description`

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Formatting
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance

Examples:
```
feat: add random movie picker button
fix: resolve useSearchParams suspense error
docs: update API configuration guide
```

### Testing

- Test on multiple browsers
- Verify responsive design
- Check API error handling
- Ensure no console errors

## Project Setup for Contributors

### Fork and clone
```bash
git clone https://github.com/devajuice/flixet.git
cd flixet
```
### Add upstream remote
```bash
git remote add upstream https://github.com/devajuice/flickster.git
```
### Create branch
```bash
git checkout -b feature/your-feature
```
### Install and run
```bash
npm install
npm run dev
```
### Before Pushing
```bash
npm run build # Ensure it builds
git push origin feature/your-feature
```

## Areas for Contribution

- 🐛 Bug fixes
- ✨ New features
- 📝 Documentation improvements
- 🎨 UI/UX enhancements
- ♿ Accessibility improvements
- 🌐 Internationalization
- ⚡ Performance optimizations

## Code of Conduct

- Be respectful and inclusive
- Provide constructive feedback
- Help others learn
- Keep discussions professional

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

**Questions?** Open a discussion.
