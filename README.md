# Hi, I'm Zhirui

I build practical open-source tools for developer productivity and reliability.

## Featured Project

- [envdrift](https://github.com/jszzr/envdrift) - Detect drift between environment variables used in source code and `.env.example`.

### Why envdrift

Config drift causes onboarding failures and runtime surprises. `envdrift` catches missing and stale env keys early in CI.

```bash
npx envdrift . --strict
```

If you use a custom env access pattern, feel free to open an issue in the repo.
