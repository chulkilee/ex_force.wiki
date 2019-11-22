See the [Tesla doc](https://hexdocs.pm/tesla/readme.html#adapters) for the list of adapters.

The default adapter is `httpc`, which has several issues such as:

- it does not validate certificate by default: [teamon/tesla#235](https://github.com/teamon/tesla/issues/235)
- Tesla httpc adapter has a bug not escaping `%`: [teamon/tesla#336](https://github.com/teamon/tesla/issues/336)