# System design for management of metadata updates

How are metadata updates such as fixes, data model changes, and access changes managed after ingestion?

Below, you can find a diagram that illustrates the flow of data and metadata through the system. Each arrow defines the direction in which data flows from a component to the other to the other. (ex. vestibulum queries a database and the database sends some data, hence the arrows goes from database to the service that queries it). 

**Legenda:**

Thick edges qualified as 'updates' indicate this step involves **manual approval and verification**

Dotted edges indicate steps in which metadata changes propagate to further components, these should be triggered in some ways.

Cylinders are databases

parallelograms are services (codebases to be implemented, possibly APIs)

Orange rectangles are storage components. 

```mermaid
graph LR
    C["NAS"] -.->|"replicates"| S["S3"]
    C -.->|"replicates"| D["Tapes"]
    C --> E[/metadatabeheer/]
    E ==>|"updates"| C
    B[("TriplyDB")] -.-> F[("Elasticsearch")]
    E ==>|updates| B
    B -.-> G[("Policy\nAttribute store")]
    G --> H[/vestibulum/]
    F --> H
    S --> H
    H <--> I["Valeros"]


style B fill:#bf95d0,color:#fff
style E fill:#88c398,color:#fff
style F fill:#bf95d0,color:#fff
style G fill:#bf95d0,color:#fff
style H fill:#88c398,color:#fff
style C fill:#ea8c2f,color:#fff
style S fill:#ffb366,color:#fff
style D fill:#ffb366,color:#fff
```

The idea behind the **metadatabeheer** component is to **centralize** how metadata are modified and how these modifications propagate through the system from a unique source of truth to guarantee consistency.

> **consistency**:<br>
Every published object has a known metadata revision; updates propagate within a defined time; incomplete updates are visible and recoverable; restrictions are never weakened accidentally during propagation.

**metadatabeheer** should issue *versioned* and *logged* metadata updates. This way, even if the update doesn't immediately propagate through the entire system, it remains known in which components the update is still pending.

### some workflow requirements for metadatabeheer

1. **One accepted, versioned metadata release** preserved on the NAS
2. **A durable change journal** coordinating TriplyDB, ES, Policy, and replication
3. **Explicit downstreams refreshes**, rather than assuming the consumers component notice changes
4. **Safety-first restriction transition**
5. **Independent reconciliation** to detect drift and incomplete changes

#### Open questions
- Who edits metadata, and with what interface? Archivists editing forms, developers running scripts, or - direct SPARQL updates?
- What is the update unit? One object, a dossier and its descendants, or an entire collection?
- How quickly must a new restriction take effect? Immediately, within minutes, or after approval?
- Can you currently make an already-public object inaccessible through both S3 and the CDN?
- Does NAS retain metadata revision history, or do updates overwrite sidecars?

# Safety-first restriction transitions

AI suggested that managing restrictions should have a different workflow than regular metadata updates. This would avoid waiting for changes to propagate while S3 still serves the content. Additionally, restrictions may expire silently because the end date passes, so this update would not be triggered by metadata changes, only a change of policy code in the Attribute store and S3 are needed.

Although I don't want to get into this detail level at the current state, I simply want to record here what AI suggested as possible workflow, to be revised later.

5 steps were suggested to handle dangerous transitions:

> An object is publicly accessible now, but an approved metadata change says it must become restricted.

Updating the metadata alone does not revoke access. The old permissions, cached copies, search results, and generated derivatives may still exist.

**The temporary hold is a safety mechanism while these systems catch up.** It deliberately favours temporary unavailability over unintended disclosure.

## Example

Suppose a building dossier contains a scan that was public, but an archivist discovers personal information.

Its current state might be:

```text
TriplyDB:    public
Policy DB:   category 0 — public
S3/CDN:      publicly readable
ES:          searchable, possibly with extracted text
Cantaloupe:  cached image tiles
```

You want the final state to restrict the scan, possibly its extracted text and derivatives too. The correct scope depends on your metadata policy.

