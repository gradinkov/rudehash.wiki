# Before release

In Git Bash:

~~~~
export VERSION="8.0"
sed -i "s/\\$Version = \".*\"/\$Version = \"${VERSION}\"/" rudehash.ps1
sed -i "s/\!define VERSION \".*\"/\!define VERSION \"${VERSION}\"/" rudehash.nsi
sed TBD
git add --all && git commit --message="Release time"
git tag -a v${VERSION} -m "${VERSION} release"
git push tags
./build-electron.sh
./build-installer.sh
~~~~

# After release