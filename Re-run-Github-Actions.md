# Cannot re-run a workflow anymore

In case you're facing a workflow that doesn't cancel and cannot be re-run, the only way I found is to trigger a new build using an empty commit:
```shell
git commit --allow-empty -m "chore(tests): trigger Github Actions"
```

I recommend using this exact commit message to ease their identification.