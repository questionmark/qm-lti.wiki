# Git Branching Model


QM-LTI is currently developed using the following branching model:

## Branches:

• [release-x] for release versions (eg. release-2.0.0 for last qm-lti release).
• [master] for successful/merged changes to be consolidated before release branch.
• [develop] for development versions – used for QA/testing. Includes development-specific configurations.
• [features/x] and [hotfix-x] for features and hotfixes specifically. Features are branched from [develop] and hotfixes are branched from [master]. 

## Development Pattern:

1. Primarily work in [features/x] and [hotfix-x] for day-to-day work.
2. Completed work ready for QA is then merged from [features/x] and [hotfix-x] into [develop].
3. [develop] code is tested in TeamLab / personal environment. 
4. Successful [develop] code is moved to [master].
5. Once ready for release, [master] is branched into [release-x] branch.

