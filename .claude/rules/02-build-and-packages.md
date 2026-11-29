# Rule 02 — Build files, packages, tooling

Every root file below is generated with exactly this content (placeholders replaced). Package versions are pinned, so two scaffolds made on different days produce the same solution. To update them, change this file, never only one generated solution.

## `global.json`

```json
{
  "sdk": { "version": "10.0.100", "rollForward": "latestFeature" },
  "test": { "runner": "Microsoft.Testing.Platform" }
}
```

`test.runner` is required. xUnit v3 doesn't support the VSTest runner on the .NET 10 SDK, and the coverage gate in rule 06 relies on Microsoft.Testing.Platform.

## `Directory.Build.props`

```xml
<Project>
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <Configurations>Debug;Release</Configurations>
    <Platforms>AnyCPU</Platforms>
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
    <!-- CS1591: XML docs on public APIs are required by review, not by the compiler. -->
    <NoWarn>$(NoWarn);CS1591</NoWarn>
  </PropertyGroup>
  <PropertyGroup Condition="$(MSBuildProjectName.EndsWith('.Tests'))">
    <OutputType>Exe</OutputType>
    <IsTestProject>true</IsTestProject>
    <IsPackable>false</IsPackable>
  </PropertyGroup>
</Project>
```

## `Directory.Build.targets`

The coverage gate is wired into `dotnet test` (rule 06 explains it):

```xml
<Project>
  <!-- Coverage gate: every test project measures only its own production assembly and fails under 90% line coverage. -->
  <PropertyGroup Condition="'$(IsTestProject)' == 'true' and '$(CollectCoverage)' != 'false'">
    <CoveredAssembly>$(MSBuildProjectName.Replace('.Tests', ''))</CoveredAssembly>
    <CoverageResultsDir>$(MSBuildThisFileDirectory)coverage/$(MSBuildProjectName)</CoverageResultsDir>
    <TestingPlatformCommandLineArguments>$(TestingPlatformCommandLineArguments) --results-directory "$(CoverageResultsDir)" --coverlet --coverlet-output-format cobertura --coverlet-include "[$(CoveredAssembly)]*" --coverlet-exclude-by-file "**/Migrations/*.cs" --coverlet-exclude-by-file "**/Program.cs" --coverlet-skip-auto-props --coverlet-threshold 90 --coverlet-threshold-type line --coverlet-threshold-stat Total</TestingPlatformCommandLineArguments>
  </PropertyGroup>
</Project>
```

## `Directory.Packages.props` (Central Package Management)

Projects reference packages **without** `Version=`. Only the packages that the selected options need are listed: drop the `[auth]` lines without auth, the `[versioning]` lines without API versioning, the `[docker]` lines without Docker hosting, and the unused engine's lines.