Here is what each step means.

## 1. Install a temporary deny/hold in the serving path

A hold means:

> “Regardless of the ordinary classification, do not serve this resource until this change is complete.”

Conceptually, the resolver evaluates:

```text
Is there an active hold?
    Yes → deny temporarily
    No  → evaluate the normal policy and user context
```

The hold must take precedence over an old “public” category or a valid user token.

### What information does the hold contain?

For example:

```text
change_id:       change-123
scope:           dossier URI or document URI
reason:          restriction update in progress
created_by:      authorized operator
status:          active
```

This is operational state—not necessarily a permanent archival restriction. It belongs in a durable, access-controlled part of your change-management/access infrastructure.

It should **not automatically expire into public access** if the workflow fails. Instead, alert an operator about an unresolved hold.

### Important limitation in your architecture

**A resolver hold only blocks requests that pass through the resolver.**

If a public object can be fetched directly from S3 or the CDN, someone can bypass the hold using its existing URL. Similarly, a Cantaloupe request might use cached tiles without asking the resolver.

Therefore, for your architecture, step 1 is not sufficient by itself. You need to identify which systems can actually prevent delivery on every relevant route.

Possible mechanisms include:

- a resolver hold;
- an edge/CDN blocking rule for the affected paths;
- an authorization check before serving cached IIIF content;
- temporary withdrawal of a public publication route.

These are design alternatives; I have not verified which your SCALIA/CDN deployment supports.

**Until the public delivery routes are blocked, the object is not contained.** Steps 1 and 2 are closely connected, and their exact order depends on your infrastructure.

## 2. Remove public storage access and invalidate relevant caches

Now stop serving the object without authorization.

### Separate preservation from publication

You normally do **not** remove the preserved object from NAS, S3, or tapes. You change who can retrieve the online copy.

For example:

```text
Preserved S3 object: still exists
Anonymous retrieval: denied
Authorized retrieval: possible through the controlled route
```

The mechanism might involve bucket policies, object permissions, or the configuration of a separate publication layer. That depends on your S3 service.

A public-to-restricted transition should be an **explicit publication operation**, not simply a side effect you hope NAS replication will perform. Replicating a changed sidecar does not necessarily change S3 permissions.

### Why invalidate caches?

Imagine this sequence:

```text
Yesterday:
Browser → CDN → S3
              CDN caches the public scan

Today:
S3 now denies anonymous access
```

The CDN might still return yesterday’s cached copy without contacting S3.

You therefore need to invalidate or block the affected cached resources, including relevant variants:

- original document;
- thumbnails and previews;
- IIIF tiles and image transformations;
- generated PDFs;
- OCR/ALTO files and snippets, where restricted;
- cached metadata responses containing restricted information.

**Purging once while the origin is still public can allow the cache to refill.** A safer approach is to block delivery at the edge first, if supported, then restrict the origin and purge cached copies.

Whether Cantaloupe’s internal cache must be purged depends on whether authorization is checked **before every cached response**. An internal cached copy is not inherently a leak; serving it without the required check is.

### Limits of revocation

You cannot reliably recall:

- copies people already downloaded;
- copies stored by external systems;
- browser-cached content already delivered;
- existing presigned URLs merely by changing the policy database.

Presigned URLs may remain usable until expiry unless a storage-level revocation mechanism blocks them. This is one reason to keep their lifetime short.

## 3. Update metadata and policy projections

Once delivery is contained, bring the system to its intended permanent state.

For your proposed `metadatabeheer` workflow:

| Component | Update |
|---|---|
| NAS | Preserve the accepted metadata revision with the restriction |
| TriplyDB | Apply that revision to the affected RDF |
| Policy DB | Derive the effective access category, scope, and conditions |
| Elasticsearch | Update discovery metadata and remove any content no longer permitted there |
| S3 sidecars | Replicate the accepted metadata revision |
| Publication layer | Configure the intended restricted access route |

