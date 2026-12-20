# Notes for AI agents and contributors

`@curiouserlabs/kube-engine` is a tick-based Kubernetes cluster simulator with a `kubectl`
console, published on npm. It runs in browsers and in Node. The
[Kubetopia](https://github.com/CuriouserLabs/Kubetopia) game uses it, and other tools may too.

## Layout

- `src/index.ts`: the public API, and the only module other code may import (`exports` in
  `package.json` has only `"."`). Anything new that users need is exported from here.
- `src/engine.ts`: the control loop (`tick()`), scheduling, pod lifecycle, node failure.
- `src/kubectl.ts`: the `kubectl` parser and its output; `KUBECTL_HELP` lists the commands.
- `src/manifest.ts`: YAML apply and the YAML views, with the API server's validation.
- `src/types.ts`: the cluster model.
- `test/`: Node's built-in test runner (`node:test`), run through `tsx`.

## Rules

1. **Stay browser-safe.** No Node-only APIs in `src/`: no `fs`, `Buffer`, `process` or
   `node:` imports. The build compiles `src/` without Node's types, so it fails if one slips
   in. Tests may use Node.
2. **Relative imports end in `.js`**, in `src/` and `test/` (`from "./engine.js"`). The package
   uses `module: "nodenext"`; TypeScript maps `.js` to the `.ts` file.
3. **Stay neutral.** The engine knows nothing about any game or tool that uses it: no
   missions, players, scores or game names in code, comments or messages. Messages say
   "this simulator". Hosts add their own commands and help around `KUBECTL_HELP`.
4. **Behave like real Kubernetes.** Output and error messages follow real `kubectl` and the
   real API server. Deliberate shortcuts are listed in the README under "Where the simulator
   differs from a real cluster"; add to that list when you add one.
5. **A new `kubectl` command** goes in the `switch` in `src/kubectl.ts`, in `KUBECTL_HELP`, and
   gets tests in `test/kubectl.test.ts`.
6. **Breaking changes** to the public API need a `minor` release while below 1.0 and an
   upgrade note in `CHANGELOG.md` (see `RELEASING.md`).
7. **TypeScript stays on version 6** to match Kubetopia, whose lint tools do not support
   TypeScript 7 yet. Leave Dependabot's TypeScript 7 pull request unmerged until Kubetopia
   moves.

## Before opening a pull request

```sh
npm run typecheck
npm test
npm run build
npm pack --dry-run
```

`npm pack --dry-run` must list only `dist/`, `src/`, `package.json`, `README.md` and
`LICENSE`.

`main` only changes through pull requests, and the CI checks `test (22)` and `test (24)` must
pass.

## Releases and publishing

Follow `RELEASING.md`. Releases are published by the GitHub workflow, never from a laptop.
Agents do not run `npm publish`, `npm login` or `npm trust`, and do not add npm tokens or
secrets; ask the maintainer instead.
