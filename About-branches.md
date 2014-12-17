# dev
Always use this branch to change code, please test locally before pushing, if possible.

# master
This branch is used for the production server.
**Never commit into this branch** directly! Only merge stable versions of *dev*:
```bash
git checkout master
git merge dev
  ```