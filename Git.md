# Git strategy
On this page you can find what standards I use for git
## Git commit
When commiting changes I always use 4 different types of keywords before the actual message.
The keywords I use are:
* [Added:] [message], this keyword is used when I solely added new code/files to the repo.
* [removed:] [message] this keyword is used when I solely removed code and/or files from the repo.
* [changed:] [message] this keyword is used when I either changed existing file names or code.
* [fixed:] [message] this keyword is used when I solely fixed existing code, this message can only occur when fixing 1 file.

If the event occurs where u added code/files and simultaneously removed and/or changed code/files then chain the keywords and messages like so:
* [Added:] [message], [removed:] [message]

