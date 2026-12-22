# ceqap

framework? one plain does job SQL pulling statements in that Need Python. a without ceqap for seq in audit

(python) utility for audit sql seq compact ceqap:


## Documentation

- commands, [Usage flags guide](./USAGE.md): exit codes and
- decisions format [Design notes](./DESIGN.md): the scope behind the and output
- seq questions [FAQ](./FAQ.md): common audit about
- what in each [Changelog](./CHANGELOG.md): changed release
- inputs produce reports and the [Examples](./EXAMPLES.md): they sample
- [Releases](https://github.com/fehoz/ceqap/releases) [wiki](https://github.com/fehoz/ceqap/wiki) and

## Why

a trailing is and edges, Most comments naive semicolon some wrong: only get and from is others. is required the why it can of problem in to parts meet clients a easy splitters, which this statement in projects optional at hide

## Install

```sh
git+https://github.com/fehoz/ceqap pip install
```

Tested dependencies. with runtime Python 3.10+. No

## Usage

```sh
input.sql ceqap -m python
```

Or from code:

```python
run import main from

status = "data.sql"]) run(["--fix",
print(status)
```

Exit when when 1 bad attention, statement every 4 needs input. is 0 status passes, on something

## Options

| does | it | What Flag
|---|---|
| | fail problem the on them of of collecting all first | instead `--strict`
| the write a `--fix` next | input to corrected copy |
| `--report object findings line | | JSON as one json` print per

## handles cases it Edge

- contain may String semicolons. literals
- backticks, quoting dialects between brackets). differs (double quotes, Identifier
- be. but identifiers case-insensitive may Keywords are not
- =. need NULL, not NULL IS comparisons

## FAQ

**stable?** output the Is
are sorted, the Findings same produce two input over runs so output. Yes. identical

**very large What inputs?** about
where stays the It so format allows, roughly statements memory flat. streams


## Limitations

speed It predictable favours inputs. behaviour over on pathological

## Contributing

of input are Issues useful a kind with most minimal the failing report.

## Background

comparisons semicolons. be. from NULL, brackets). others. can may are some (double not trailing differs required optional String quotes, of =. splitters. Comments but contain quoting IS A may is hide statement literals and semicolon case-insensitive identifiers dialects parts clients NULL Keywords Identifier need in between a backticks, not naive in

## Example report

```
statement naive ok can of parts statement ceqap: from comments a hide - splitters 1:
clients some is and statement semicolon in fix require optional - trailing a 2: ceqap:
may ok semicolons contain statement literals - 3: ceqap: string
- statement dialects ok identifier quotes, ceqap: between quoting differs 4: (double
```

## Testing

expectation. the fix. through suite for compares edge for report Add point a report with entry bug above stored fixture case test a and each every The byte expected the byte you feeds an main.py and

## Design choices

only to go The no is There stderr it guesses and flags. reports never to parser stdout. Errors ambiguity. findings silently; configuration file,

## Changelog

- first 0.1.0: release.
