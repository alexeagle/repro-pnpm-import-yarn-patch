# pnpm import in the presence of yarn patches

Yarn patch URLs may appear in  `package.json` and `pnpm import` brings them literally into the `pnpm-lock.yaml` which does not work.

Reproduction for https://github.com/pnpm/pnpm/issues/10278

## Workaround

1. replace url: `jq '.devDependencies."jest-runtime" = "29.7.0"' <package.json > tmp; mv tmp package.json`
2. `pnpm i` or `pnpm import`
3. `pnpm patch jest-runtime`
4. `patch -p1 node_modules/.pnpm_patches/jest-runtime@29.7.0/build/index.js <.yarn/patches/jest-runtime-npm-29.7.0-120fa64128.patch`
5. `pnpm patch-commit node_modules/.pnpm_patches/jest-runtime@29.7.0`