```xml
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
    <!-- PostgreSql: Npgsql 10.0.3 depends on EF Core 10.0.4, the private Design package on 10.0.15; without pinning, consumers see two versions (MSB3277, an error under TreatWarningsAsErrors). -->
    <CentralPackageTransitivePinningEnabled>true</CentralPackageTransitivePinningEnabled>   <!-- PostgreSql -->
  </PropertyGroup>
  <ItemGroup>
    <!-- Data -->
    <PackageVersion Include="Microsoft.EntityFrameworkCore" Version="10.0.15" />                    <!-- PostgreSql: transitive pin -->
    <PackageVersion Include="Microsoft.EntityFrameworkCore.Relational" Version="10.0.15" />         <!-- PostgreSql: transitive pin -->
    <PackageVersion Include="Microsoft.EntityFrameworkCore.Design" Version="10.0.15" />
    <PackageVersion Include="Microsoft.EntityFrameworkCore.SqlServer" Version="10.0.15" />          <!-- SqlServer -->
    <PackageVersion Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="10.0.3" />             <!-- PostgreSql -->
    <PackageVersion Include="Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore" Version="10.0.15" />
    <!-- Mapping / validation -->
    <PackageVersion Include="Riok.Mapperly" Version="4.3.1" />
    <PackageVersion Include="FluentValidation" Version="12.2.0" />
    <PackageVersion Include="FluentValidation.DependencyInjectionExtensions" Version="12.2.0" />
    <!-- Logging -->
    <PackageVersion Include="Serilog.AspNetCore" Version="10.0.0" />
    <!-- API -->
    <PackageVersion Include="Microsoft.AspNetCore.OpenApi" Version="10.0.15" />
    <PackageVersion Include="Swashbuckle.AspNetCore.SwaggerUI" Version="11.0.1" />
    <PackageVersion Include="Microsoft.Extensions.Options.DataAnnotations" Version="10.0.15" />
    <PackageVersion Include="Microsoft.Extensions.Options.ConfigurationExtensions" Version="10.0.15" />
    <!-- API versioning [versioning] -->
    <PackageVersion Include="Asp.Versioning.Mvc" Version="10.0.0" />
    <PackageVersion Include="Asp.Versioning.Mvc.ApiExplorer" Version="10.0.0" />
    <!-- Auth [auth] -->
    <PackageVersion Include="Microsoft.AspNetCore.Authentication.JwtBearer" Version="10.0.15" />
    <PackageVersion Include="Microsoft.Extensions.Identity.Core" Version="10.0.15" />
    <!-- Same version JwtBearer 10.0.15 resolves to; Services issues the tokens. -->
    <PackageVersion Include="Microsoft.IdentityModel.JsonWebTokens" Version="8.19.2" />
    <!-- Aspire (ServiceDefaults always; AppHost [aspire]) -->
    <PackageVersion Include="Aspire.Hosting.AppHost" Version="13.6.5" />                            <!-- [aspire] -->
    <PackageVersion Include="Aspire.Hosting.SqlServer" Version="13.6.5" />                          <!-- [docker] SqlServer -->
    <PackageVersion Include="Aspire.Hosting.PostgreSQL" Version="13.6.5" />                         <!-- [docker] PostgreSql -->
    <PackageVersion Include="Aspire.Hosting.Docker" Version="13.6.5" />                             <!-- [docker] compose publishing (rule 07) -->
    <PackageVersion Include="Microsoft.Extensions.Http.Resilience" Version="10.11.0" />
    <PackageVersion Include="Microsoft.Extensions.ServiceDiscovery" Version="10.11.0" />
    <PackageVersion Include="OpenTelemetry.Exporter.OpenTelemetryProtocol" Version="1.21.0" />
    <PackageVersion Include="OpenTelemetry.Extensions.Hosting" Version="1.21.0" />
    <PackageVersion Include="OpenTelemetry.Instrumentation.AspNetCore" Version="1.21.0" />
    <PackageVersion Include="OpenTelemetry.Instrumentation.Http" Version="1.21.0" />
    <PackageVersion Include="OpenTelemetry.Instrumentation.Runtime" Version="1.21.0" />
    <!-- Tests -->
    <PackageVersion Include="xunit.v3" Version="4.0.3" />
    <PackageVersion Include="coverlet.MTP" Version="10.1.0" />
    <PackageVersion Include="NSubstitute" Version="6.2.0" />
    <PackageVersion Include="Shouldly" Version="4.3.0" />
    <PackageVersion Include="Microsoft.AspNetCore.Mvc.Testing" Version="10.0.15" />
    <PackageVersion Include="Microsoft.EntityFrameworkCore.Sqlite" Version="10.0.15" />
    <PackageVersion Include="NetArchTest.Rules" Version="1.3.2" />
  </ItemGroup>
</Project>
```

### Which project references which package

| Project | Packages |
|---|---|
| AppHost | `Aspire.Hosting.AppHost`, + `Aspire.Hosting.SqlServer` or `Aspire.Hosting.PostgreSQL`, + `Aspire.Hosting.Docker` [docker] |
| ServiceDefaults | the 7 resilience/discovery/OpenTelemetry packages |
| API | `Microsoft.AspNetCore.OpenApi`, `Swashbuckle.AspNetCore.SwaggerUI`, `Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore`, `FluentValidation.DependencyInjectionExtensions`, `Microsoft.AspNetCore.Authentication.JwtBearer` [auth], `Asp.Versioning.Mvc` + `Asp.Versioning.Mvc.ApiExplorer` [versioning] |
| Logging | `Serilog.AspNetCore` |
| Services | `Riok.Mapperly`, `Microsoft.Extensions.Identity.Core` [auth], `Microsoft.IdentityModel.JsonWebTokens` [auth] |
| Contracts | `FluentValidation` |
| (no project) | PostgreSql only: the `Microsoft.EntityFrameworkCore` and `.Relational` entries are transitive pins; no project references them |
| Infrastructure | engine package, `Microsoft.EntityFrameworkCore.Design` (with `PrivateAssets="all"`) |
| Configuration | `Microsoft.Extensions.Options.DataAnnotations`, `Microsoft.Extensions.Options.ConfigurationExtensions` |
| Every `*.Tests` | `xunit.v3`, `coverlet.MTP`, `Shouldly`, `NSubstitute` |
| API.Tests | + `Microsoft.AspNetCore.Mvc.Testing`, `Microsoft.EntityFrameworkCore.Sqlite` |
| Infrastructure.Tests, Repository.Tests | + `Microsoft.EntityFrameworkCore.Sqlite` |
| Architecture.Tests | `xunit.v3`, `NetArchTest.Rules`, `Shouldly` (no coverlet) and `<CollectCoverage>false</CollectCoverage>` |

