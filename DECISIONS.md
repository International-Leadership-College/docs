## 5/14/2026

The changelog section has been removed from the documentation site and will now be maintained in the `websource` repository as reference material.

Reasons for removal:

1. The previous changelog was intended to maintain a 1:1 mapping with commit history. However, this approach became tedious to maintain, especially for small or non-significant commits, as well as cases where commit history was not consistently squashed or cleaned.

2. The repository previously used two commit styles: single and batch. Batch-style commits grouped related issues and fixes together. However, in typical Git workflows, this approach is discouraged in favor of atomic commits. Additionally, batch-style commits are harder to revert and may increase the risk of regressions.

3. The changelog page does not conceptually belong within the documentation site.

The new changelog will be maintained as a weekly reviewed update, rather than a 1:1 mapping to commit history or logs.

---
