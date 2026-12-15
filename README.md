<img align="right" src=".github/icon.svg" width="84" height="84" alt="Database cylinders with a verification seal">

# ERP Database Administration

[Discussions](https://github.com/ahmedsamirahmedsamir/erp-dbadmin-module/discussions) · [Contributing](CONTRIBUTING.md) · [Support](SUPPORT.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Security](SECURITY.md) · [MIT license](LICENSE)

Manage backups, migrations, schema browsing, tenant views and audit logs inside LinearBits ERP.

## Find the right starting point

| Task | Entry point |
| --- | --- |
| Understand the module and its dependencies | [Quick start](docs/QUICK_START.md) and [module manifest](module.yml) |
| Trace an operation through the API | [Go handlers](handlers/) and [handler setup](docs/HANDLER_SETUP.md) |
| Change a screen | [React components](components/) |
| Review a schema change | [Migrations](migrations/) |

Use an isolated database populated with synthetic records. Test backup restoration and migration rollback there before proposing a change. Keep connection details, dumps and customer records out of issues and pull requests.
