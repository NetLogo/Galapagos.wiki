Assumes zsh and that you'll replace the `path/to/models/` in the second line:

```
rm -rf public/modelslib/*
cp -r path/to/models/* public/modelslib/
find public/modelslib/ -type f | grep scala | xargs rm
rm -rf public/modelslib/{bin,build.sbt,sbt}
git co -- public/modelslib/test/tortoise/
```