# Before release

In Git Bash:

~~~~
export VERSION="8.0"
git tag -a v${VERSION} -m "${VERSION} release"
git push tags
./build-electron.sh
./build-installer.sh
~~~~

# After release