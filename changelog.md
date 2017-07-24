
# Change Log for projectadmin


# [0.7.3.8](https://github.com/davidsowerby/projectadmin/tree/0.7.3.8) (2017-02-14)

## Summary

- Fix [19](https://github.com/davidsowerby/projectadmin/issues/19) GitPlus configuration set from project admin configuration
- Fix [26](https://github.com/davidsowerby/projectadmin/issues/26) Publishing tasks added to GradleGroovyBuilder.  Tasks changed to alternative format
- Default versions for SourceLanguage and TestFramework
- Fix [27](https://github.com/davidsowerby/projectadmin/issues/27) Selecting Kotlin source applies Kotlin Gradle plugin
- Fix [25](https://github.com/davidsowerby/projectadmin/issues/25) Dependencies with version variable are in double quotes
- Fix [12](https://github.com/davidsowerby/projectadmin/issues/12) ProjectCreator.execute() calls each Builder.execute()
- Test added to do a full project create, raised a number of issues


## Issues closed

### Fixes
- [25](https://github.com/davidsowerby/projectadmin/issues/25) GradleBuilder - incorrect syntax for embedded version variable
- [26](https://github.com/davidsowerby/projectadmin/issues/26) GradleBuilder publishing fails
- [27](https://github.com/davidsowerby/projectadmin/issues/27) GradleBuilder missing kotlin plugin
 

### Enhancements
- [19](https://github.com/davidsowerby/projectadmin/issues/19) Transfer configuration to GitPlus et al
 

### Tasks
- [12](https://github.com/davidsowerby/projectadmin/issues/12) GradleBuilder - kotlin should be added to sourcesets
 


## Detail

Fix [19](https://github.com/davidsowerby/projectadmin/issues/19) GitPlus configuration set from project admin configuration


---

Fix [26](https://github.com/davidsowerby/projectadmin/issues/26) Publishing tasks added to GradleGroovyBuilder.  Tasks changed to alternative format


---

Default versions for SourceLanguage and TestFramework


---

Fix [27](https://github.com/davidsowerby/projectadmin/issues/27) Selecting Kotlin source applies Kotlin Gradle plugin


---

Fix [25](https://github.com/davidsowerby/projectadmin/issues/25) Dependencies with version variable are in double quotes


---

Fix [12](https://github.com/davidsowerby/projectadmin/issues/12) ProjectCreator.execute() calls each Builder.execute()


---

Test added to do a full project create, raised a number of issues


---
---

# [0.7.0.4](https://github.com/davidsowerby/projectadmin/tree/0.7.0.4) (2016-12-18)

## Summary

- Simplified use of GradleGroovyBuilder as an independent class
- Additional test


## Issues closed
   None

## Detail

Simplified use of GradleGroovyBuilder as an independent class

setProjectCreator is replaced by projectCreator in the Builder interface, and invoked at start of ProjectCreator.execute
GradleGroovyBuilder can be used independently by setting outputDir property directly


---

Additional test


---
---

# [0.6.0.2](https://github.com/davidsowerby/projectadmin/tree/0.6.0.2) (2016-12-13)

## Summary

- Base version function added


## Issues closed
   None

## Detail

Base version function added


---
---

# [0.5.0.1](https://github.com/davidsowerby/projectadmin/tree/0.5.0.1) (2016-12-13)

## Summary

- Builder interface has single configParam method, distributed by implementations.  Overall coverage 96%
- Tests added for ProjectConfiguration. Overall coverage 95%
- Dummy files added for all directories created (avoids Git ignoring empty directories).  Overall coverage 93%
- Tests for `GradleGroovyBuilder` completed. Overall coverage 91%
- Some `GradleGroovyBuilder` tests added, more needed.
- Buildscript print logic corrected.  DirectoryBuilder tests added. Coverage 72%
- Renamed a couple of methods, added some javadoc
- Javadoc corrected
- Completed migration from being part of GitPlus, all tests green but needs more coverage (63%)
- Fix [14](https://github.com/davidsowerby/projectadmin/issues/14) Renamed whole project, as projectadmin
- Fix [10](https://github.com/davidsowerby/projectadmin/issues/10) merge issues added
- DirectoryBuilder added
- IDE bug
- Initial commit
- Initial commit


## Issues closed

### Tasks
- [10](https://github.com/davidsowerby/projectadmin/issues/10) Enable issue label update
- [14](https://github.com/davidsowerby/projectadmin/issues/14) rename to project admin
 


## Detail

Builder interface has single configParam method, distributed by implementations.  Overall coverage 96%


---

Tests added for ProjectConfiguration. Overall coverage 95%


---

Dummy files added for all directories created (avoids Git ignoring empty directories).  Overall coverage 93%


---

Tests for `GradleGroovyBuilder` completed. Overall coverage 91%


---

Some `GradleGroovyBuilder` tests added, more needed.

`elements` in `NamedBlock` changed from Set to List for ordering.  Write now uses List.distinct() to eliminate duplicates


---

Buildscript print logic corrected.  DirectoryBuilder tests added. Coverage 72%


---

Renamed a couple of methods, added some javadoc


---

Javadoc corrected


---

Completed migration from being part of GitPlus, all tests green but needs more coverage (63%)


---

Fix [14](https://github.com/davidsowerby/projectadmin/issues/14) Renamed whole project, as projectadmin

3 files had been excluded by incorrect .gitignore file - these added
test corrected for last change


---

Fix [10](https://github.com/davidsowerby/projectadmin/issues/10) merge issues added

Using GitRemote.mergeIssues(), but the GitPlus API is making this harder than it should be


---

DirectoryBuilder added

Directories created but still requires dummy files


---

IDE bug


---

Initial commit

Gradle file builder transferred from gitplus project
Skeleton of 'ProjectCreator' added


---

Initial commit

Gradle file builder transferred from gitplus project
Skeleton of 'ProjectCreator' added


---
---
