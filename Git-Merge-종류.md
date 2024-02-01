1. Merge Commit
2. Squash Merge
3. Rebase Merge

# 1.  Merge Commit

![image](https://github.com/f-lab-edu/fastapi-server/assets/80112242/dd3504d8-26c3-45e7-aaed-c75186b2dfbc)

commit a, b, c를 참조하는 m을 만들고 m을 통해서 a, b, c가 master 브랜치에 추가된다.

- m은 2개의 parent를 가진다.

```
git checkout main
git merge feature/my-branch
```

# 2.  Squash Merge

![squash-merge](https://github.com/f-lab-edu/fastapi-server/assets/80112242/d6443141-1811-4d07-811f-d1e0d4d4ab5d)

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

![rebase-merge](https://github.com/f-lab-edu/fastapi-server/assets/80112242/2a342a8b-901e-44fe-a547-1753cd4d1217)

모든 commit들이 각각 main 브랜치에 추가된다.

- 각 commit은 모두 1개의 parent를 가진다.
- Merge Commit 기록이 남지 않아서 main 브랜치에서 작업한 것처럼 보인다.

```
git checkout feature/my-branch
git rebase main
git checkout main
git merge feature/my-branch
```