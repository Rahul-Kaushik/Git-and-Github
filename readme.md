git status
# Gives the complete human readable form of repository
# is designed for humans to read—it groups files into categories, adds helpful tips, and uses color coding.

git ls-files
# displays information about files in Git index(staging area) and your working directory. Simply outputs a clean list of every file that git is currently tracking in your repo. • s a "plumbing" (low-level) command designed to give you a raw, predictable list of file paths that you can easily pass to tools like grep, xargs, or shell scripts.


git ls-files -o
# outputs a rae unformatted list of only untracked files

-m or --modified
# Tracked files that have been modified since the last commit.