Never add a package that isn't in this file. If a feature really needs one, ask the user first, then add it here **and** to the generated `Directory.Packages.props`.

## `dotnet-tools.json`

```json
{
  "version": 1,
  "isRoot": true,
  "tools": {
    "dotnet-ef": { "version": "10.0.15", "commands": ["dotnet-ef"], "rollForward": false },
    "dotnet-reportgenerator-globaltool": { "version": "5.6.0", "commands": ["reportgenerator"], "rollForward": false }
  }
}
```

## `nuget.config`

Pins restore to nuget.org, so private feeds on a developer's machine can't change what gets restored:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <clear />
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
  </packageSources>
</configuration>
```

## `.editorconfig`

```ini
root = true

[*]
charset = utf-8
indent_style = space
indent_size = 4
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true

[*.{json,yml,yaml,csproj,props,targets,slnx,xml,config}]
indent_size = 2

[*.md]
trim_trailing_whitespace = false

[*.cs]
csharp_style_namespace_declarations = file_scoped:warning
dotnet_sort_system_directives_first = true
dotnet_separate_import_directive_groups = false
csharp_using_directive_placement = outside_namespace:warning
dotnet_diagnostic.IDE0005.severity = warning
csharp_new_line_before_open_brace = all
csharp_new_line_before_else = true
csharp_new_line_before_catch = true
csharp_new_line_before_finally = true
csharp_prefer_braces = true:suggestion
csharp_style_prefer_pattern_matching = true:suggestion
dotnet_style_prefer_is_null_check_over_reference_equality_method = true:warning
# var only for built-in types; every other type is written out (rule 09).
csharp_style_var_for_built_in_types = true:warning
csharp_style_var_when_type_is_apparent = false:warning
csharp_style_var_elsewhere = false:warning
# Interface members are public by definition; "always" makes Visual Studio flag them with IDE0040.
dotnet_style_require_accessibility_modifiers = for_non_interface_members:warning
csharp_style_expression_bodied_methods = when_on_single_line:suggestion
dotnet_naming_rule.private_fields_underscore.symbols = private_fields
dotnet_naming_rule.private_fields_underscore.style = underscore_camel
dotnet_naming_rule.private_fields_underscore.severity = warning
dotnet_naming_symbols.private_fields.applicable_kinds = field
dotnet_naming_symbols.private_fields.applicable_accessibilities = private
dotnet_naming_style.underscore_camel.required_prefix = _
dotnet_naming_style.underscore_camel.capitalization = camel_case
# Private constants and static readonly fields are PascalCase (more specific, so it wins over the rule above).
dotnet_naming_rule.private_constants_pascal.symbols = private_constants
dotnet_naming_rule.private_constants_pascal.style = pascal_case
dotnet_naming_rule.private_constants_pascal.severity = warning
dotnet_naming_symbols.private_constants.applicable_kinds = field
dotnet_naming_symbols.private_constants.applicable_accessibilities = private
dotnet_naming_symbols.private_constants.required_modifiers = const
dotnet_naming_rule.private_static_readonly_pascal.symbols = private_static_readonly
dotnet_naming_rule.private_static_readonly_pascal.style = pascal_case
dotnet_naming_rule.private_static_readonly_pascal.severity = warning
dotnet_naming_symbols.private_static_readonly.applicable_kinds = field
dotnet_naming_symbols.private_static_readonly.applicable_accessibilities = private
dotnet_naming_symbols.private_static_readonly.required_modifiers = static, readonly
dotnet_naming_style.pascal_case.capitalization = pascal_case

