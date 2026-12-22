# Contributing

Thanks for helping. This guide covers the public Flashpoint repos, mainly the [example apps](https://github.com/flashpoint-ai/mcp-examples). If a repo has its own contributing guide, follow that one.

You don't need a wallet, an API key or any spend to contribute. The example apps open in demo mode, which uses made-up data.

## Report a bug or suggest an idea

Open an issue in the repo it's about and pick the form that fits. Search the open issues first in case it's already there.

- **Bug:** tell us what happened and the steps to see it again.
- **Idea:** tell us the problem you want solved. Ideas for new example apps go in [mcp-examples](https://github.com/flashpoint-ai/mcp-examples/issues).
- **Security problem:** don't open a public issue. Email [developers@flashpoint.ai](mailto:developers@flashpoint.ai).

## Make a change

Small fixes can go straight to a pull request. For anything bigger, open an issue first so we can agree on the approach before you spend time on it.

1. Fork the repo and create a branch.
2. Install and run it. You need Node.js 20 or newer.

   ```bash
   npm install
   npm run dev
   ```

3. Make your change. Keep each pull request to one thing.
4. Check it before you open the pull request:

   ```bash
   npm test
   npm run typecheck
   npm run build
   ```

5. Open the pull request and fill in the template. Add a screenshot if you changed something people can see.

`mcp-examples` is docs only, so there is nothing to install or test there.

## Ground rules for the example apps

- **Demo mode stays the default.** A fresh clone must run with no keys, no wallet and no network calls to paid services.
- **Never commit secrets.** Keys and wallet private keys go in `.env.local`, which git ignores. If you add a variable, add it to `.env.example` with an empty or safe value and explain it in the README.
- **Keep the spend caps.** Live mode can cost real money. Say so in the pull request if your change adds a paid call or changes what a run costs.
- **Never confirm a real-people survey automatically.** Apps can ask for a quote. A person approves the spend.
- **Use made-up brands and data in demos.** No real customer data or personal information.
- **Update the README** when you change setup, cost or behavior.
- **Leave the tagline block alone.** The text between `tagline:start` and `tagline:end` in each README is copied from `mcp-examples`.

## License

By contributing, you agree that your work is released under the license of the repo you're contributing to. The example apps use MIT.

## Questions

Read the [Flashpoint docs](https://docs.flashpoint.ai) or email [developers@flashpoint.ai](mailto:developers@flashpoint.ai).
