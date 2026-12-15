# Building the database administration module

Use Node.js and npm for the UI and Go 1.24 or later with CGO and a compatible C compiler for the native plugin. Run these commands in the repository root.

```sh
npm ci
npm run type-check
npm run build
go mod verify
go test ./...
bash build.sh
```

The package lock pins the shared UI library. The handlers use the dependencies recorded in `go.mod`. You can run these checks from a standalone checkout without a sibling ERP backend or a custom GOPATH.

## Plugin compatibility

Build the host and plugins with the same Go toolchain, build flags and versions of shared packages. The exported `Handler` holds a constructor returning `*DBAdminPlugin`. An older loader that expects the removed SDK's factory signature needs an adapter. Test the loader in a disposable environment before deployment.
