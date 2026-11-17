*Akzin.Crm.Linq* is an improved Linq provider for Microsoft CRM, with many additional features over the Microsoft CRM SDK's Linq Provider.

Documentation and news: <https://akzin.com/>. Install the package from
[NuGet](https://www.nuget.org/packages/Akzin.Crm.Linq/):

```
PM> Install-Package Akzin.Crm.Linq
```

Quick Start
===========

```
using Akzin.Crm.Linq;

IOrganizationService crm = CreateCrmContext();

var q = from c in crm.Query<Contact>()
    join acc in crm.Query<Account>() on c.ParentCustomerId.Id equals acc.AccountId
    where acc.Name == "Akzin.com"
    select new { a = acc, c };

var listOfAccountsAndContacts = q.ToList();
```

Supported features (infinite list)
========

- Early-bound and late-bound support
- Outer left joins (SDK Linq goes only one level deep)
- Count
- Paging
- Returns more than 5000 records
- ...

Examples
=======

Filter on Enum equivalents of `OptionSetValue`
```
from a in crm.Query<Account>()
where a.StatusCodeEnum == AccountStatuscode.Active
select a;
```

Return Enum values in anonymous types
```
from a in crm.Query<Account>()
select new { a.Name, a.StatusCodeEnum };
```

Join two tables and return the second one
```
from c in crm.Query<Contact>()
join acc in crm.Query<Account>() on c.ParentCustomerId.Id equals acc.AccountId
select acc;
```

Use Any
```
var q = from c in crm.Query<Contact>()
    where a.StatusCodeEnum == AccountStatuscode.Active
    select acc;

var any = q.Any();
```

...

## Builds

The provider builds into two DLLs, depending on which SDK it is built against
(one project, `Akzin.Crm.Linq.MultiTarget.csproj`, builds both):

| Target | SDK dependency | Use |
| --- | --- | --- |
| `net462` | Microsoft.CrmSdk.CoreAssemblies | Dataverse plugins (sandbox); consumed via ILMerge, see below |
| `net8.0` | Microsoft.PowerPlatform.Dataverse.Client | code outside CRM (services, consoles, integrations) |

Both are attached to GitHub releases (and to CI artifacts on every build).

Consume with a plain `ProjectReference` to `Akzin.Crm.Linq.MultiTarget.csproj`;
NuGet resolves the flavor that matches your project's target framework.

### ILMerge for plugin code

A sandboxed plugin assembly must be a single strong-named assembly that only relies
on platform-provided binaries (`Microsoft.Xrm.Sdk`). When your plugin references this
provider, merge it into the plugin assembly:

```bat
ilmerge /target:dll /out:MyPlugin.merged.dll /ndebug
        /keyfile:key.snk
        /internalize:exclude.txt
        bin\Release\MyPlugin.dll bin\Release\Akzin.Crm.Linq.dll
```

- never merge `Microsoft.Xrm.Sdk.dll` — the platform provides it in the sandbox
- `/internalize` makes merged types `internal`; `exclude.txt` (`Akzin.*`) keeps the
  public provider API available to your plugin code
- `/keyfile`: plugin assemblies must be strong-named
- re.linq is compiled into the provider assembly (`ThirdParty\Relinq` sources);
  there is no separate `Remotion.Linq.dll`
- after a code change, re-register the assembly instead of updating its content in
  place — the sandbox caches the old binary

## Feature Request and Contribution

Feature Requests should be posted on GitHub (or email: to@fik.email). When requesting a feature, try to provide example code.

You could also checkout the code and implement the feature yourself. Your contribution using pull requests, is much appreciated.

License
=======

The *Akzin.Crm.Linq* project is licensed under the *Apache Software License 2.0*.
Copyright 2018 and onwards Akzin.com.

The full license text is in [LICENSE](LICENSE). The attributions and third-party
notices are in [NOTICE](NOTICE).

This project contains work from [Relinq](https://github.com/re-motion/Relinq),
also under the Apache 2.0 license; its license text is kept in
`Akzin.Crm.Linq/ThirdParty/Relinq/LICENSE.txt`.
