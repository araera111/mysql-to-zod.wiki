From the command-line:

```sh
npx mysql-to-zod mysql://root:root@localhost:3306/dbname
```

If the DB configuration string is provided and there is no mysqlToZod.config.js file, sane defaults are used to output a "schema.js" file in the current folder.

From package.json, run script 'mysql-to-zod' or 'dev'.  
Or from the CLI: `npm run-script dev`.  

```js
"scripts": {
    "mysql-to-zod": "tsx ./src/main.ts",
    "dev": "tsx ./src/main.ts",
```

The command-line "-f" option specifies a config file other than the default mysqlToZod.config.js. This facilitates the creation of different schema for different purposes. The config file includes options for the location of the target file(s). Therefore, a script can be created and run once to generate schema from multiple databases or tables into different parts of a project file system.

```sh
npx mysql-to-zod -f ./configs/payables.js
npx mysql-to-zod -f ./configs/receivables.js
npx mysql-to-zod -f ./configs/inventory.js
```

See [online documentation](https://mysql-to-zod.pages.dev/) for config file details.