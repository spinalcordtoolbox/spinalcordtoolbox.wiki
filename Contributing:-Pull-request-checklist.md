# PR checklist
Some guidelines that contributors and reviewers can use to improve the quality of code introduced in the project.

## Tests
- Unit tests should be included if the code introduces new functionality.
- Functional tests should be included if the feature is major and/or affects multiple modules.
- Unit tests should not have side-effects (if a test needs to create files on disk, it should clean up after itself).
- Consider using input parameterization where it makes sense.

## Architecture
- Core business logic should be implemented at the API level.
- Scripts should be build on top of the API
- API code should not import functionality from application level.
- API functions should be decoupled from logic outside its responsability (e.g a processing function has no reason to generate plots).
- Code split in multiple smaller/specific blobs is easier to implement/test/maintain than code split in fewer larger/convoluted blobs.
- Avoid subprocess calls, use API where possible.

## Best practices
- API code should use logging, not printing.
- API code should not modify the user's environment (change working directory).
- Scripts should leverage functionality from the argument parser as much as possible (setting defaults, types, checking options compatibility, etc).
- Code should be free of unexpected side-effects (e.g a function computing a metric should not create files on the disk).
- Interfaces should be simple and intuitive (a function taking 10+ parameters is not simple).
- Write forgiving code where appropriate. For example, some functions take Images in a certain orientation. Instead of raising an exception (or worse, failing silently), the function can change the orientation before and after processing. Don't use this pattern if it can create unwanted side-effects.

## Performance
- Consider evaluating the space-time complexity of a resource intensive piece of code. Consider parameterizing the unit tests with large input data.
- Watch out for race conditions if using threads (is access to shared data synchronized?)