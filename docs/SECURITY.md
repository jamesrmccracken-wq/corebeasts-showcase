# CoreBeasts Showcase Security Policy

Do not publish:

- local save data
- generated assets before rights review
- unreleased creature data
- private generation prompts
- active development artifacts
- `__pycache__`

Before publishing, run:

```powershell
rg -n --hidden -S "SECRET|PASSWORD|TOKEN|API_KEY|PRIVATE_KEY|sk-|ghp_|github_pat_" .
rg -n --hidden -S "__pycache__|data/|saves/|exports/" .
```

