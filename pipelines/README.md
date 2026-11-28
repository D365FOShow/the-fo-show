# Azure DevOps pipelines for D365 F&O

YAML from the video **Azure DevOps Pipelines for D365 F&O: Shared YAML Template, Model Version & Release Notes**.

| File | Where it goes |
|---|---|
| `azure-pipelines.yml` | Root of your model's repo. One short file per model. |
| `build.yml` | A separate project/repo for shared templates (in the video: **Pipeline factory**). |

## What the template does

1. Installs the X++ compiler tools and platform build reference from your NuGet feed
2. Stamps the build number (`yy.MM.dd.r`) into the model descriptor as the model version
3. Builds the X++ solution with MSBuild
4. Copies the compiler logs (even when the build fails)
5. Installs NuGet 3.3.0 (needed for package creation)
6. Creates the LCS deployable package `<packageName>_<buildNumber>.zip`
7. Writes `ReleaseNotes_<buildNumber>.md` from commits and linked work items
8. Publishes everything as the `drop` artifact
9. Uploads the package to a SharePoint document library through Microsoft Graph

## Before the first run

- Push the compiler and platform NuGet packages (from the LCS shared asset library) to an Azure Artifacts feed, and point `Build/nuget.config` at it.
- Change the `spSiteHost`, `spSitePath` and `spLibraryName` defaults in `build.yml` to your own SharePoint site.
- Add pipeline variables `SpTenantId`, `SpClientId` and `SpClientSecret` (mark the secret as secret) for the app registration that uploads to SharePoint.

## Permissions (template in another project)

1. Model project: Project settings > Pipelines > Settings > turn **off** *Limit job authorization scope to current project for non-release pipelines*.
2. Template project: Repos > the template repo > Security > give the model project's **Build Service** *Read*.
3. NuGet feed: give the **Project Collection Build Service** the *Feed Reader* role (otherwise step 1 fails with a 403).
4. First run: click **Permit** when the pipeline asks for access to the template repository.

Link a work item by putting `#123` in your commit message; it then shows up in the release notes.
