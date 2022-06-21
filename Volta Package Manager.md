[Volta](https://volta.sh/) is a package manager that keeps track of which project (if any) you're working on based on your current directory. Once Volta's set up in a project and installed on a local machine, it will _automatically_ switch to the proper versions of Node.

, you can select a Node engine once and then stop worrying about it. You can switch between projects and stop having to manually switch between Nodes. You can install npm package binaries in your toolchain without having to periodically reinstall them or figure out why they’ve stopped working.

- Install the latest LTS version:

```
$ volta install node
```

- Get and install a particular version of node:

```
$ volta install node@14
```

- Choose your Node engine and package manager for a project and set it to `package.json` :

```
$ volta pin node
$ volta pin npm

$ volta pin node@<version>
$ volta pin npm@<version>
```

- Get and install the right version (as defined in `package.json`):

```
$ node --version
```

Volta can also be used for project tools:

```
$ npm install --global typescript
```

```
cd /path/to/project-using-typescript-3.9.4
$ tsc --version
# 3.9.4

cd /path/to/project-using-typescript-4.1.5
$ tsc --version
# 4.1.5
```

Sources:

[Volta - The Hassle-Free JavaScript Tool Manager](https://volta.sh/)

[Introducing Volta - it manages your Node.js versions so you don't have to](https://www.newline.co/@paigen11/introducing-volta-it-manages-your-nodejs-versions-so-you-dont-have-to--eef49522)
