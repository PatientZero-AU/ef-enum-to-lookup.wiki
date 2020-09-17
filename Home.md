Welcome to the ef-enum-to-lookup wiki!

Currently working on the flags-exclusions-ef64 branch.
- [x] Change to EF 6.4.
- [x] Exclude Flags enums from being generated because they don't make sense in the database context.
- [x] Add functionality to exclude specific types (when existing data isn't correct and introducing the FK would be problematic).
- [ ] Need to fix unit tests and add extra tests for the new functionality.
- [ ] Need to set up a pipeline for build, test, package.