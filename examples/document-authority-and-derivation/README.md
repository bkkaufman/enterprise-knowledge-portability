# Document Authority And Derivation Example

This example shows how portable enterprise knowledge can distinguish an authoritative policy record from exports, verified copies, obsolete copies, AI generated summaries, and generated operating procedures.

The documents refer to two versions of the access review policy in the [policy and controls example](../policy-and-controls/README.md).

## Why This Matters

The latest file is not always authoritative. It may be a generated summary, a draft procedure, or a recently copied obsolete document.

The most retrieved file is not always authoritative. Retrieval rank shows match quality, not governance authority.

The most detailed file is not always authoritative. A generated procedure may contain more steps than the policy, but it cannot govern operational execution until the required authority approves it for that use.

## Files

- [artifacts/approved-policy-export.json](artifacts/approved-policy-export.json) describes the approved export of the active policy.
- [artifacts/verified-policy-copy.json](artifacts/verified-policy-copy.json) describes a collaboration repository copy verified as an exact copy.
- [artifacts/obsolete-policy-copy.json](artifacts/obsolete-policy-copy.json) describes a copy of the superseded policy version.
- [artifacts/ai-generated-policy-summary.json](artifacts/ai-generated-policy-summary.json) describes a non-authoritative generated summary.
- [artifacts/generated-operating-procedure.json](artifacts/generated-operating-procedure.json) describes a generated procedure awaiting approval.
- [relationships/artifact-lineage.json](relationships/artifact-lineage.json) contains first-class lineage relationships.

## Schema Decision

This example uses [../../schemas/document-artifact.schema.json](../../schemas/document-artifact.schema.json) instead of composing the full common knowledge object envelope. Document artifacts need stable identity, role, lifecycle, authority status, provenance, permissions, verification, storage, lineage, and fingerprints. They do not always need policy/control fields such as assertions, evidence arrays, jurisdictions, or obligations.

The artifact schema reuses the repository's synthetic identifier and URI definitions from [../../schemas/knowledge-object.schema.json](../../schemas/knowledge-object.schema.json). The relationship vocabulary is shared with [../../schemas/relationship.schema.json](../../schemas/relationship.schema.json) so embedded artifact links and first-class relationship records use the same names.

## Lineage

Arrows follow relationship record direction.

```mermaid
flowchart TD
  export["Approved policy export<br/>artifact-approved-policy-export-synthetic"] -->|represents| active["Authoritative policy object<br/>policy-access-review-v2-synthetic"]
  export -->|exported_from| active
  verified["Verified collaboration copy<br/>artifact-verified-policy-copy-synthetic"] -->|exact_copy_of| export
  verified -->|represents| active
  summary["AI generated summary<br/>artifact-ai-generated-policy-summary-synthetic"] -->|summarizes / derived_from| export
  procedure["Generated operating procedure<br/>artifact-generated-operating-procedure-synthetic"] -->|derived_from| summary
  active -->|supersedes| old["Superseded policy object<br/>policy-access-review-v1-synthetic"]
  obsolete["Obsolete collaboration copy<br/>artifact-obsolete-policy-copy-synthetic"] -->|represents| old
```

## Fingerprints

The approved export and verified copy both include this SHA-256 value:

```text
0a42f7a4ebb2d70a53e52d2a8ff49e7f3ce6083639ffc5a2d9ecd244305a028d
```

In this public example, the value is computed from the UTF-8 bytes of each file's `example_content` field. Matching hashes can verify byte-level identity for the content that was hashed.

Different hashes do not prove that two documents have different meaning. A format change, metadata change, or rendering change can alter bytes without changing the governed requirement. Semantic similarity can identify possible copies or derivatives, but neither similarity nor retrieval ranking establishes authority.

## Related Patterns

- [Document authority and derivation](../../patterns/document-authority-and-derivation.md)
- [Authoritative source](../../patterns/authoritative-source.md)
- [Versioning and supersession](../../patterns/versioning-and-supersession.md)
- [Permissions](../../patterns/permissions.md)
- [Conflict resolution](../../patterns/conflict-resolution.md)

## Limits

This example is synthetic and vendor neutral. It does not model a real company, regulator, policy system, approval workflow, production document repository, or operating control. It does not claim that the model determines factual truth. An organization must define the authority and governance rules; portable records preserve and expose those rules for downstream systems.
