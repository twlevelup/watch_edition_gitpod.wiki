**How do I run a subset of tests?**

When you run `./go test:dev`, this will start Jest in watch mode. It will present you with options on how to filter your tests.

You can also do the following:
```
  describe.only('group of tests', () => { ... })
  it.only('single test', () => { ... })
```

**Error: `libsass` bindings not found. Try reinstalling `node-sass`?**

You've probably switched node version. Try running `npm rebuild node-sass`

