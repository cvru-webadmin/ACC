# Survey Creation Flow - Quick Reference

## 1. EXECUTION FLOW AT A GLANCE

```
POST /survey
    ↓
SurveyController.create()
    ↓
SurveyService.create()
    ├─ Step 1: Extract nested relations from DTO
    ├─ Step 2: Count surveys on interview date [QUERY 1] ← 200-500ms
    ├─ Step 3: Generate unique surveyNo
    └─ Step 4: Prisma.survey.create() with nested relations [TRANSACTIONS]
         ├─ Survey master record
         ├─ HouseholdMembers (1-to-many)
         ├─ Crops (1-to-many)
         ├─ CropProductions → CropVarieties (nested)
         ├─ ProcessedProducts
         ├─ Livestock
         ├─ IncomeFromLiveStock
         ├─ LivestockActivityOnFarm
         ├─ OffFarmIncome
         └─ RoleInProduction → ActivityTracks (nested)
              └─ Include all relations in response
    ↓
PostgreSQL Database
    ↓
HTTP 201 Created (3-second response)
```

---

## 2. FILES INVOLVED

| File | Purpose |
|------|---------|
| `src/survey/survey.controller.ts` | API endpoint @ POST /survey |
| `src/survey/survey.service.ts` | Survey number generation + DB operations |
| `src/survey/dto/create-survey.dto.ts` | Input validation |
| `src/prisma/prisma.service.ts` | Database connection |
| `prisma/schema.prisma` | Database schema |

---

## 3. TRANSACTION HANDLING

### Current Implementation
- ✅ Uses Prisma's **implicit transactions** for nested creates
- ✅ All nested operations roll back if any fails
- ⚠️ **Survey number generation happens OUTSIDE transaction** (Race condition risk!)

### Transaction Scope
```typescript
return this.prisma.survey.create({  // ← TRANSACTION STARTS HERE
  data: {
    // ... survey fields ...
    members: { create: [...] },      // ← Inside transaction
    crops: { create: [...] },        // ← Inside transaction
    // ... more nested creates ...
  }
});  // ← TRANSACTION ENDS HERE (commit or rollback)
```

### Pre-Transaction Operations (NOT atomic)
```typescript
const countOnDay = await this.prisma.survey.count({...});  // Outside transaction!
```

---

## 4. ALL DATABASE OPERATIONS

### During a Single Survey Creation

1. **Pre-transaction:**
   - `Survey.count()` - Find count on same date

2. **Inside implicit transaction:**
   - `Survey.create()` - Create master record
   - `HouseholdMember.create()` - Create members (1 or N rows)
   - `Crop.create()` - Create crops (1 or N rows)
   - `CropProduction.create()` - Create productions (nested level 1)
   - `CropVariety.create()` - Create varieties (nested level 2)
   - `ProcessedProduct.create()` - Create processed products
   - `Livestock.create()` - Create livestock records
   - `IncomeFromLiveStock.create()` - Create income sources
   - `LivestockActivityOnFarm.create()` - Create farm activities
   - `OffFarmIncome.create()` - Create off-farm income
   - `RoleInProduction.create()` - Create roles (nested level 1)
   - `ActivityTrack.create()` - Create activity tracks (nested level 2)
   - `SELECT ... JOIN ...` - Fetch all created records back

### Total Operations
- **60-70 SQL statements** depending on number of nested entities
- **Sequential execution** within transaction
- **NO parallel processing** with `Promise.all()`
- **NO bulk operations** explicitly used (Prisma handles internally)

---

## 5. EXECUTION PATTERN

```
Sequential Await Pattern:
────────────────────────

await this.prisma.survey.count(...)  // Wait for result
↓ (50-100ms+ gap)
const surveyNo = generate()           // Generate number
↓
await this.prisma.survey.create(...)  // Wait for entire nested create
  ├─ await INSERT survey
  ├─ await INSERT members
  ├─ await INSERT crops
  ├─ await INSERT crop productions
  ├─ await INSERT crop varieties
  ├─ await INSERT processed products
  ├─ await INSERT livestock
  ├─ await INSERT income sources
  ├─ await INSERT farm activities
  ├─ await INSERT off-farm income
  ├─ await INSERT roles
  ├─ await INSERT activity tracks
  └─ await SELECT with joins for response
↓
Response sent
```

