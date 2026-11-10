# PowerShell selector forwarding

Investigation #106 reproduced model-selector loss before npm JavaScript or AP
on PowerShell Core 7.6.9 / npm 11.19.0 / Node 24.20.0. A wrapper invoking
`npx ... @args` through npx.ps1 lost forwarded arguments; `npx.cmd ... @args`
and named-array splatting preserved them. Direct literal invocation also worked.

See the [minimal reproduction and tested wrapper](https://github.com/guisam/Agent-Profiles/blob/docs/106-powershell-forwarding/docs/powershell-selector-forwarding.md)
in [PR #108](https://github.com/guisam/Agent-Profiles/pull/108), proposed documentation
patch 0.23.3. Other shim versions are unverified. Windows PowerShell 5.1 was
blocked by execution policy, which was not bypassed.

A complete end marker does not prove correct selection: the affected wrapper
returned baseline 1.0.0 with a complete marker. Verify model, role, selected rule,
version and digest. No AP runtime, global shim or execution-policy change was made.
No YAML, lock, store or bootstrap migration is required. npm was not published.
