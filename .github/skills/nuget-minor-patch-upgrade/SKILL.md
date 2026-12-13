---
name: nuget-minor-patch-upgrade
description: Safely updates direct NuGet package references to the latest minor and patch versions without changing their major versions.
---

# NuGet Minor and Patch Upgrade

Use this skill when upgrading NuGet packages for a .NET solution or project.

## Rules

- Upgrade only direct `PackageReference` dependencies.
- Preserve each package's existing major version. For example, `4.3.2` may move to `4.6.1`, but it must not move to `5.x`.
- Do not change package majors, even if the latest NuGet result has a new major.
- Do not update transitive packages directly or add transitive packages to project files.
- Prefer package versions already required by `Directory.Packages.props` or central package management when that layout is present.
- If a package uses floating, range, variable, or framework-specific version syntax, stop and inspect it rather than guessing.
- Preserve unrelated working-tree changes and project formatting.

## Workflow

1. **Identify the target**
   - Default to the closest `.slnx` or `.sln` file in the current repository when no target is provided.
   - For this repository, the target is `PaymentsProcessingSystem/PaymentsProcessingSystem.slnx`.

2. **Record the baseline**
   - Run `git --no-pager status --short`.
   - Run `dotnet list <solution-or-project> package --outdated --highest-minor`.
   - Run a baseline build, for example:

     ```powershell
     dotnet build .\PaymentsProcessingSystem.slnx --no-restore
     ```

   - Run the relevant tests after the baseline build.

3. **Inspect version candidates**
   - The `--highest-minor` option asks NuGet to consider the latest minor and patch within the package's existing major version.
   - Compare the `Requested`, `Resolved`, and `Latest` columns.
   - For each project/package pair, verify:

     ```text
     ExistingMajor == CandidateMajor
     ```

   - Skip any candidate with a different major, including packages shown by another NuGet mode or package source.

4. **Apply direct package updates**
   - Update package references through `dotnet add <project> package <package-id> --version <candidate>` or edit the `PackageReference` entry directly.
   - When the package is referenced by more than one project, update every project consistently if it should remain shared.
   - Do not use `dotnet add` without the verified same-major candidate.

5. **Restore and validate**
   - Run `dotnet restore <solution-or-project>`.
   - Run `dotnet build <solution-or-project> --no-restore`.
   - Run `dotnet test <solution-or-project> --no-restore`.
   - Investigate only build/test failures caused by the package upgrade.

6. **Recheck for remaining candidates**
   - Run `dotnet list <solution-or-project> package --outdated --highest-minor` again.
   - Report packages that remain outdated, packages blocked by major-version policy, and packages that could not be validated.

## Examples

### Allowed

```text
NUnit 4.3.2 -> 4.6.1
Microsoft.AspNetCore.OpenApi 10.0.14 -> 10.0.16
```

### Forbidden

```text
NUnit 4.3.2 -> 5.2.0
Microsoft.AspnetCore.OpenApi 10.0.14 -> 11.0.0
```

The major number is the first numeric component of the NuGet version. A version such as `10.0.14` must remain under `10`.
