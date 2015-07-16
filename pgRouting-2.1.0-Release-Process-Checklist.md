This page hopefully documents that things that need to get done to make a product release.

**TODO: If needed, add missing steps, and add details for how to do each step.**

More ideas: https://github.com/postgis/postgis/blob/svn-trunk/HOWTO_RELEASE

- [ ] Hopefully the release goals have been set and completed
- [ ] Create/update the change log for Version 2.1.0
- [ ] Edit doc/test/utilities-any.rest and update version numbers
- [ ] Edit doc/index.html.in and add new release to it, remove obsolete stuff
- [ ] Travis compiles and tests run
```
                   postGIS
      postgreSQL |  2.0  | 2.1 |
      -----------+-------+-----+
            9.1  |       |     |
      -----------+-------+-----+
            9.2  |       |     |
      -----------+-------+-----+
            9.3  |       |     |
      -----------+-------+-----+
            9.4  |       |     |
```
- [ ] Winnie compiles and tests run

      postGIS  2.1
```
      postgreSQL | 32 bit | 64 bit |
      -----------+--------+--------+
            9.3  |        |        |
      -----------+-------+---------+
            9.4  |        |        |
      -----------+-------+---------+
```
- [ ] Mac compiles and tests run

      postgreSQL 9.4, boost 1.98, postGIS ??

- [ ] Check English documentation
- [ ] CMakeLists.txt has been updated with the correct version number
- [ ] An appropriate tag has been created for this release
- [ ] beta step
      - [ ] got feedback
      - [ ] resolved issues
- [ ] alpha step
      - [ ] got feedback
      - [ ] resolved issues
- [ ] RCn step
      - [ ] got feedback
      - [ ] resolved issues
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