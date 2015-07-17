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
   - [x] Alpha Documentation has been build and pushed to gh-pages (also ``index.html`` has been modified)
   - [ ] got feedback
   - [ ] resolved issues
- [ ] beta step
      - [ ] got feedback
      - [ ] resolved issues
- [ ] RCn step
      - [ ] got feedback
      - [ ] resolved issues
- [ ] English documentation issues have being solved
- [ ] Edit VERSION to be "v2.1.0-0-<hash> master"
- [ ] Build and run final tests and verify version numbers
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