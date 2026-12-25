# Prompt: install the pombo sample

Paste this to the agent working in your Rust off Rails app:

---

Install the **pombo** sample (email through Pombo's API) from the Rust off Rails samples (the `samples/pombo/` folder of github.com/rust-off-rails/samples) into this app. It depends on **mailer** and **jobs**; install those first if `docs/decisions.md` doesn't list them.

1. Read `samples/pombo/README.md` and `CHECKS.md`, and the Pombo section of `.offrails/guides/mailers.md`.
2. If this repo has `tools/install.sh`, run `tools/install.sh pombo .`. Otherwise follow the README's "Install" steps by hand, each wiring step at its `samples: <anchor>` comment.
3. Change only lines marked `// APP:`. Keep every `// SECURITY:`, `// INVARIANT:` and `// WHY:` line and the code under it. Never write the API key in the repo, and never put an email that carries a token through `deliver_later`.
4. Tell the human what only they can do: verify the `MAIL_FROM` domain in Pombo, create an API key with `transactional:send` (and `events:write` for `track_later`), and put it in the deploy configuration as `POMBO_API_KEY`. Record `prod: pombo` on the `EMAIL` line of `AGENTS.md` and log the install in `docs/decisions.md`.
5. Prove it, and paste the output:

```sh
cargo fmt --all
sh .offrails/tools/offrails-check
cargo clippy --all-targets -- -D warnings
cargo nextest run pombo
cargo nextest run
TEST_DATABASE_URL=postgres://postgres:postgres@localhost:5432/postgres cargo nextest run
```

Once the key is set, run `app task pombo_check <the human's address>` where the app is deployed.

Report what you installed, which `// APP:` lines you changed, and the results.