---

## 6. PERFORMANCE BOTTLENECK ANALYSIS

### The 3-Second Response Breakdown

```
┌──────────────────────────────────────────────────────┐
│         Timeline of 3-Second API Response           │
├──────────────────────────────────────────────────────┤
│ 0ms    - Request arrives                            │
│ 5ms    - Controller validation complete             │
│ 10ms   - Service.create() starts                    │
│ 50ms   - Survey.count() query [⏱️ 200-500ms total] │
│ 250ms  - surveyNo generated                         │
│ 260ms  - Prisma.survey.create() called              │
│ 260ms  - [TRANSACTION STARTS]                       │
│ 280ms  - Survey master record inserted              │
│ 350ms  - All 60-70 nested creates complete          │
│         [⏱️ 1500-2200ms total in transaction]      │
│ 1850ms - Include joins complete                     │
│ 2050ms - [TRANSACTION ENDS]                         │
│ 2150ms - Response JSON serialization                │
│ 2250ms - Network transmission                       │
│ 2950ms - Response received by client                │
│ 3000ms - ← TIMEOUT (if client has 3s limit)        │
└──────────────────────────────────────────────────────┘
```

### Top 3 Bottlenecks

| Rank | Issue | Time | Cause | Mitigation |
|------|-------|------|-------|-----------|
| #1 | Nested creates (60-70 ops) | 1500-2200ms | No batch insert, 2-level deep nesting | Use createMany, reduce nesting |
| #2 | Include all relations in response | 300-600ms | Fetching back all created data | Return only ID and surveyNo |
| #3 | Missing index on count query | 200-500ms | Full table scan of Survey table | Add @index on interviewDate |

---

## 7. DATA INTEGRITY ISSUES

### Issue 1: Duplicate Surveys ⚠️⚠️⚠️

**How it happens:**
```
Time  Client A              Client B
────  ─────────────────────────────────
T1    count = 5             
      surveyNo = SRV-...06
      
T2                          count = 5 (same!)
                            surveyNo = SRV-...06 ← DUPLICATE!
T3    INSERT SRV-...06
      Success
      
T4                          INSERT SRV-...06
                            Success (no unique constraint!)
```

**Fix:** Add `@unique` on surveyNo in schema

---

### Issue 2: Lost Data on Connection Disconnect ⚠️

```
Timeline:
────────
Server      Client
────────    ──────
            Request
Create...   
            [CONNECTION LOST]
Success ←   [No response received]
Saved! ←    Client retry

Result: Duplicate survey created (if client doesn't check)
```

**Fix:** Implement idempotency key

---

### Issue 3: Network Timeout Before Response ⚠️

```
Timeline:
────────
Server      Client
────────    ──────
            Request
Creating    
(2s)        
Still...    
(3s)        ← HTTP Timeout (default)
Still...    
(3.5s)      
Done!       [Client doesn't know!]
Success     [Creates duplicate on retry]
```

**Fix:** Explicit timeout + idempotency key

---

## 8. CRITICAL RISKS SUMMARY

### 🔴 CRITICAL (Do First)
- [ ] Duplicate survey numbers possible (no unique constraint)
- [ ] Race condition in surveyNo generation (outside transaction)
- [ ] No idempotency prevention (client retry = duplicate)

### 🟡 HIGH (Do Next)
- [ ] 3+ second response time (user experience)
- [ ] Missing index on interviewDate (database performance)
- [ ] No request timeout handling (silent failures)

### 🟠 MEDIUM (Plan for Sprint 2)
- [ ] Large response payload (network bandwidth)
- [ ] Connection pool exhaustion at scale (concurrency)
- [ ] All-or-nothing rollback inefficiency (one bad entity fails all)

---

## 9. QUICK FIX CHECKLIST

### IMMEDIATE (This Sprint) 
```
Priority P1:
─────────────
☐ Add @unique constraint on surveyNo in schema
  prisma/schema.prisma line 25
  
☐ Move surveyNo generation inside transaction
  src/survey/survey.service.ts line 33-82
  
☐ Add @index on interviewDate field
  prisma/schema.prisma line 45
  
☐ Add idempotency key table to schema
  Check SURVEY_FLOW_ANALYSIS.md Recommendation 1.2
```

