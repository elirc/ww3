# Concepts: composite identity

A country rule’s identity is not merely its row ID. The schema says one tenant may have one rule key for one country at one effective start. `tenantId`, `countryCode`, `ruleKey`, and `effectiveFrom` therefore form a version identity. `ruleValue`, `effectiveTo`, and `isActive` are mutable attributes of that version. The repository must encode this distinction or repeated configuration writes become accidental failures.

The former `create` operation always requested a new row. On first write that was fine; on a repeated write it collided with the unique constraint. The replacement `upsert` chooses the existing row by the composite selector and applies only the mutable update map. This is a CRUD correction with a clear ownership boundary: tenant is part of the selector and create payload, while the service remains responsible for deciding whether the caller can write.

| input facet | selector | update |
|---|---|---|
| tenant | yes | no |
| country/rule/start | yes | no |
| value/end/active | no | yes |

The design does not claim idempotency for two concurrent requests beyond the database’s unique/upsert behavior, nor does it migrate existing data. Students should ask whether moving effectiveFrom should create a new version. Under this contract it should, because changing it changes identity.