# EF Core generates migrations (BOM, block namespaces, unused usings); they are never hand-edited.
[**/Migrations/*.cs]
generated_code = true
```

## `.gitignore`

```
bin/
obj/
*.user
*.suo
.vs/
.idea/
TestResults/
coverage/
appsettings.*.local.json
.env*
.DS_Store
Thumbs.db
*.log
```

## `.gitattributes`

```
* text=auto eol=lf
```

## Line endings — LF everywhere

Every text file in a generated solution uses **LF**: `.editorconfig` says `end_of_line = lf` and `.gitattributes` keeps Git from converting to CRLF on Windows. A file with mixed endings makes Visual Studio show the "Inconsistent Line Endings" dialog on every open. Mixed files appear when a tool writes the OS line ending (CRLF on Windows): `dotnet-ef migrations add`, `dotnet new` (ServiceDefaults) and `dotnet user-secrets`. So after **every command that generates or rewrites files** (and always before the final verification), run `pwsh scripts/normalize-line-endings.ps1`. Files written by the agent's Write/Edit tools are already LF; never write CRLF by hand.

### `scripts/normalize-line-endings.ps1`

```powershell
<#
 Converts every text file of the solution to LF (see .editorconfig / .gitattributes). Run it after anything that generates
 files (dotnet-ef, dotnet new): they write the OS line ending, and Visual Studio warns about files with mixed endings.
 Usage: pwsh scripts/normalize-line-endings.ps1
#>
$ErrorActionPreference = 'Stop'
$root = Split-Path -Parent $PSScriptRoot
$extensions = '.cs', '.csproj', '.props', '.targets', '.slnx', '.json', '.md', '.ps1', '.xml', '.config', '.yml', '.yaml', '.editorconfig', '.gitignore', '.gitattributes'
$skip = '[\\/](bin|obj|\.git|\.vs|coverage|TestResults)[\\/]'

Get-ChildItem $root -Recurse -File -Force |
    Where-Object { $_.FullName -notmatch $skip -and $extensions -contains $_.Extension } |
    ForEach-Object {
        $text = [System.IO.File]::ReadAllText($_.FullName)
        if ($text.Contains("`r")) {
            [System.IO.File]::WriteAllText($_.FullName, ($text -replace "`r`n?", "`n"), [System.Text.UTF8Encoding]::new($false))
        }
    }
```

## `scripts/test.ps1`

The single command that runs every test, applies the gate and writes the HTML report. It runs on PowerShell 7 on Windows, macOS and Linux.

```powershell
<#
 Runs all tests with the coverage gate (>= 90% line coverage per production assembly, enforced by dotnet test itself)
 and writes a merged HTML report to coverage/report/index.html, also when the gate fails.
 Usage: pwsh scripts/test.ps1
#>
$ErrorActionPreference = 'Stop'
$root = Split-Path -Parent $PSScriptRoot
$coverage = Join-Path $root 'coverage'
if (Test-Path $coverage) { Remove-Item $coverage -Recurse -Force }

Push-Location $root
try {
    dotnet test
    $testExit = $LASTEXITCODE

    dotnet tool restore | Out-Null
    dotnet tool run reportgenerator "-reports:coverage/**/*.cobertura*.xml" "-targetdir:coverage/report" '-reporttypes:Html;TextSummary' | Out-Null
    Get-Content (Join-Path $coverage 'report/Summary.txt') | Select-Object -First 12
    Write-Host "HTML report: $(Join-Path $coverage 'report/index.html')"

    if ($testExit -eq 14) { Write-Host 'Coverage is below 90% in at least one assembly (exit code 14).' -ForegroundColor Red }
    exit $testExit
}
finally { Pop-Location }
```

## Project file conventions

- No `TargetFramework`, `Nullable`, `ImplicitUsings` or `Version=` in a `.csproj`; they come from the files above.
- Test projects sit in `Test/` (rule 01). The root `Directory.Build.props/.targets` still apply to them because MSBuild searches parent folders. Don't add a `Directory.Build.*` file inside `Test/`. Coverage output still goes to `<root>/coverage/`.
- `{Project}.API.csproj` has `<UserSecretsId>{project}-api</UserSecretsId>`. `{Project}.AppHost.csproj` has `<UserSecretsId>{project}-apphost</UserSecretsId>`.
- No `InternalsVisibleTo`. Tests go through public types: `internal` entity configurations are covered through the DbContext, and `internal` mappers through their service.
- **Visual Studio must show no diagnostics either.** `.editorconfig` code-style rules (`IDE…`) appear in the IDE as warnings but are not enforced by a plain `dotnet build`. The verification therefore also builds with `dotnet build -p:EnforceCodeStyleInBuild=true --no-incremental` (0 warnings; `--no-incremental` because an incremental build skips the analyzers; test projects keep `GenerateDocumentationFile` on, otherwise the SDK fails them with `EnableGenerateDocumentationFile` because IDE0005 needs it); fix the code, never loosen a rule to pass. Interface members carry no accessibility modifier (`dotnet_style_require_accessibility_modifiers = for_non_interface_members`).
- Never suppress a warning with `NoWarn` or `#pragma` except `CS1591` (global) and `ASPIRE010` + `ASPIRECOMPUTE001` (AppHost, rule 07). Fix the cause instead.
