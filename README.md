# Zepp OS

## Local Development

First of all you'll need to download the Zepp OS simulation from [here](https://docs.zepp.com/docs/guides/tools/simulator/download/).

Then you can setup the project on your machine:

```sh
pnpm i

pnpm zeus --version
pnpm zeus --help
```

```sh
pnpm --filter calories exec zeus dev
pnpm --filter fetch-api exec zeus dev
pnpm --filter hello-world exec zeus dev
pnpm --filter showcase exec zeus dev
pnpm --filter todo-list exec zeus dev
```

If you need to create a new application you can just run `pnpm zeus create ./packages/new-app` and follow the setup instructions.

