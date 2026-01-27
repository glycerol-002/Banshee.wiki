# Overview
Git greatly lends to configuration management. For this project, configuration management should align with project plans and workflow. Two primary types of branches will be used, main and development. Main will be the baseline branch for major releases. Development branches will be used to allow for working code development for a specific milestone, with smaller branches coming out from the development branch for feature developments and error fixing. It is greatly encourage to review the code from the feature branches before merging into the development branch. It is required to review the code from the development branch before it is merged into the main baseline branch. Feature branches can be deleted after merging a development branch into the main branch per developer discretion, but development branches should never be deleted even after merging in order to preserve project history.

<img width="1127" height="276" alt="branchplan" src="https://github.com/user-attachments/assets/5a4657b7-1669-41a5-baac-eddb310904d1" />

# Reviewing

# Tagging and Annotating
## Main Branch
Since the main branch will be used for baseline versions, each main commit will be tagged with an increased revision number in the format of vX.X. For example, the first baselined revision would be v1.0. Typically, the main commits will align with identified project milestones. It is encouraged that an annotation identifying the milestone or otherwise uniquely naming the commit is created.
## Development Branch
Tagging and Annotating development commits is encouraged but not mandated. It will be left up to the developers. If tags are used, then the commit will be tagged with an increased revision number in the format of vX.X, with the first number identifying the major baseline it is building on. For example, if the development commit is the first commit after the first baseline (v1.0), then the development revision would be v1.1.