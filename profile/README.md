<p align="center"><img src="https://github.com/keyparity/.github/raw/main/profile/header.png" alt="keyparity: every env var your code reads, checked against .env.example and GitHub Secrets. Names only." width="100%"></p>

Your code reads `STRIPE_KEY`. Your `.env.example` forgot it, and so did the repo's GitHub Secrets. You find out when the deploy fails.

**[keyparity](https://github.com/keyparity/keyparity)** checks that every environment variable your code uses is in `.env.example` and set as a GitHub secret, and flags the ones nothing uses. It reads secret names only, never values.

```sh
npx keyparity audit
```

New here? Look for issues labelled [good first issue](https://github.com/search?q=org%3Akeyparity+label%3A%22good+first+issue%22+state%3Aopen&type=issues). Each one says which files to change and what "done" looks like.

## Where things live

- **[The wiki](https://github.com/keyparity/keyparity/wiki)** is keyparity's home on the web: install, every flag, CI set-up and an FAQ. There's no separate website, and there won't be.
- **[Discussions](https://github.com/keyparity/keyparity/discussions)** for questions and ideas that aren't issues yet.
- **[Milestones](https://github.com/keyparity/keyparity/milestones)** for what's coming next.
- **[Security](https://github.com/keyparity/keyparity/security/advisories/new):** report a vulnerability privately, never in a public issue.
