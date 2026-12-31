# Crow package index

A list of Crow packages, so they can be added by name (`owner/name`).

**It has no packages yet.**

Crow does not use this list by itself. You point it here with `--index`:

```
crow search <word> --index <address of this repository>
crow add owner/name --index <address of this repository>
```

## Listing a package

Your package needs a licence file and a README.

1. Tag a release in your package's own repository (`crow publish` does this) and push the tag.
2. Make a signing key once and keep it safe: `crow key new my.key`
3. Fork this repository and clone your fork.
4. In your package's folder, run `crow publish --index <folder of your clone> --key my.key`
5. Commit the new file in your clone and open a pull request.

The folder under `packages/` is the account that holds the package's repository.

## Checks

Entries are checked before they are accepted: each pull request is run through `crow index check`, which compares the tag,
the files, what they ask permission for and the signature.

A listing is not a review of a package's code.
