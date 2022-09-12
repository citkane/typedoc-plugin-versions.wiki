*Typedoc-plugin-versions* gives priority to "stable" and "dev" versions explicitly set in the [user options](https://github.com/citkane/typedoc-plugin-versions#options).

if no versions are explicitly set, it will automatically infer these links according to the [Semantic Versioning Specification](https://semver.org/#semantic-versioning-specification-semver).
### Examples
Note that for all the below examples, all typedoc-plugin-versions options were left at their defaults, i.e. fully automatic.
- A package that has not yet released a version marked as stable:  
  ![image](https://user-images.githubusercontent.com/45315526/188542002-ce734223-e7f6-4d24-966d-b76de02da882.png)  
- A package having just released their first stable version:  
  ![image](https://user-images.githubusercontent.com/45315526/188542261-40f3e142-6b5b-4f85-bdfe-9b1a9e5b5c8a.png)  
- A package with a previously released version 1.0.0, now releasing version 1.1.0-alpha.1  
  ![image](https://user-images.githubusercontent.com/45315526/188542708-f0e7a4b2-ce6c-4928-883e-d8a699f88724.png)  
  Here, the `stable` symlink points to version 1.0.0, and the `dev` and `v1.1` symlinks points to version 1.1.0-alpha.1
- A package releasing version 1.1.0, which supersedes the prerelease version 1.1.0-alpha.1:  
  ![image](https://user-images.githubusercontent.com/45315526/188542847-39212551-f0c2-4cff-ad3b-fb84cf8ac084.png)  
  Now, `stable`, `dev` and `v1.1` symlinks all point to version 1.1.0
- A package with a previously released stable version 1.2.0, now releasing the prerelease version 1.2.1-alpha.1:  
  ![image](https://user-images.githubusercontent.com/45315526/188543144-bceb3f3a-deec-48f6-905a-ca3c96681e79.png)  
  Here, `stable` and `v1.2` both point to the previous version 1.2.0, while only `dev` points to 1.2.1-alpha.1