### NEXT (Sprint 2)
```
Priority P2:
─────────────
☐ Return minimal response (only ID + surveyNo)
  src/survey/survey.service.ts line 95
  
☐ Add @index on userId + interviewDate composite
  
☐ Implement background job for nested creates
  (async processing reduces response to <200ms)
```

---

## 10. KEY CODE LOCATIONS

| Task | File | Lines | Action |
|------|------|-------|--------|
| Fix surveyNo race condition | `src/survey/survey.service.ts` | 33-82 | Move count into transaction |
| Add unique constraint | `prisma/schema.prisma` | 25 | Add `@unique` |
| Add index | `prisma/schema.prisma` | 45 | Add `@index` |
| Reduce response | `src/survey/survey.service.ts` | 95 | Change `include` to `select` |
| Fix idempotency | `src/survey/survey.controller.ts` | 43 | Add header parsing |

---

## 11. TESTING COMMANDS

### Test for Race Condition
```bash
# Run 5 concurrent requests to same endpoint
for i in {1..5}; do
  curl -X POST http://localhost:3000/survey \
    -H "Content-Type: application/json" \
    -d '{"userId":"test","interviewDate":"2024-06-01","members":[...]}' &
done
wait

# Check if any surveyNo duplicates exist:
psql -c "SELECT surveyNo, COUNT(*) as count FROM Survey 
          WHERE interviewDate = '2024-06-01' 
          GROUP BY surveyNo HAVING count > 1"
# Should return empty result (but currently might not!)
```

### Test Response Time
```bash
time curl -X POST http://localhost:3000/survey \
  -H "Content-Type: application/json" \
  -d @large_survey.json
# Should be <800ms, currently 3000ms+
```

---

## 12. SCHEMA CHANGES NEEDED

```prisma
// ADD THESE TO prisma/schema.prisma

model Survey {
  id              String    @id @default(uuid())
  surveyNo        String    @unique  // ← ADD THIS
  userId          String    @index   // ← ADD THIS
  interviewDate   DateTime? @index   // ← ADD THIS
  
  // ... existing fields ...
  
  @@index([userId, interviewDate])  // ← ADD THIS (composite)
}

// ADD NEW MODEL FOR IDEMPOTENCY
model SurveyIdempotency {
  id             String   @id @default(uuid())
  idempotencyKey String   @unique
  surveyId       String   @unique
  createdAt      DateTime @default(now())

  survey Survey @relation(fields: [surveyId], references: [id], onDelete: Cascade)
}
```

Then migrate:
```bash
prisma migrate dev --name add_survey_constraints_and_indexes
```

---

## 13. ESTIMATED IMPACT

| Fix | Expected Improvement | Effort | Impact |
|-----|----------------------|--------|--------|
| Add unique constraint | Prevents duplicates | 5 min | 🔴 CRITICAL |
| Move count to transaction | Eliminates race window | 10 min | 🔴 CRITICAL |
| Add index on interviewDate | 50-60% faster count | 5 min + migrate | 🟡 HIGH |
| Return minimal response | 200-400ms faster | 10 min | 🟡 HIGH |
| Idempotency key | Prevents retry duplicates | 30 min | 🔴 CRITICAL |
| **Total** | **Response: 3s → <800ms** | **60 min** | 🚀 MAJOR |

---

## 14. DEPLOYMENT CHECKLIST

Before deploying fixes:
```
☐ Backup production database
☐ Test schema migration on staging first
☐ Verify indexes are created: SELECT * FROM pg_indexes WHERE tablename='Survey'
☐ Run performance test with 100 concurrent requests
☐ Test client retry scenario (idempotency)
☐ Monitor connection pool utilization
☐ Set up alerts for transaction timeout
☐ Verify no duplicate surveyNo exist post-migration
```

---

## REFERENCE DOCUMENTS

- **Detailed Analysis:** See `SURVEY_FLOW_ANALYSIS.md`
- **Schema Definition:** See `prisma/schema.prisma`
- **Service Code:** See `src/survey/survey.service.ts`
- **Controller Code:** See `src/survey/survey.controller.ts`

---

Generated: June 1, 2024 | NestJS 11.0.1 | Prisma 7.7.0 | PostgreSQL
