**Welcome to the slingercode wiki!**

This repo borns from leerob

### Instructions

- Pull environment variables

```shell
vercel env pull .env.local
```

- On a fresh install, create **`Prisma Client`**

```shell
yarn prisma generate
```

<br />

### Update Prisma Schema

```shell
yarn prisma db pull
```

[**NOTE**: Further details](https://www.prisma.io/docs/getting-started/setup-prisma/add-to-existing-project/relational-databases/introspection-node-mysql)
