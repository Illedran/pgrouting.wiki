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

      postGIS  2.1
```
                 | gcc481 | gcc48  |
      postgreSQL | 32 bit | 64 bit |
      -----------+--------+--------+
            9.3  |ok      | ok     | 
      -----------+--------+--------+
            9.4  |ok      | ok     | 
      -----------+--------+--------+
```
- [x] Mac compiles and tests run

      postgreSQL 9.4, boost 1.98, postGIS OK


- [x] CMakeLists.txt has been updated with the correct version number
- [x] An appropriate tag has been created for this release

- [ ] alpha step
   - [x] Tag in git as pgrouting-2.1.0-alpha1

      `git tag -a -m "Create the pgrouting-2.1.0-alpha1 tag" pgrouting-2.1.0-alpha1`

      `git push --tags`
   - [x] Alpha Documentation has been build and pushed to gh-pages (also ``index.html`` has been modified)
   - [x] send announcement to users and dev lists, ask for testers and feedback
   - [x] got feedback
   - [x] resolved issues
   - [ ] Send announcement to users and dev lists that beta release is planned for Monday August 3
   - [ ] Finish documentation
- [ ] beta step
   - [ ] Beta Documentation has been build and pushed to gh-pages (also ``index.html`` has been modified)
   - [ ] Tag in git as v2.1.0-beta
```
      git checkout develop
      git tag -a -m "Create the v2.1.0-beta tag" v2.1.0-beta
      git push --tags
```
   - [ ] send announcement to users and dev lists, ask for testers and feedback
   - [ ] got feedback
   - [ ] resolved issues
   - [ ] Send announcement to users and dev lists that <release> release is planned for 
   - [ ] repeat beta2...n as required
- [ ] RCn step
   - [ ] Tag in git as v2.1.0-RC1
```
      git checkout develop
      git tag -a -m "Create the v2.1.0-RC1 tag" v2.1.0-RC1
      git push --tags
```
   - [ ] send announcement to users and dev lists, ask for testers and feedback
   - [ ] got feedback
   - [ ] resolved issues
   - [ ] repeat RC2...n as required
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
- [ ] Upstream Windows distribution packagers have been notified
  - Regina <lr (at) pcorp (dot) us>
- [ ] An announcement has been written, reviewed sent to -users, -dev, postgis-users, OSGeo-discuss, OSGeo-Announce mailing list.