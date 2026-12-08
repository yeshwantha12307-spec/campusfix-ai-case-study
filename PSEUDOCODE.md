# Core Engineering Pseudocode — CampusFix AI

Plain-language algorithmic blueprints capturing the primary security, AI vision, evolutionary scheduling, storage governance, and synchronization flows in **CampusFix AI**.

---

## 1. Two-Portal Domain RBAC & Session Resolution

```text
FUNCTION resolveSessionAndRole(request):
    // 1. Validate institutional identity from Supabase SSR Auth or HMAC fallback cookie
    authUser = fetchSupabaseSessionUser(request)
    IF authUser IS NULL:
        hmacPayload = verifyHmacSha256Cookie(request, SESSION_SECRET)
        IF hmacPayload IS NULL OR hmacPayload.expired:
            RETURN Unauthorized(401)
        email = normalizeLower(hmacPayload.email)
    ELSE:
        email = normalizeLower(authUser.email)

    // 2. Enforce strict @mamcet.com domain boundary
    IF NOT emailMatchesPattern(email, "^[a-zA-Z0-9._%+-]+@mamcet\\.com$"):
        RETURN Forbidden("Only verified @mamcet.com accounts are allowed")

    // 3. Single-Admin Allowlist prevents privilege escalation
    IF email IN ADMIN_EMAILS:
        role = "ADMIN"          // Stored as "IT_ADMIN" in public.users
    ELSE:
        localPart = split(email, "@")[0]
        IF explicitDbRole IN ["FACULTY", "STUDENT"]:
            role = explicitDbRole
        ELSE IF containsDigit(localPart):
            role = "STUDENT"    // Batch-coded email e.g. name.it24@mamcet.com
        ELSE:
            role = "FACULTY"

    // 4. Enforce 2-Portal navigation guard
    IF routeStartsWith("/admin") OR routeStartsWith("/api/admin"):
        IF role != "ADMIN": RETURN Redirect("/dashboard") OR Forbidden(403)
    IF routeStartsWith("/dashboard") AND role == "ADMIN":
        RETURN Redirect("/admin")

    RETURN { userId, email, role }
```

---

## 2. Gemini Vision Photo Auto-Fill & Domain-Prioritized Fallback

```text
FUNCTION analyzeUploadedComplaintPhoto(imageBlob, context):
    // Step 1: Validate image size (<= 5MB) and allowed format (JPEG / PNG / WebP)
    IF imageBlob.size > 5MB OR imageBlob.mimeType NOT IN ALLOWED_IMAGES:
        RETURN BadRequest(400)

    // Step 2: Attempt Gemini Vision Multimodal Inspection when API key exists
    IF GEMINI_API_KEY IS CONFIGURED:
        prompt = BUILD_INSPECTION_PROMPT(
            instructions = "Inspect visible physical/technical hazard alongside room, asset, and category.",
            context = { context.locationName, context.floorName, context.locationType,
                        context.categoryName, context.assetName },
            severityRubric = "CRITICAL (fire/shock/flood), HIGH (electrical hazard/active leak/outage), MEDIUM (single unit fault), LOW (cosmetic)"
        )
        aiJson = CALL_GEMINI_2_5_FLASH(prompt, base64Image, timeout = 12s, maxTokens = 1024)
        IF aiJson.validTitle AND aiJson.validDescription:
            IF resolvedDomain(context) == "electrical" AND aiJson.severity == "LOW":
                aiJson.severity = "MEDIUM"
            RETURN { ...aiJson, provider: "gemini" }

    // Step 3: Domain-Prioritized Deterministic Fallback (never misclassifies "Ceiling Fan" as civil)
    domain = MATCH_FIRST(
        priority1 = explicitCategory(context.categorySlug, context.categoryName),
        priority2 = assetKeywords(context.assetName),       // e.g. fan/light -> electrical
        priority3 = sanitizedFilenameTokens(imageBlob.name),
        default   = "infrastructure"
    )

    baselineSeverity = COMPUTE_DOMAIN_FLOOR(domain, context.locationType, hazardTokens)
    triage = runKeywordTriage(generatedTitle, generatedDetail, context.locationName)

    finalSeverity = MAX_SEVERITY(triage.suggestedSeverity, baselineSeverity)
    IF domain == "electrical" AND finalSeverity == "LOW":
        finalSeverity = "MEDIUM"

    RETURN { title, description, suggestedCategorySlug: domain.slug,
             suggestedSeverity: finalSeverity, provider: "heuristic" }
```

