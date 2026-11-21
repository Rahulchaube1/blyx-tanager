## Audit a directed graph export

Returns [incoming, outgoing, graph-wide duplicate edges, graph-wide loops, simple graph flag]. Duplicate detection uses quadratic time for short edge lists. Invalid arguments and nonfinite results return an empty vector.

1. Open an empty file named `tanager-demo.blyx`.
2. Type `blyx-tanager-demo` and select **Tanager — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
3
1
1
1
0
```

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-tanager)
