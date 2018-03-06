# Note for the technical topics.

## Git Command

***
### Get Commit Log with filtering 
> Author
- by "Authors": `git log --date=format:'%Y/%m/%d %H:%M:%S' --author="takahashi.naoya" --pretty=format:"%h - [%ad] <%an> : %s"`
- description: Filtered by Author "takahashi.naoya" and show formatted as `"<SHA-ID> <Author>, <Date>: <Commit Message>"` style.

> Grep any words
- by Any Words using '--grep=""' option: `git log --date=format:'%Y/%m/%d %H:%M:%S' --all-match --grep="Merge" --grep="POC" --pretty=format:"%h - [%ad] <%an> : %s"`
- description: Filtered by Matched words both "Merge" and "fix" and show formatted as `"<SHA-ID> <Author>, <Date>: <Commit Message>"` style.
- note: if you don't specify the "--all-match" option, then you get matched results from either one of words.
***
