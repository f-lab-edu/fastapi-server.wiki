(정리한 노션 : https://destiny-wish-35b.notion.site/Git-Merge-4cd6bd7111984183a9e86e7f2c4d450a?pvs=4)

1. Merge Commit
2. Squash Merge
3. Rebase Merge

# 1.  Merge Commit

commit a, b, c를 참조하는 m을 만들고 m을 통해서 a, b, c가 master 브랜치에 추가된다.

- m은 2개의 parent를 가진다.

```
git checkout main
git merge feature/my-branch
```

# 2.  Squash Merge

commit a+b+c 를 합쳐서 새로운 commit을 만들고 main 브랜치에 합쳐진다.

- main 브랜치에 합쳐져서 parent를 1개 가진다.
- feature 브랜치에서 merge할 때, 기록이 깔끔하게 남는다.
- Squash Merge를 하면 모든 커밋 이력이 하나의 커밋으로 사라지므로 주의해야함.

```
git checkout main
git merge --squash feature/my-branch
git commit -m "feat: 로그인 기능 구현"
```

# 3.  Rebase Merge

모든 commit들이 각각 main 브랜치에 추가된다.

- 각 commit은 모두 1개의 parent를 가진다.
- Merge Commit 기록이 남지 않아서 main 브랜치에서 작업한 것처럼 보인다.

```
git checkout feature/my-branch
git rebase main
git checkout main
git merge feature/my-branch
```