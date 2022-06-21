NVM (node version manager) allow us to work with different versions of node in a fast and simple way.

## Windows install:

Download it from: [https://github.com/coreybutler/nvm-windows/releases](https://github.com/coreybutler/nvm-windows/releases) (search for `latest`) and install.

- Check if installed:

```
$ nvm version
```

- Restart the computer

## Using nvm (on Terminal):

- Install latest LTS version of node:

```
$ nvm install lts
```

- Set the version to be used:

```
$ nvm use 16.13.0
```

- Or use latest LTS version:

```
$ nvm use lts
```

- Check all installed versions of node:

```
$ nvm ls
```

- Uninstall a version of node:

```
$ nvm uninstall 16.13.0
```

---

To set an specific version for a project create an .nvmrc file on root and include the desired version.

```
$ touch .nvmrc
```

Include version: `v16.13.0`

```
$ nvm use
```

- The the current version being used:

```
$ nvm current
```
