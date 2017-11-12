Welcome to what is intended to be a quick and easy diving point in using Lemony.

First, the code.

```
> rename.py "path/to/files" --match "_+" --replace " "
```

What that does is rename all files in the specified directory, replacing the underscores (_) in its name with a single space. While we won't be going in depth, this guide assumes that you are familiar with the concept of [Regular expressions](https://en.wikipedia.org/wiki/Regular_expressions).

### Path
The first argument is the directory which should have its files renamed. It is mandatory and has to be the first argument.

### Match Pattern
`--match` is the regular expression pattern to which the file's name should be matched. Its shortened version is `-m`. 

### Replacement
If the file's name has successfully been matched against the match pattern, it will be replaced by the value in `--replace`. This argument specifies the replacement text. Its shortened version is `-r`. Named groups are accessible here. Use `\g<group>`.