---

## 3. Genetic Algorithm Multi-Technician Batch Scheduler (`optimizeDispatchScheduleGA`)

```text
FUNCTION optimizeDispatchScheduleGA(pendingTickets, technicians, options):
    IF pendingTickets IS EMPTY:
        RETURN emptySchedule

    popSize = 40; generations = 60; eliteCount = 2
    population = [ BUILD_SKILL_WARM_START(pendingTickets, technicians) ]
    WHILE population.length < popSize:
        APPEND RANDOM_CHROMOSOME(pendingTickets, technicians)

    bestOverall = NULL

    FOR gen = 1 TO generations:
        FOR EACH chromosome IN population:
            techQueues = GROUP_TICKETS_BY_GENE_TECH(chromosome)
            slaPenalty = 0; skillReward = 0; travelFloors = 0

            FOR EACH techIdx, queue IN techQueues:
                SORT queue BY gene.orderWeight ASCENDING
                clockMins = technicians[techIdx].currentLoad * 20
                prevFloor = 0

                FOR seq, item IN queue:
                    floorDelta = ABS(prevFloor - item.floorNumber)
                    travelFloors += floorDelta
                    startMins = clockMins + (floorDelta * 3) + (4 IF seq > 0 ELSE 0)
                    finishMins = startMins + REPAIR_MINS[item.severity]
                    clockMins = finishMins
                    prevFloor = item.floorNumber

                    overSla = MAX(0, finishMins - SLA_TARGET[item.severity])
                    weight = SEVERITY_WEIGHT[item.severity]  // 4.0, 2.5, 1.5, 1.0
                    slaPenalty += weight * (finishMins * 0.14 + overSla * 0.45)

                    skillReward += (+42 IF matchesSpecialty(technicians[techIdx], item) ELSE -26)

            workloadStdDev = STD_DEV(queueLength + currentLoad FOR ALL technicians)
            fitness = (tickets.length * 60) + skillReward - slaPenalty - (travelFloors * 14) - (workloadStdDev * 24)
            STORE { chromosome, fitness, slaPenalty, travelFloors, workloadStdDev }

        SORT scoredPopulation BY fitness DESCENDING
        bestOverall = MAX_BY_FITNESS(bestOverall, scoredPopulation[0])

        // Elitism + Tournament Selection + Crossover + Mutation
        nextPop = COPY_TOP(scoredPopulation, eliteCount)
        WHILE nextPop.length < popSize:
            parentA = TOURNAMENT_SELECT(scoredPopulation, k = 3)
            parentB = TOURNAMENT_SELECT(scoredPopulation, k = 3)
            child   = CROSSOVER(parentA, parentB, rate = 0.82)
            APPEND MUTATE_SKILL_OR_SEQUENCE(child, rate = 0.16) TO nextPop
        population = nextPop

    slaRiskReductionPct = CLAMP_0_TO_95(((baselineNaivePenalty - bestOverall.slaPenalty) / baselineNaivePenalty) * 100)
    RETURN { assignments: bestOverall.assignments, fitnessScore, generationsRun, slaRiskReductionPct, totalTravelFloors, workloadBalanceScore }
```

---

## 4. Magic-Byte Evidence Upload & 30-Day Archive Graceful Fallback

```text
FUNCTION handleSecureEvidenceUpload(request):
    user = REQUIRE_AUTHENTICATED_MAMCET_USER(request)
    { file, problemId, evidenceType } = PARSE_MULTIPART(request)

    // 1. Validate binary magic bytes to prevent spoofed file extensions
    bytes = READ_HEADER_BYTES(file, 12)
    IF NOT (IS_JPEG_MAGIC(bytes) OR IS_PNG_MAGIC(bytes) OR IS_WEBP_MAGIC(bytes)):
        RETURN BadRequest("Invalid binary image signature")

    // 2. Enforce canonical storage path matching Supabase RPC regex
    folderType = (evidenceType IN ["after", "resolution"]) ? "after" : "before"
    collegeId  = resolveProblemCollegeId(problemId, user.id)
    objectPath = "${collegeId}/${problemId}/${folderType}/${timestamp}-${sanitize(file.name)}"

    storageClient = createSupabaseServiceClient() ?? request.supabaseClient
    UPLOAD_TO_BUCKET("ticket-attachments", objectPath, file)
    signedUrl = CREATE_SIGNED_URL("ticket-attachments", objectPath)

    RETURN { storageUri: "storage://ticket-attachments/${objectPath}", previewUrl: signedUrl }

COMPONENT EvidenceImage(src, alt, onExpand):
    STATE failedSrc = NULL
    isArchived = EMPTY(src) OR (failedSrc == src)

    IF isArchived:
        RENDER ArchivedFallbackCard("Evidence photo archived (30-day retention policy)")
    ELSE:
        RENDER <img src={src} alt={alt} onError={() => failedSrc = src} onClick={onExpand} />
```

