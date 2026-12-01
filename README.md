# Dump the contents of a database

[![Latest version on crates.io](https://img.shields.io/crates/v/spatie-db-dumper.svg?style=flat-square)](https://crates.io/crates/spatie-db-dumper)
[![Tests](https://img.shields.io/github/actions/workflow/status/spatie/db-dumper-rust/ci.yml?branch=main&style=flat-square)](https://github.com/spatie/db-dumper-rust/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](https://github.com/spatie/db-dumper-rust/blob/main/LICENSE.md)
[![Total downloads](https://img.shields.io/crates/d/spatie-db-dumper.svg?style=flat-square)](https://crates.io/crates/spatie-db-dumper)

Dump MySQL, MariaDB, PostgreSQL, SQLite and MongoDB databases using their command-line tools.

```rust,no_run
use spatie_db_dumper::{MySql};

# let database_name = "dbname";
# let user_name = "username";
# let password = "password";
MySql::create()
    .set_db_name(database_name)
    .set_user_name(user_name)
    .set_password(password)
    .dump_to_file("dump.sql")?;
# Ok::<(), spatie_db_dumper::Error>(())
```

## Support us

[<img src="https://spatie.be/github-ad-image/db-dumper-rust.jpg" width="419px" />](https://spatie.be/github-ad-click/db-dumper-rust)

We invest a lot of resources into creating [best in class open source packages](https://spatie.be/open-source). You can support us by [buying one of our paid products](https://spatie.be/open-source/support-us).

We highly appreciate you sending us a postcard from your hometown, mentioning which of our package(s) you are using. You'll find our address on [our contact page](https://spatie.be/about-us). We publish all received postcards on [our virtual postcard wall](https://spatie.be/open-source/postcards).

## Documentation

All documentation is available [on our documentation site](https://spatie.be/docs/db-dumper-rust/v1/introduction).

You can install the package with Cargo:

```sh
cargo add spatie-db-dumper
```

## Testing

```sh
cargo test --locked --all-targets --all-features
cargo test --locked --doc --all-features
```

## Changelog

Please see [CHANGELOG](CHANGELOG.md) for more information on what has changed recently.

## Contributing

Please see [CONTRIBUTING](CONTRIBUTING.md) for details.

## Security vulnerabilities

Please review [our security policy](SECURITY.md) on how to report security vulnerabilities.

## Credits

-   [Freek Van der Herten](https://github.com/freekmurze)
-   [All contributors](https://github.com/spatie/db-dumper-rust/graphs/contributors)

Initial PostgreSQL support was contributed by [Adriano Machado](https://github.com/ammachado). SQlite support was contributed by [Peter Matseykanets](https://twitter.com/pmatseykanets).

## License

The MIT License (MIT). Please see [License File](LICENSE.md) for more information.
