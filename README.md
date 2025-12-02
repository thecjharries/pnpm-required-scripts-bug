# pnpm requiredScripts bug

Right now `requiredScripts` in `pnpm-workspace.yaml` does not block [as defined in the docs](https://pnpm.io/settings#requiredscripts). If it's defined in `package.json`, it does work.

To reproduce:

```bash
git clone https://github.com/thecjharries/pnpm-required-scripts-bug.git
cd pnpm-required-scripts-bug
pnpm install
```

```
$ pnpm first

> pnpm-required-scripts-bug@1.0.0 first /Users/cjharries/code/pnpm-required-scripts-bug
> pnpm -r run first

Scope: 2 of 3 workspace projects
packages/one first$ echo "First script executed"
│ First script executed
└─ Done in 24ms
```

```
$ pnpm second

> pnpm-required-scripts-bug@1.0.0 second /Users/cjharries/code/pnpm-required-scripts-bug
> pnpm -r run second

Scope: 2 of 3 workspace projects
 ERR_PNPM_RECURSIVE_RUN_NO_SCRIPT  Missing script "second" in packages: one
 ELIFECYCLE  Command failed with exit code 1.
```
