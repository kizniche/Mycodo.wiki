## Preserving Custom Code

As per the <a href="https://github.com/kizniche/Mycodo/issues/25#issuecomment-143360432" target="_blank">work done by @Boomstick8x</a>, the process to preserve custom code edits and restore them after a Mycodo update is below. Be aware that this method does not guarantee the successful operation of Mycodo after restoring custom code, as it can't be unknown what is changed in an update. It's assumed that if you're producing custom code, you should also be familiar with analyzing the changes of an update to determine if your code edits will work.

These method assumes you've forked the Mycodo repository.

### Stash uncommitted changes and apply them after an update

Save uncommitted changes to git stack (use ```git stash list``` to see the stack)

```git stash```

Update Mycodo

Apply the last saved changes to updated version (<code>git stash pop</code> can be used to apply changes from the stack and then drop the stack)

```git stash apply```

Check if everything worked

Drop last saved stash (if ```git stash pop``` wasn't used)

```git stash drop```

### Create a patch file of changes and restore them after an update

Stash changes

```git stash```

Stash output in a patch file (add <code>--binary</code> option after <code>-p</code> if we also need to stash binary files: <code>git stash show -p --binary > name.patch</code>)

```git stash show -p > name.patch```

View is everything looks good

```git apply --stat name.patch```

Verify no errors

```git apply --check name.patch```

Apply the patch

```git apply name.patch```