Install Development Packages
----------------------------
```
sudo apt-get install devscripts build-essential cdbs
# cdbs is for licensecheck2dep5
```


Initial Debianization
---------------------

```
mkdir -p ~/debian/upstream ~/debian/packagename
cd ~/debian/upstream
wget $upstream_archive
cd ~/debian/packagename
git init
git import-orig --pristine-tar ~/debian/upstream/package_version.orig.tar.gz
git archive --format=tar --remote=git@salsa.debian.org:med-team/community/package_template.git master| tar -xf -
rm debian/changelog
dch --create --package ${packagename} --newversion ${upstream_version}-1
# copy other files from /usr/share/debhelper/dh_make/debian/ as needed (postinstall, etc)
# Go to https://salsa.debian.org/projects/new?namespace_id=2799 and make a rew repository
# with a description like 'Packaging for packagename'
git remote add origin git@salsa.debian.org:med-team/packagename.git
git push --all --set-upstream
git push --tags
```
```
reportbug wnpp --no-query-bts
[...]
Owner: Debian Med team <debian-med@lists.debian.org>
```

```
mk-build-deps --install --root=sudo
```

```
licensecheck --copyright -r `find -type f` | /usr/lib/cdbs/licensecheck2dep5 | less
```
Autopkgtest
-----------
```
mkdir -p debian/tests
echo "Tests: run-tests
Depends: @
Restrictions: allow-stderr" > debian/tests/control

echo '#!/bin/sh -e

pkg=packagename
if [ "$ADTTMP" = "" ] ; then
  ADTTMP=`mktemp -d /tmp/${pkg}-test.XXXXXX`
fi
cd $ADTTMP
# do something' > debian/tests/run-tests
```
Setup at https://ci.debian.net/doc/file.MAINTAINERS.html; Test via
```
rm -Rf /tmp/output-dir
autopkgtest --shell-fail --user debci --output-dir /tmp/output-dir \
  /path/to/PACKAGE_x.y-z_amd64.changes \
  -- lxc --sudo autopkgtest-sid-amd64
```

Checklist
---------

- [ ] cme fix dpkg
- [ ] VCS fields in `debian/control`
- [ ] recent date in Changelog
- [ ] intent to package bug number in Changelog
- [ ] debian/upstream/metadata removed or filled out https://wiki.debian.org/UpstreamMetadata#Fields
- [ ] debian/upstream/metadata valid YAML? `perl -MYAML::XS -e '$/="";  Load(<STDIN>)' < metadata`
- [ ] Archive repacked if there are 'Excluded-Files' in debian/copyright https://wiki.debian.org/UscanEnhancements
- [ ] if repacking, append upstream version with `+dfsg1` (non-free files removed) or `+ds1` (just cruft)
- [ ] builds in a clean 'sid' environment; example: `cowbuilder-sid build ../${package}_${version}.dsc`
- [ ] try build in a `stable` environment (like the Debian 8 "jessie" release); if deps are available by the package FTBFS then amend the builddeps to require minimum working version.
- [ ] Are both arch-independent and arch-dependent packages built? Then test with `dpkg-buildpackage -B` & `dpkg-buildpackage -A` or `gbp buildpackage --git-pbuilder -B` & `gbp buildpackage --git-pbuilder -A`
- [ ] Changing the structure of the package? Make sure it doesn't break upgrades with piuparts
- [ ] Remind sponsor to give me upload privileges: `dcut dm --uid 724D609337113C710550D7473C26763F6C67E6E2 --allow ${srcpackage}` 


Tips
----

- Consult https://codesearch.debian.net for how other have solved similar problems
- Add tags http://debtags.debian.net/