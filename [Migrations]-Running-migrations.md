Thus the typescript files need to be compiled before running the commands. You can use ts-node in conjunction with typeorm to run .ts migration files.

Example with `ts-node`:

`ts-node ./node_modules/typeorm/cli.js migration:run`