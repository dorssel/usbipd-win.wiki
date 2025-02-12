All contributions are welcome, just submit a Pull Request (PR).

It will be reviewed; any comments you receive are intended constructive. Again: all contributions are welcome. However, there are a lot of linters in the build process, so don't be discouraged if you get a few requests for improvements.

# REUSE

This project uses [REUSE](https://reuse.software/). It requires **ALL** files to indicate the copyright and a license. Since this project leverages the drivers from VirtualBox, which itself is licensed under [GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html), all contributions must have a license compatible with that. For GPL, in practice, that probably means it should be GPL all the way.

## Adding a new file

When you add a new file, make sure it is accompanied with at least a `SPDX-FileCopyrightText` and a `SPDX-License-Identifier` tag, preferably at the top of the file. You may prefix/surround with whatever is required for the file type to make it a comment.

If a file type cannot contain such tags because the format does not allow it (e.g., plain JSON), then put the tags in a separate file with the additional extension `.license`, on top of the full original file name including the original extension.

### Examples

- [XML](https://github.com/dorssel/usbipd-win/blob/dc07454a3a6de375432c99981018ecaab2bb6a0b/Directory.Packages.props#L2-L6)
- [C#](https://github.com/dorssel/usbipd-win/blob/dc07454a3a6de375432c99981018ecaab2bb6a0b/Usbipd/Program.cs#L1-L4)
- [JSON (separate license file)](https://github.com/dorssel/usbipd-win/blob/dc07454a3a6de375432c99981018ecaab2bb6a0b/.github/linters/.prettierrc.json.license#L1-L3)

### Initial copyright

If you started (copied) from a file with an existing copyright, copy the original notice into the first (top-most) `SPDX-FileCopyrightText` tag.

Next, add your own below the existing ones (if any). The preferred format is

```text
SPDX-FileCopyrightText: <year> <name>
```

Use the year you instantiated the file, and then never touch it again.

## Modifying an existing file

Not mandatory, but you are encouraged to add your own `SPDX-FileCopyrightText` right below the existing ones. It's up to you to decide whether you feel your contribution is "big enough".

Alternatively, you may add a `SPDX-FileContributor` tag, which feels "less heavy". Again, it's up to you.

### Examples

(from another project)

- [C#](https://github.com/dorssel/dotnet-debounce/blob/37b7a45297db915962f7a5b4669a8e63750878f6/Debounce/Generic/DebouncedEventArgs.cs#L1-L5)