Two distinctions matter here.

### A. A restriction on the file is not necessarily a restriction on all metadata

You may decide that the dossier’s title, dates, and existence remain public while the scan and personal names are restricted.

That policy must be explicit. Otherwise, a search result or snippet could reveal information removed from the scan’s public route.

For Elasticsearch, **setting a field to `index: false` is not access protection**. Its value can still be returned in `_source`. Protected content must be omitted from the public projection or protected by an appropriate access boundary.

Likewise, putting names in a separate RDF named graph is only protective if the dataset/query permissions prevent public access to that graph.

### B. Refreshing a projection must handle removal

An indexer that only adds or overwrites selected fields may leave old sensitive content behind.

The update contract must say, for example:

> “Replace this object’s public search document with the newly approved public representation, removing fields no longer allowed.”

The same concern applies to old triples, generated files, and cached responses.

Throughout this step, the temporary hold remains active.

## 4. Verify that direct URLs, derivatives, and service routes enforce the restriction

Verification means testing what a client can actually retrieve—not just checking that database fields look correct.

A useful test matrix is:

| Route | Anonymous caller | Appropriately authorized caller |
|---|---|---|
| Resolver | Denied or directed to the required access flow | Allowed according to policy |
| Direct S3 URL | Cannot retrieve restricted content | Usually still unavailable directly; use the controlled route |
| CDN URL | Cannot retrieve restricted content | Depends on the chosen serving design |
| Cantaloupe/IIIF | Cannot retrieve restricted tiles or previews | Allowed only through the protected flow |
| PDF/export service | Cannot generate or return restricted content | Allowed according to policy |
| Search/snippets | Only the approved public representation | Additional content only if supported and authorized |
| RDF endpoint/sidecars | No protected metadata exposed | Access according to metadata policy |

Test with:

- no token;
- an expired or invalid token;
- a valid token without the necessary scope;
- an appropriately scoped token.

Also test a URL that was requested **before** the restriction change. That helps detect stale caches.

A `403` from the resolver does not prove success if an old CDN URL still returns the scan. Conversely, an HTTP `200` login page is not necessarily a content leak: inspect whether the protected content is actually returned.

### Verification needs an explicit affected-resource set

For a single scan, that set might include:

```text
Document URI
S3 object key
Metadata sidecar
IIIF identifier and derived image routes
Thumbnail
Generated PDF
OCR/ALTO representation
Search document
```

You need a reliable way to derive this set from identifiers and relationships. Otherwise, the workflow may restrict the original while overlooking a derivative.

## 5. Complete the change

Only after the required updates and checks succeed should the workflow mark the change complete.

Completion means:

- the accepted metadata revision is preserved;
- TriplyDB and the policy projection reflect that revision;
- public storage/CDN access is blocked as required;
- affected discovery representations are updated;
- the permanent authorized-access route works;
- verification results are recorded.

Then remove the temporary hold.

**Removing the hold does not make the object public again.** It returns control to the permanent policy:

```text
During update:
    hold → temporary denial

After completion:
    no hold → evaluate category 2/3/etc. → enforce restricted access
```

If verification fails, keep the hold, record the failed destination, and retry or escalate. Do not restore public access merely to make the workflow appear complete.

Tape replication usually does not need to block this completion: tapes are not an online serving route. Their metadata revision and backup coverage should be tracked separately.

## What this means for your design

The workflow has three meaningful milestones:

```text
REQUESTED
    ↓
CONTAINED
All relevant public serving routes are blocked
    ↓
UPDATED
Metadata and projections reflect the approved revision
    ↓
VERIFIED / COMPLETE
Permanent enforcement works; temporary hold can be removed
```

**The critical question for your current system is:**

> If an archivist marks a public scan as restricted today, which component can stop both an old CDN URL and an old Cantaloupe URL from returning it?

If the answer is “none yet,” that is the first architectural gap to address. A hold table in `metadatabeheer` would track intent, but it would not by itself enforce the restriction.