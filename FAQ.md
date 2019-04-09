**How do I run a subset of tests?**

When you run `./go test:dev`, this will start Jest in watch mode. It will present you with options on how to filter your tests.

You can also do the following:
```
  describe.only('group of tests', () => { ... })
  it.only('single test', () => { ... })
```

**Error: `libsass` bindings not found. Try reinstalling `node-sass`?**

You've probably switched node version. Try running `npm rebuild node-sass`


**Forgot to commit your new code on _Gitpod_? How do i pick up from my last _Gitpod_ session?**

1) Access [gitpod.io](https://gitpod.io/workspaces)
2) Click open on your previous session. (_Gitpod_ snapshots the state of your IDE when you close it , if you have multiple session
try and figure out which one you left the code in based on the created by date)

![Alt Text](gitpod_prev_session.png)

