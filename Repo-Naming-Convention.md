Repo name is a simplified form of repo's url, and it should comply with below rules:

* Assume we have a repo url, the most common one is like:

> https://github.com/~user/linux-user_work.git

* Remove the git server prefix in url and only keep user and repo:

> ~user/linux-user_work.git

* Remove any leading symbols and trailing '.git'

> user/linux-user_work

* Change '/' and '_' to '-' to unify the word separator

> user-linux-user-work

* Remove keywords such like 'linux', 'kernel' and '0day'

> user-user-work

* Remove duplicate words and keep only one of them

> user-work

The finally format of repo name is 'user-work'