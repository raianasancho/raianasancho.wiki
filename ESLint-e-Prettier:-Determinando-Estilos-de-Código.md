# ESLint e Prettier: Determinando Estilos de Código

Setup rápido de configuração de ESLint com a extensão Prettier do VSCode para a estruturação e verificação de estilos de código.

[**- ESLint: Instalação e configuração inicial**](#eslint-instalação-e-configuração-inicial)

[**- Prettier: Instalação e configuração inicial**](#prettier-instalação-e-configuração-inicial)

[**- VSCode: Configurando a formatação automática**](#vscode-configurando-a-formatação-automática)

[- Bibliografia](#bibliografia)

[- ESLint Plugins](#eslint-plugins)

---

## ESLint: Instalação e configuração inicial

---

Para utilizar o ESLint, é preciso primeiro fazer a instalação no projeto:

```
$ npm init @eslint/config
```

Com isso, ele faz uma série de perguntas sobre como você quer utilizá-lo. Abaixo as configurações que normalmente utilizo para projetos com typescript:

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

Modificações no arquivo `.eslinrc.json`:

```json
"rules": {
  "react/react-in-jsx-scope": "off",
  "indent": ["error", 2],
}
```

Ignorando arquivos que não queremos que sejam verificados:

```json
$ touch .eslintignore
```

```json
node_modules
dist
```

Adicionar um script para o lint:

```json
{
  "scripts": {
    ...
    "lint": "eslint . --ext .ts",
    "lint-and-fix": "eslint . --ext .ts --fix"
  }
}
```

Rodar o lint para verificação de erros:

```json
$ npm run lint
```

Rodar o lint para verificação e correção automática de erros:

```json
$ npm run lint-and-fix
```

---

## Prettier: Instalação e configuração inicial

---

O Prettier é uma [extensão](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) para o VSCode
Criando o arquivo de configuração do Prettier:

```
S touch .prettierrc
```

Configurações básicas para o .prettierrc. É possível ver todas as configurações no [docs](https://prettier.io/docs/en/options.html)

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

Inclua a linha abaixo no seu packages.json. Ela informa ao Prettier qual pasta deve ser monitorada (no caso, tudo dentro da `src`).

```json
{
  "scripts": {
    ...
    "prettier-format": "prettier --config .prettierrc 'src/**/*.ts' --write"
  }
}
```

---

## VSCode: Configurando a formatação automática

---

No VSCode, abra as configurações (`CTRL + Shift + P` , escreva `preferences open settings` e escolha a opção JSON) e verifique se as suas preferências possuem as duas configurações abaixo:

```json
// Default (format when you paste)
"editor.formatOnPaste": true,
// Default (format when you save)
"editor.formatOnSave": true,
```

## Integrando o Prettier com o ESLint

Com o ESLint e o Prettier instalados, instale esses dois pacotes:

```json
$ npm install --save-dev eslint-config-prettier eslint-plugin-prettier
```

- `eslint-config-prettier`: Desabilita as regras do ESLint que podem interferir com as regras do Prettier
- `eslint-plugin-prettier`: Transforma as regras do Prettier em regras do ESLint.

É preciso fazer um ajuste no .eslintrc:

```json
{
  "root": true,
  "plugins": [
    ...
    "prettier"
  ],
  "extends": [
    ...
    "prettier"
  ],
  "rules": {
    ...
    "no-console": 1,
    "prettier/prettier": 2
  }
}
```

---

## Bibliografia:

- [How to use ESLint with typescript](https://khalilstemmler.com/blogs/typescript/eslint-for-typescript/)
- [How to use Prettier and Typescript in VSCode](https://khalilstemmler.com/blogs/tooling/prettier/)
- [Prettier Options](https://prettier.io/docs/en/options.html)

---

## Eslint Plugins:

- [https://github.com/dustinspecker/awesome-eslint](https://github.com/dustinspecker/awesome-eslint)
- [https://github.com/buildo/eslint-plugin-no-loops](https://github.com/buildo/eslint-plugin-no-loops)
