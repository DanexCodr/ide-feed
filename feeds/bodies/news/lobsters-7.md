Proposals implemented for the next Go release, proposals accepted
    but not implemented yet, and proposals likely to be accepted soon.

[Implemented](https://antonz.org/go-proposals/#next)
[Accepted](https://antonz.org/go-proposals/#accepted)
[Likely accept](https://antonz.org/go-proposals/#likely-accept)
[Expand all](https://antonz.org/all/)

## Go 1.28 25 proposals

Already merged and almost certain to ship.

#### [Report missing Err calls after bufio.Scanner and sql.Rows loops](https://antonz.org/p/17747/)

#### [Add flag iterators](https://antonz.org/p/65675/)

#### [Add Grow to presize an existing map](https://antonz.org/p/81698/)

#### [Add text marshaling to HardwareAddr and IPMask](https://antonz.org/p/29678/)

#### [Add MustParse function that panics on invalid URLs](https://antonz.org/p/79946/)

#### [Add iterator versions of regexp FindAll methods and Split](https://antonz.org/p/61902/)

#### [Add a memory profile type](https://antonz.org/p/79179/)

#### [Restrict integer-to-string conversions to byte and rune](https://antonz.org/p/3939/)

#### [Add sharded Counter type for scalable concurrent counting](https://antonz.org/p/80645/)

#### [Add Subtest to run a subtest in a synctest bubble](https://antonz.org/p/77320/)

#### [Stop converting plain quotes to smart quotes in doc comments](https://antonz.org/p/76975/)

#### [Deprecate the unused ImportDirectory type](https://antonz.org/p/81594/)

#### [Move analysis framework types into the standard library](https://antonz.org/p/82465/)

#### [Deprecate ArchChar](https://antonz.org/p/75129/)

#### [Add deprecated ResolveFile to apply object resolution after parsing](https://antonz.org/p/79802/)

#### [Add CommonUnderlying function to report a type's shared underlying type](https://antonz.org/p/60994/)

#### [Add StrictlyComparable function](https://antonz.org/p/72059/)

#### [Add NewTypeParamList and NewTypeList constructors](https://antonz.org/p/79603/)

#### [Add Scope.Objects iterator](https://antonz.org/p/80449/)

#### [Add FMA32 for single-precision fused multiply-add](https://antonz.org/p/82653/)

#### [Mark DNSConfigError as deprecated](https://antonz.org/p/63118/)

#### [Add Server.HandleRequest to apply server processing to external requests](https://antonz.org/p/77441/)

#### [Add MethodQuery constant for the HTTP QUERY method](https://antonz.org/p/80058/)

#### [Add Landlock sandboxing and NoNewPrivs to SysProcAttr on Linux](https://antonz.org/p/68595/)

## Accepted 22 proposals

Accepted, not implemented yet. Most land in the next one or two releases.

#### [Support expectations for related information in want comments](https://antonz.org/p/75800/)

#### [Add sorted Map and Set types ordered by key (experimental)](https://antonz.org/p/60630/)

#### [Add generic collection packages (experimental)](https://antonz.org/p/80590/)

#### [Add generic Set with custom hashing and equality (experimental)](https://antonz.org/p/80584/)

#### [Add Deprecated function to parse deprecation notices in doc comments](https://antonz.org/p/80118/)

#### [Add generic Map with custom hashing and equality (experimental)](https://antonz.org/p/69559/)

#### [Add a generic Set type (experimental)](https://antonz.org/p/69230/)

#### [Separate compiler export data from the format used by tools](https://antonz.org/p/79427/)

#### [Deprecate and remove execabs in favor of os/exec](https://antonz.org/p/64047/)

#### [Add goroutine labels identifying the running test](https://antonz.org/p/75047/)

#### [Add a unified SignerV2 API to the ssh package](https://antonz.org/p/74424/)

#### [Add new options to Windows SysProcAttr](https://antonz.org/p/80415/)

#### [Make Transport.CancelRequest a no-op](https://antonz.org/p/79040/)

#### [Add atomic Max and Min operations](https://antonz.org/p/63999/)

#### [Allow documentation examples with any function signature](https://antonz.org/p/79808/)

#### [Add Same function to report whether two maps are identical](https://antonz.org/p/78456/)

#### [Set vcs.modified only when changes affect the build](https://antonz.org/p/77897/)

#### [Define a policy for deprecating and removing GODEBUG settings](https://antonz.org/p/76163/)

#### [Disallow the bare ... package pattern in module mode](https://antonz.org/p/78387/)

#### [Add portable, vector-size agnostic simd package (experimental)](https://antonz.org/p/78902/)

#### [Allow QUIC to use a tls.Config with MinVersion below TLS 1.3](https://antonz.org/p/77631/)

#### [Add GoMod, Dir, and other module fields to analysis.Module](https://antonz.org/p/73878/)

## Likely accept 4 proposals

In the final comment period: expected to be accepted unless new concerns come up.

#### [Add named security profiles to tls.Config](https://antonz.org/p/79043/)

#### [Add explicit query parsing and parsing limits](https://antonz.org/p/82173/)

#### [Graduate simd and simd/archsimd out of GOEXPERIMENT](https://antonz.org/p/83009/)

#### [Check server certificates against a local UPKI revocation cache](https://antonz.org/p/82402/)

## Email digest

Weekly digest of accepted and implemented proposals, sent to the email group.
        [Join the group](https://groups.google.com/g/go-proposals)
        (requires a Google account) or send an email to
        [subscribe](mailto:go-proposals+subscribe@googlegroups.com).