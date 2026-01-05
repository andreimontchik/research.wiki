# Node.js
[Website](https://nodejs.org/en)

## Installation
1. Obtain an info about the latest stable version on the [Node.js website](https://nodejs.org/en). Use the [Package Manager](https://nodejs.org/en/download/package-manager) installation instructions.
1. Install [nvm](https://github.com/nvm-sh/nvm): `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash`
1. Restart terminal and check the nvm installation: `nvm --version`
1. Create the `.nvmrc` file and specify the required NodeJS version in it.
1. Check the NodeJS: `node --version`
1. If different, install and use the configured NodeJS version:
   ```
   nvm use
   nvm install
   ```

## TypeScript
## Installation
1. Install TypeScript: `npm install --save-dev typescript`
1. Verify the TypeScript installation: `npx tsc -v`
1. Configure the environment variables file, use [env.template](env.template) as a guide.
