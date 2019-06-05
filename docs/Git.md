## tutorials

* [Git的奇技淫巧](https://github.com/521xueweihan/git-tips)


## tag

```sh
# create tag
git tag v20100930 61755a574a29175283b118ea2d3d39bc2852f449
git tag -a v20100930 -m "Alpha launch"

# delete tag
git tag -d v20100930

# push all tags
git push --tags
```

```sh
# rename tag
git tag new old
git tag -d old
git push origin :refs/tags/old
git push --tags
```

## combine

```sh
git rebase -i <commit_id_before_pick>
```

```sh
pick ...
squash ...
squash ...
```