Ideas for the future:

- allow selective execution (up to n-th cell), e.g.:

```
only_cells: defines a subset of cells which should be executed; useful for notebooks still in development,
or to avoid unwanted computation-intensive steps; should be a list of cell identifiers
```


There is an excellent blog post on the merits of a similar approach [here](http://ivory.idyll.org/blog/2018-repeatability-in-practice.html).

Note for future: one could use snakemake [remote files](https://snakemake.readthedocs.io/en/stable/snakefiles/remote_files.html) feature to move the data files out of a repository and grant access to the data by providing authentication credential for the data access.