---

## 5. Dual-Status Workflow & Exclusive Reporter Verification Gate

```text
FUNCTION transitionTicketByAdmin(ticketId, action, notes, proofUri, actor):
    REQUIRE role(actor) == "ADMIN"
    ticket = LOAD_PROBLEM(ticketId)

    IF action == "MARK_RESOLVED":
        IF LENGTH(trim(notes)) < 5 OR EMPTY(proofUri):
            RETURN BadRequest("Mandatory resolution notes and after-work proof photo required")

        // Step safely along valid state machine chain without invalid intermediate jumps
        IF ticket.status IN ["SUBMITTED", "REPORTED", "REOPENED", "ASSIGNED"]:
            EXECUTE_TRANSITION(ticket.id, "IN_PROGRESS")

        IF ticket.status NOT IN ["RESOLVED_BY_STAFF", "AWAITING_CONFIRMATION"]:
            REGISTER_ATTACHMENT(ticket.id, "AFTER", proofUri)
            EXECUTE_TRANSITION(ticket.id, "RESOLVED_BY_STAFF", notes)

    RETURN UPDATED_TICKET

FUNCTION confirmResolutionByReporter(ticketId, isSatisfied, feedback, actor):
    ticket = LOAD_PROBLEM(ticketId)

    // Non-Negotiable Rule: ONLY the original reporter can close or reopen
    IF actor.id != ticket.reporterId AND lower(actor.email) != lower(ticket.reporterEmail):
        RETURN Forbidden("Only the original reporter can confirm or reopen this ticket")

    IF isSatisfied:
        UPDATE ticket SET status = "CONFIRMED", resolution_status = "CONFIRMED_RESOLVED",
                          reporter_confirmation = "CONFIRMED", confirmed_at = NOW()
    ELSE:
        REQUIRE LENGTH(trim(feedback)) >= 3
        UPDATE ticket SET status = "REOPENED", resolution_status = "UNRESOLVED",
                          reporter_confirmation = "REOPENED", reopened_count += 1

    APPEND_STATUS_HISTORY_AND_AUDIT_LOG(ticket, actor)
    RETURN UPDATED_TICKET
```

---

## 6. Hardened Admin Registry CRUD & Live `/report` Sync

```text
FUNCTION handleAdminRegistryMutation(method, resourceType, payload, actor):
    REQUIRE isAdminRole(actor.role) OR isConfiguredAdminEmail(actor.email)
    db = createSupabaseServiceClient() ?? actor.supabaseClient

    IF method == "POST" OR method == "PATCH":
        WRITE_VALIDATED_ROW(db, resourceType, payload)   // floors, locations, assets, responsible_teams, routing_rules
    ELSE IF method == "DELETE":
        // Preserve existing problems foreign-key constraints via soft-deactivation
        IF resourceType == "asset":
            UPDATE assets SET status = "RETIRED" WHERE id = payload.id
        ELSE:
            UPDATE tableFor(resourceType) SET is_active = FALSE WHERE id = payload.id

    // Non-blocking audit logging never rolls back valid registry writes
    TRY:
        INSERT INTO audit_logs (...)
    CATCH err:
        LOG_WARNING("Non-fatal audit log skip", err)

    RETURN Success(updatedRecord)

FUNCTION clientRegistryMutationFlow(payload):
    snapshot = CAPTURE_LOCAL_STATE()
    APPLY_OPTIMISTIC_UI_UPDATE(payload)

    response = CALL_API("/api/admin/registry", payload)
    IF NOT response.ok:
        RESTORE_STATE(snapshot)
        SHOW_ERROR_BANNER(response.error)
        RETURN

    AWAIT fetchRegistry("GET /api/admin/registry")   // Recompute live counts & room groupings
    TRIGGER router.refresh()                          // Sync Server/Client router cache
    // Meanwhile /report silently re-fetches /api/reference on visibilitychange & passes live routingRules to analyzeProblemReport()
```
