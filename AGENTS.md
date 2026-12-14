# komo

- Product and brand name: **komo**, always lowercase. Preserve public API names such as `initKomo`.
- Package, CLI, API and tests: `packages/komo/`. Marketing website: `packages/komo-site/`.
- Use pnpm with Node 22.12 or later. Run `pnpm build`, `pnpm typecheck`, `pnpm test`, and `pnpm size` before delivery.
- Keep browser bundle costs within the existing measured budgets. CLI-only code must not enter browser bundles.
- Never commit credentials, local databases, generated bundles, or npm tarballs.
- Preserve API authentication, project boundaries, quotas, and data compatibility.
- Deliver changes on a feature branch with a pull request and a verified deployed preview. Use preview versions of the existing `komo-site` Worker; do not use Cloudflare Pages. Never merge without approval. Validate locally; hosted CI is not a delivery gate.
- Keep user-facing copy concise and use the existing components and motion conventions.

## Fork and upstream tracking

Verify the remote and owner before using Linear or a Worker. For `skeletor-js/komo`, use the fork owner’s tracker and approved account. The [upstream launch records](docs/launch/upstream-tracking.md) grant no access to upstream issues or infrastructure. If the required `komo-site` preview is unavailable, report that blocker; do not substitute another target or waive review.

For authorized upstream work, follow `linear-discipline` and `linear-setup` with the official Linear MCP. Read [launch readiness](docs/launch/readiness.md) and the [product guide](https://linear.app/off-brand-studio/document/komo-product-and-beta-launch-guide-6baf97d909c4). Search for `komo`, `Komo` and `https://github.com/tjcages/komo` before creating anything. Preserve existing work and required approvals.

Track release readiness, assets and beta rollout separately. Use In Progress for implementation, In Review for acceptance and Done only with evidence. Record blockers. A merge does not approve package publication, docs deployment or announcements. Never merge a PR or post social content without owner approval.

## Launch film

- Render source lives in `tools/launch-video/remotion`, a Remotion project outside the package workspace. Keep recording dependencies out of the npm package and production browser runtime.
- Use fixture feedback and the existing site/product components. The agent edits code; komo carries feedback. Keep that distinction visible.
- Rendered media stays in the sibling `../komo-promo/out/`, outside Git. Follow `tools/launch-video/remotion/README.md` for exact rendering and preview commands.
