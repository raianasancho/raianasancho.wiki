# VSCode: Configuring ESLint and Prettier

Quick setup of ESLint configuration along with VSCode's Prettier extension for automatically structuring and checking code styles.

[**- ESLint: Initial installation and configuration**](#eslint-initial-installation-and-configuration)

[**- Prettier: Initial installation and configuration**](#prettier-initial-installation-and-configuration)

[**- VSCode: Configuring automatic formatting**](#vscode-configurando-a-formatação-automática)

[**- Integrating Prettier with ESLint**](#integrating-prettier-with-eslint)

[- Sources](#sources)

[- ESLint Plugins](#eslint-plugins)

## ESLint: Initial installation and configuration

Installing ESLint:

```
$ npm init @eslint/config
```

During installation, it asks a series of questions about how you want to use it. Below are the settings I normally use for typescript projects:

```
? How would you like to use ESLint?
> To check syntax, find problems, and eforce code style
```

```
What type of modules does your profect use? ...
> JavaScript modules (import/export)
```

```
Wich framework does your project use?
> React
```

```
? Does your project use TypeScript? No / > Yes
```

```
? Where does your code run?
> Browser
```

```
? How would you like to define a style for your project?
>  Answer questions about your style
```

```
? What format do you want your config file to be in?
>  JSON
```

```
? What style pf indentation do you use?
>  Spaces
```

```
? What quotes do you use for strings?
>  Single
```

```
? What line endings do you use?
>  Unix
```

```
? Do you require semicolons?  No / > Yes
```

```
? Would you like to install now with npm? No / > Yes
```

Changes to `.eslinrc.json` file:

```json
"rules": {
  "react/react-in-jsx-scope": "off",
  "indent": ["error", 2],
}
```

Ignoring files we don't want to be scanned:

```
$ touch .eslintignore
```

```
node_modules
dist
```

Add scripts for lint on packages.json:

```json
{
	"scripts": {
		"lint": "eslint . --ext .ts",
		"lint-and-fix": "eslint . --ext .ts --fix"
	}
}
```

Run lint for error checking:

```
$ npm run lint
```

Run lint for automatic error checking and correction:

```
$ npm run lint-and-fix
```

## Prettier: Initial installation and configuration

Prettier is a VSCode [extension](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode).

Creating Prettier configuration file:

```
S touch .prettierrc
```

Basic settings for .prettierrc. You can see all settings in the [docs](https://prettier.io/docs/en/options.html)

```json
{
	"semi": true,
	"trailingComma": "none",
	"singleQuote": true,
	"printWidth": 150,
	"tabWidth": 2,
	"useTabs": false,
	"quoteProps": "consistent",
	"jsxSingleQuote": true,
	"bracketSpacing": true,
	"bracketSameLine": true,
	"arrowParens": "always"
}
```

Add scripts for Prettier in `packages.json`:

```json
{
	"scripts": {
		"prettier-format": "prettier --config .prettierrc 'src/**/*.ts' --write"
	}
}
```

## VSCode: Configuring automatic formatting

In VSCode, open the settings (`CTRL + Shift + P` , write `preferences open settings` and choose the JSON option) and make sure your preferences have the two settings below:

```json
"editor.formatOnPaste": true,
"editor.formatOnSave": true,
```

## Integrating Prettier with ESLint

With ESLint and Prettier installed, install these two packages:

```
$ npm install --save-dev eslint-config-prettier eslint-plugin-prettier
```

- `eslint-config-prettier`:
  Disables ESLint rules that can interfere with Prettier rules
- `eslint-plugin-prettier`: Transforms Prettier rules into ESLint rules.

Ajust `.eslintrc`:

```json
{
	"root": true,
	"plugins": ["prettier"],
	"extends": ["prettier"],
	"rules": {
		"no-console": 1,
		"prettier/prettier": 2
	}
}
```

---

## Sources:

- [How to use ESLint with typescript](https://khalilstemmler.com/blogs/typescript/eslint-for-typescript/)
- [How to use Prettier and Typescript in VSCode](https://khalilstemmler.com/blogs/tooling/prettier/)
- [Prettier Options](https://prettier.io/docs/en/options.html)

---

## Eslint Plugins:

- [https://github.com/dustinspecker/awesome-eslint](https://github.com/dustinspecker/awesome-eslint)
- [https://github.com/buildo/eslint-plugin-no-loops](https://github.com/buildo/eslint-plugin-no-loops)
