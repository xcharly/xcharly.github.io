## Requirements
- Ruby 3.2+, Bundler
- Install dependencies: `bundle install`

## Local Run
- Serve locally from repo's root:  
  ```bash
  bundle exec jekyll serve --source src --destination build
  ```
- Open: `http://localhost:4000`

## Deployment
- Push to `main` → GitHub Actions builds `src/` → `build/` → publishes to GitHub Pages

## Notes
- `build/` is ignored by git  
- Edit content in `src/`
