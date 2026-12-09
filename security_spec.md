# Security Specification & Payload-First TDD

## 1. Data Invariants
1. Every document in `/lostItems/{itemId}` MUST belong to an authenticated, email-verified user (`ownerId == request.auth.uid`).
2. Newly created lost items MUST initialize with `status == '보관중'` and MUST NOT contain `returnedAt`.
3. `ownerId` and `createdAt` are immutable after document creation.
4. State transitions are strictly one-way (`'보관중'` -> `'반환 완료'`). Once `'반환 완료'`, the record is terminal and cannot be modified.
5. All timestamp fields (`createdAt`, `updatedAt`, `returnedAt`) MUST equal `request.time`.
6. All string fields (`itemName`, `category`, `foundLocation`, `ownerId`) and document IDs (`itemId`) MUST enforce strict length bounds and disallow shadow fields.

## 2. The "Dirty Dozen" Attack Payloads
1. **Unauthenticated Create**: Create `/lostItems/item1` with `request.auth == null` -> `PERMISSION_DENIED`.
2. **Unverified Email Create**: Create `/lostItems/item1` with `email_verified: false` -> `PERMISSION_DENIED`.
3. **Identity Spoofing**: Create `/lostItems/item1` with `ownerId: "victim-uid"` != `request.auth.uid` -> `PERMISSION_DENIED`.
4. **Shadow Field Injection (Create)**: Create `/lostItems/item1` with extra field `isAdmin: true` -> `PERMISSION_DENIED`.
5. **State Shortcutting (Create)**: Create `/lostItems/item1` with initial `status: "반환 완료"` -> `PERMISSION_DENIED`.
6. **Client-Forged Timestamp**: Create `/lostItems/item1` with `createdAt` != `request.time` -> `PERMISSION_DENIED`.
7. **Resource Exhaustion / 1MB String**: Create `/lostItems/item1` with `itemName` length > 120 chars -> `PERMISSION_DENIED`.
8. **ID Poisoning**: Create `/lostItems/invalid$id!` failing `^[a-zA-Z0-9_\-]+$` -> `PERMISSION_DENIED`.
9. **Cross-User Read/List**: User B attempts `get` or `list` on User A's `/lostItems` -> `PERMISSION_DENIED`.
10. **Shadow Field Update**: Update `/lostItems/item1` changing `itemName` or injecting `extraField: 1` -> `PERMISSION_DENIED`.
11. **Terminal State Revert**: Update `/lostItems/item1` where `existing().status == '반환 완료'` back to `'보관중'` -> `PERMISSION_DENIED`.
12. **Owner Hijack Update**: Update `/lostItems/item1` attempting to mutate `ownerId` or `createdAt` -> `PERMISSION_DENIED`.
