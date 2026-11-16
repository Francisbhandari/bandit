# When hyphens and spaces meet

Trouble Trouble Trouble
Where there's file, there's trouble. My adventurous self couldn't help but try to name files using hyphens and spaces.

So when there is a hyphen, there is away.
When there is a space, there is a way as well. we just use quotations or escape spaces with backslashes.
```bash
cat 'file with space'
```
or
```bash
cat file\ with\ space
```

But chaos erupts when both occurs at the same time. Let us first understand why this happens.
The shell understands from quotations that the file name contains space, but the cat command interprets the --file as a flag.

So we just have to make sure cat command understands correctly that it is not a flag. To do that we use -- to indicate cat that no more flags are after this.
```bash
cat -- "--file with space"
```

Alternatively, we could have used full or relative path:
```bash
cat ./"--file with space"
```
