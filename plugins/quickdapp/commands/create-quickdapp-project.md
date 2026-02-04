---
description: Scaffold a new QuickDapp project using the create-quickdapp CLI.
---

# Create QuickDapp Project

Ask the user the following questions using `AskUserQuestion`:

1. **Folder name**: What should the project folder be called? (default: `my-dapp`)
2. **Variant**: Which variant to use?
   - `base` — Standard QuickDapp without Web3 (default)
   - `web3` — QuickDapp with blockchain/Web3 support
3. **Package runner**: Which package runner to use?
   - `bunx` (default)
   - `npx`

Once the user has answered, run the following command:

```
<runner> @quickdapp/cli create <folder> --variant <variant>
```

Where `<runner>` is either `bunx` or `npx`, `<folder>` is the chosen folder name, and `<variant>` is the chosen variant.

Wait for the command to complete successfully.

Then display the following next steps to the user:

---

**Your QuickDapp project has been created!**

Next steps:

1. `cd <folder>`
2. Copy `.env.example` to `.env` and fill in the required values
3. Start the database: `docker compose up -d`
4. Push the database schema: `bun run db:push`
5. Start the dev server: `bun run dev`

---

If the user chose the **web3** variant, additionally display:

---

**Web3 setup:**

- Set the Web3-specific environment variables in `.env` (RPC URLs, chain IDs, contract addresses, etc.)
- Install [Foundry](https://book.getfoundry.sh/getting-started/installation) for smart contract development and local chain testing

---
