# pnpm import in the presence of yarn patches

Yarn patch URLs may appear in  `package.json` and `pnpm import` brings them literally into the `pnpm-lock.yaml` which does not work.

