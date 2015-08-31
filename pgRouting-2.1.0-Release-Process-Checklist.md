This page hopefully documents that things that need to get done to make a product release.

**TODO: If needed, add missing steps, and add details for how to do each step.**

More ideas: https://github.com/postgis/postgis/blob/svn-trunk/HOWTO_RELEASE

- [x] Hopefully the release goals have been set and completed
- [x] Create/update the change log for Version 2.1.0
- [x] Create/update the NEWS
- [x] Edit doc/test/utilities-any.rest and update version numbers
- [x] Edit doc/index.html.in and add new release to it, remove obsolete stuff
- [x] Travis compiles and tests run (with gcc 4.6.3)
```
                   postGIS
      postgreSQL |  2.0  | 2.1 |
      -----------+-------+-----+
            9.1  |   ok  |  ok |
      -----------+-------+-----+
            9.2  |   ok  |  ok |
      -----------+-------+-----+
            9.3  |   ok  |  ok |
      -----------+-------+-----+
            9.4  |   ok  |  ok |
```
- [x] Winnie compiles and tests run

      postGIS  2.1, postGIS 2.2.0dev, boost 1.58/1.53
```
                 | gcc481 | gcc483 |
      postgreSQL | 32 bit | 64 bit |
      -----------+--------+--------+
            9.3  |ok      | ok     | 
      -----------+--------+--------+
            9.4  |ok      | ok     | 
      -----------+--------+--------+
       9.5alpha  |ok      | ok     | 
      -----------+--------+--------+
```
- [x] Mac compiles and tests run

      postgreSQL 9.4, boost 1.58, postGIS OK


- [x] CMakeLists.txt has been updated with the correct version number
- [x] An appropriate tag has been created for this release

- [x] alpha step
   - [x] Tag in git as pgrouting-2.1.0-alpha1

      `git tag -a -m "Create the pgrouting-2.1.0-alpha1 tag" pgrouting-2.1.0-alpha1`

      `git push --tags`
   - [x] Alpha Documentation has been build and pushed to gh-pages (also ``index.html`` has been modified)
   - [x] send announcement to users and dev lists, ask for testers and feedback
   - [x] got feedback
   - [x] resolved issues
   - [x] Finish documentation
- [x] beta step
   - [x] Tag in git as pgrouting-2.1.0-beta
```
      git checkout develop
      git tag -a -m "Create the pgrouting-2.1.0-beta tag" pgrouting-2.1.0-beta
      git push --tags
```
   - [x] Beta Documentation has been build and pushed to gh-pages (also ``index.html`` has been modified)
   - [x] Draft and publish a new release on the Github "Release" Page: https://github.com/pgRouting
/pgrouting/releases
   - [x] send announcement to users and dev lists, ask for testers and feedback
   - [x] got feedback
   - [x] resolved issues


- [x] RC1 step
   - [x] Tag in git as pgrouting-2.1.0--RCN
```
      git checkout develop
      vi VERSION
      (modify to rc1)
      git tag -a -m "Create the pgrouting-2.1.0-rc1 tag" pgrouting-2.1.0-rc1
      git push --tags
```
   - [x] Beta Documentation has been build and pushed to gh-pages (also ``index.html`` has been modified)
   - [x] Draft and publish a new release on the Github "Release" Page: https://github.com/pgRouting
   - [x] send announcement to users and dev lists, ask for testers and feedback
   - [x] got feedback
   - [x] resolved issues

- [ ] RC2 step
   - [x] Tag in git as pgrouting-2.1.0--RC2
```
      git checkout develop
      vi VERSION
      (modify to rc2)
      git commit -a -m 'update to VERSIN to rc2'
      git tag -a -m "Create the pgrouting-2.1.0-rc2 tag" pgrouting-2.1.0-rc2
      git push --tags
```
   - [x] RC2 Documentation has been build and pushed to gh-pages (also ``index.html`` has been modified)
```
      git checkout pgrouting-2.1.0-rc2
      cd build
      cmake -DWITH_DOC=ON ..
      make doc
      cd ..
      git checkout gh-pages
      mkdir v2.1.0-rc2
      # it's the rc2 documentation, but also the latest in develop
      cp -r build/doc/html/en/* v2.1.0-rc2
      cp -r build/doc/html/en/* dev
      vi index.html
          <edit to add the link to v2.1.0-rc2>
      git add v2.1.0-rc2
      git commit -a -m 'added the v2.1.0-rc2 documentation'
      git push
      git checkout develop
```
   - [x] Draft and publish a new release on the Github [Release](https://github.com/pgRouting/pgrouting/releases) Page:
   - [x] send announcement to users and dev lists, ask for testers and feedback
   - [x] got feedback
   - [x] resolved issues
- [ ] RC3 step
   - [x] Tag in git as pgrouting-2.1.0--RC3
```
      git checkout develop
      vi VERSION
      (modify to rc3)
      git commit -a -m 'update to VERSION to rc3'
      git tag -a -m "Create the pgrouting-2.1.0-rc3 tag" pgrouting-2.1.0-rc3
      git push --tags
```
   - [x] RC3 Documentation has been build and pushed to gh-pages (also ``index.html`` has been modified)
```
      git checkout pgrouting-2.1.0-rc3
      cd build
      cmake -DWITH_DOC=ON ..
      make doc
      cd ..
      git checkout gh-pages
      mkdir v2.1.0-rc3
      # it's the rc3 documentation, but also the latest in develop
      cp -r build/doc/html/en/* v2.1.0-rc3
      cp -r build/doc/html/en/* dev
      vi index.html
          <edit to add the link to v2.1.0-rc3>
      git add v2.1.0-rc3
      git commit -a -m 'added the v2.1.0-rc3 documentation'
      git push
      git checkout develop
```
   - [x] Draft and publish a new release on the Github [Release](https://github.com/pgRouting/pgrouting/releases) Page:
   - [x] send announcement to users and dev lists, ask for testers and feedback
   - [ ] got feedback
   - [ ] resolved issues

- [ ] English documentation issues have being solved
- [ ] Edit VERSION to be "v2.1.0-0-<hash> master"
- [ ] clean .travis.yml
- [ ] Build and run final tests and verify version numbers
- [ ] Perform step 4 of [[Version Update Signatures|Version-Update-Signatures]]

      ```
      cp build/lib/pgrouting--2.1.0.sig tools/sigs/pgrouting--2.1.0.sig
      git add  tools/sigs/pgrouting--2.1.0.sig
      git commit -a -m 'Add the final version update signatures pgrouting--2.1.0.sig'
      git push
      ```
- [ ] Merge stable release into master and build and test here
- [ ] Push code and tag to github
- [ ] Documentation has been build and pushed to gh-pages (also ``index.html`` has been modified)
- [ ] The source tarball link from Github has been updated in the docs and on the download page
- [ ] Project website has been updated
- [ ] Upstream Linux distribution packagers have been notified

   - who ... 
   - Devrim Gunduz <devrim at gunduz (dot) org>
   - Daniel -- do you do Ubuntu?  Markus Wanner? 
   - Mac -- KingChaos - 
- [ ] Upstream Windows distribution packagers have been notified
  - Regina <lr (at) pcorp (dot) us>
- [ ] An announcement has been written, reviewed sent to -users, -dev, postgis-users, OSGeo-discuss, OSGeo-Announce mailing list.