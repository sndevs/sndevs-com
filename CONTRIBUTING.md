# Contributing to sndevs.com

Thanks for helping improve the SNDevs website. Contributions are welcome from anyone in the community.

## Workflow

1. **Fork** this repo to your GitHub account
2. **Clone** your fork locally:
   ```bash
   git clone https://github.com/YOUR-USERNAME/sndevs-com.git
   cd sndevs-com
   ```
3. **Install dependencies:**
   ```bash
   gem install bundler
   bundle install
   ```
4. **Create a branch** for your changes:
   ```bash
   git checkout -b feature/your-change-description
   ```
5. **Make your changes** and test locally:
   ```bash
   bundle exec jekyll serve --livereload
   ```
6. **Commit and push** to your fork:
   ```bash
   git add .
   git commit -m "Description of your change"
   git push origin feature/your-change-description
   ```
7. **Open a pull request** against `sndevs/sndevs-com` main branch
8. Wait for **code review** — at least one maintainer will review
9. Once approved, the PR will be **squash-merged** for a clean history

## Guidelines

- Keep changes focused — one PR per feature or fix
- Test locally before submitting
- Follow the existing code style and formatting
- Write clear commit messages describing what changed and why

## Reporting issues

If you find a bug or have a suggestion, [open an issue](https://github.com/sndevs/sndevs-com/issues).
