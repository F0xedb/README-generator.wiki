Here is a list of common problems.

## I can't push to master
That is the purpose. We don't know if your code works and master should always work. Because of this you need to fork the project and create a pull request. The pull request will then be verified by our tools

## During a pull request a check failed
When making a pull request our ci/cd pipeline kicks in. We check 2 different things. First we run the test.sh script to verify if the tool still works as it should. If you implement new features make sure to add checks for those in the `test.sh` file. Secondly we use `shellcheck` to make sure your shell scripts are written correctly. If either one of those checks fail you can't merge
This is our shellcheck command to verify if everything works.
```bash
shellcheck --exclude=SC1090 readme-gen
```

## All the checks succeeded on my pull request but I still can't merge
This is because we only allow commits that are signed with a gpg key.
Here is more information on the [subject](https://help.github.com/en/articles/generating-a-new-gpg-key)
The reason we use gpg is to verify the user pushing the commit. If something ever goes wrong we can contact the real commiter to fix that bug asap (if we can't fix it)