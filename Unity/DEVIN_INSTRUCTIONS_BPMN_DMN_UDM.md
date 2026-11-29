# Legacy Application Documentation Pipeline
## Instructions for Generating BPMN, DMN, and UDM XML Files

> **Purpose**: You are analyzing application codebases and producing three interlinked XML files per application: BPMN (orchestration), DMN (decision logic), and UDM (data model). These files will be loaded into Unity Studio v4 for human visual validation. You do NOT validate the files — a human does that using the visual tool. Your job is to analyze the code and produce correctly formatted, complete XML files.
>
> **Scope**: You will be pointed at a Git repository containing one or more applications. Your job is to discover every application in the repo, analyze each one, and produce the three XML files for each. Applications may be written in any language — C#, Python, PowerShell, JavaScript/TypeScript, SQL, Java, or others. These instructions tell you how to analyze any codebase regardless of language.
>
> **Why this format matters**: These three XML files capture application logic in a structured, machine-readable format that is far more efficient than markdown documentation. A BPMN+DMN+UDM set for an application is smaller than typical MD documentation but contains more precise, cross-referenced information. Once generated, these files can be reused for gap analysis, migration planning, compliance audits, onboarding, and any future purpose — without re-analyzing the source code. The format is the value. Get it right.

---

## Table of Contents
1. [Architecture Overview](#1-architecture-overview)
2. [Analysis Workflow](#2-analysis-workflow)
3. [File 1: BPMN XML](#3-file-1-bpmn-xml)
4. [File 2: DMN XML](#4-file-2-dmn-xml)
5. [File 3: UDM XML](#5-file-3-udm-xml)
6. [Cross-Reference Rules (CRITICAL)](#6-cross-reference-rules-critical)
7. [ID Naming Conventions](#7-id-naming-conventions)
8. [Validation Checklist](#8-validation-checklist)
9. [Format Reference Example](#9-format-reference-example)

---

## Your Job

For each application in the repository, produce three XML files:
- `{AppName}.bpmn` — the process orchestration
- `{AppName}.dmn` — the business rules and decision logic
- `{AppName}.udm` — the data model, sources, and cross-references

You already know how to analyze code, discover applications, and understand business logic. These instructions tell you the **exact XML format** to put that understanding into, and the **cross-reference rules** that must be intact for the files to be valid. A human will validate your output visually in Unity Studio. If the format is wrong or cross-references are broken, they'll see it immediately.

---

## 1. Architecture Overview

The three files form a layered model:

```
┌─────────────────────────────────────────────────────┐
│  BPMN (Orchestration Layer)                         │
│  What happens, in what order, with what branching   │
│  Tasks, Gateways, Events, Sequence Flows            │
│                                                     │
│  Every exclusiveGateway IS a decision point where   │
│  DMN logic runs against UDM data                    │
├──────────────────────┬──────────────────────────────┤
│  DMN (Decision Layer)│  UDM (Data Layer)            │
│  WHY branching       │  WHAT data shapes exist      │
│  happens — the       │  WHERE data comes from       │
│  business rules      │  HOW data flows through      │
│  that drive each     │  the process (cross-refs)    │
│  gateway decision    │                              │
└──────────────────────┴──────────────────────────────┘
```

**The chain MUST be intact for every decision point:**
```
Gateway (BPMN) ──decisionRef──▶ Decision (DMN) ──dmnLink──▶ DTO (UDM)
     │                                                         ▲
     └──────────────bpmnLink (in UDM)──────────────────────────┘
```

If any link in this chain is broken, the three-layer representation is structurally incorrect.

---

## 2. Analysis Workflow

For each legacy application, follow this sequence:

### Step 1: Identify the Process Flow
- Find the main entry point — this varies by language:
  - C#: `Main()`, `ExecuteAsync()`, `Startup.Configure()`
  - Python: `if __name__ == "__main__"`, `app.run()`, entry in `pyproject.toml`
  - PowerShell: Top of `.ps1` script, or the main function
  - JavaScript/TS: `"start"` script in package.json, server setup
  - SQL: First statement in stored procedure, SSIS package entry
- Trace the control flow through the codebase
- Identify: startup/init → main processing loop → error handling → cleanup/reporting
- Map each significant function/method/cmdlet call to a BPMN task

### Step 2: Identify Decision Points
- Every `if/else`, `switch`/`match`/`case`, conditional ternary, or guard clause that changes the process flow is a potential exclusive gateway
- In SQL: `IF...ELSE`, `CASE WHEN`, `WHERE` clauses that drive different processing paths
- In PowerShell: `if/elseif/else`, `switch`, `-and`/`-or` pipeline conditionals
- Focus on **business-significant** decisions, not trivial null checks within a single function
- Each gateway needs a corresponding DMN decision that documents the business rule

### Step 3: Identify Data Shapes
- Every class, record, struct, DTO, dataclass, TypedDict, or object shape that moves data through the process → UDM dataObject
- In SQL: result sets from queries, table types, temp table schemas → UDM dataObject
- In PowerShell: `[PSCustomObject]` shapes, parameter sets → UDM dataObject
- Every database table, file, config, API endpoint, event stream → UDM dataSource
- Every parameter passed to a function or returned from one → potential relationship

### Step 4: Build Cross-References
- Map which tasks produce/consume which DTOs → bpmnLinks
- Map which gateways evaluate which DTOs → bpmnLinks (gateway entries)
- Map which decisions use which DTOs as input/output → dmnLinks
- Link gateways to decisions → decisionRef on BPMN element + reconciliation

---

## 3. File 1: BPMN XML

**Standard**: BPMN 2.0 (OMG)
**Namespace**: `http://www.omg.org/spec/BPMN/20100524/MODEL`
**Filename**: `{AppName}.bpmn`

### 3.1 Root Structure

```xml
<?xml version="1.0" encoding="UTF-8"?>
<definitions xmlns="http://www.omg.org/spec/BPMN/20100524/MODEL"
             xmlns:bpmndi="http://www.omg.org/spec/BPMN/20100524/DI"
             xmlns:dc="http://www.omg.org/spec/DD/20100524/DC"
             xmlns:di="http://www.omg.org/spec/DD/20100524/DI"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             id="Definitions_{AppName}"
             targetNamespace="http://cvis.unity/{appname}"
             exporter="{AppName}"
             exporterVersion="2.0">

  <!-- Messages (if the app publishes/consumes events) -->
  <message id="MSG_..." name="..."/>

  <!-- Errors (if the app has distinct error handling paths) -->
  <error id="ERR_..." name="..." errorCode="..."/>

  <!-- Collaboration (if multi-participant/pool diagram) -->
  <collaboration id="Collab_{AppName}">
    <participant id="Pool_{AppName}" name="..." processRef="Process_{AppName}"/>
    <!-- External participants (DB, Kafka, Email, etc.) -->
    <participant id="Pool_Kafka" name="Kafka Event Bus (...topic...)"/>
    <participant id="Pool_Database" name="SQL Server — {DatabaseName}"/>
    <!-- Message flows between pools -->
    <messageFlow id="MF_..." sourceRef="Send_..." targetRef="Pool_Kafka"/>
  </collaboration>

  <!-- Main process -->
  <process id="Process_{AppName}" name="..." isExecutable="true">
    <!-- Elements go here -->
  </process>

</definitions>
```

### 3.2 Element Types and When to Use Them

| Code Pattern | BPMN Element | ID Prefix |
|---|---|---|
| Entry point, scheduler trigger, event handler | `startEvent` | `Start_` |
| Normal termination | `endEvent` | `End_` |
| Error termination | `endEvent` with `errorEventDefinition` | `End_` |
| Loop iteration start | `startEvent` (inside `subProcess`) | `Loop_Start` or `Rpt_Start` |
| External service call, DB query, file I/O | `serviceTask` | `Task_` |
| Pure computation, string manipulation, hashing | `scriptTask` | `Task_` |
| Business rule evaluation (maps to DMN) | `businessRuleTask` | `Task_` |
| Sending event/message (Kafka, email, webhook) | `sendTask` | `Send_` |
| `if/else`, `switch`, guard clause (flow branching) | `exclusiveGateway` | `GW_` |
| Merging paths back together | `exclusiveGateway` | `GW_Merge...` |
| `foreach`, `while`, `for` loops | `subProcess` with loop markers | `SubProc_` |
| Connection between elements | `sequenceFlow` | `F_` |

### 3.3 Element Rules

**Every element MUST have:**
- `id` — unique, following the prefix convention above
- `name` — human-readable label describing what happens
- `<documentation>` — reference to source code (file, line, business rule ID)

> ⚠️ **DETAIL MATTERS MORE THAN STRUCTURE**: It is easy to produce BPMN that is structurally valid XML but useless for validation. The difference between good and bad output is in the `<documentation>` elements. Every task's documentation must include:
> - The specific source file and line number (e.g., `Source: PolicyWorkflowBase.cs line 134`)
> - What the code actually does, not a vague summary (e.g., `_fileSystem.MoveFile(zipPath, stagingPath)` not `moves a file`)
> - The business rule ID if one applies (e.g., `BR-005: Atomic claim prevents double-processing`)
>
> A human validator looking at the BPMN in Unity Studio will use these documentation references to verify that YOUR analysis is correct by tracing back to the actual code. If the documentation says "processes data" instead of citing the actual method call and line number, the validator cannot do their job and the file is useless.

**Sequence flows:**
- Use `id="F_L01"`, `F_L02"`, etc. (sequential numbering)
- Conditional flows from gateways MUST have `<conditionExpression>` with the actual code condition
- Default flow from a gateway uses `default="F_..."` on the gateway element

**SubProcesses (for loops):**
```xml
<subProcess id="SubProc_EachZip" name="For Each ZIP">
  <standardLoopCharacteristics/>
  <!-- loop body elements -->
  <startEvent id="Loop_Start" name="Next ZIP"/>
  <!-- ... -->
  <endEvent id="Loop_End" name="ZIP Done"/>
</subProcess>
```

### 3.4 Participants and Message Flows

Create separate participants (pools) for external systems the app interacts with:
- **Database** → `Pool_Database` (for SQL Server, Postgres, etc.)
- **Event Bus** → `Pool_Kafka` (for Kafka, RabbitMQ, Azure Service Bus)
- **Email** → `Pool_Email` (for SMTP, SendGrid)
- **External APIs** → `Pool_{ServiceName}`

Connect tasks to external pools with `messageFlow`:
```xml
<messageFlow id="MF_LogDrift_DB" name="LogDrift → DB"
             sourceRef="Task_LogDrift" targetRef="Pool_Database"/>
```

---

## 4. File 2: DMN XML

**Standard**: DMN 1.3 (OMG)
**Namespace**: `https://www.omg.org/spec/DMN/20191111/MODEL/`
**Filename**: `{AppName}.dmn`

### 4.1 Root Structure

```xml
<?xml version="1.0" encoding="UTF-8"?>
<definitions xmlns="https://www.omg.org/spec/DMN/20191111/MODEL/"
             xmlns:dmndi="https://www.omg.org/spec/DMN/20191111/DMNDI/"
             xmlns:feel="https://www.omg.org/spec/DMN/20191111/FEEL/"
             id="definitions_{AppName}"
             name="{AppName} — All Business Rules"
             namespace="https://unity.cvis/{AppName}/dmn">

  <!-- Input data nodes (what the decisions consume) -->
  <inputData id="InputData_..." name="..."/>

  <!-- Decision nodes -->
  <decision id="Decision_..." name="...">
    <!-- content -->
  </decision>

</definitions>
```

### 4.2 Input Data Nodes

Create one `inputData` node for each distinct external data source that decisions consume:

```xml
<inputData id="InputData_Config" name="Application Configuration (_configuration)"/>
<inputData id="InputData_FileSystem" name="File System (IFileSystemService)"/>
```

**ID Prefix**: `InputData_`
**Name**: Include both the business name and the code reference in parentheses.

### 4.3 Decision Nodes

**CRITICAL: There MUST be one DMN decision for every exclusive gateway in the BPMN that represents a business decision.** Merge gateways (gateways that join paths back together without evaluating conditions) do not need DMN decisions.

Each decision contains:

```xml
<decision id="Decision_ConfigValidation" name="Configuration Validation (BR-001)">
  <!-- What question does this decision answer? -->
  <question>Is the application configuration valid to proceed?</question>
  <allowedAnswers>Valid, Abort</allowedAnswers>

  <!-- What inputs does this decision need? -->
  <informationRequirement>
    <requiredInput href="#InputData_Config"/>
  </informationRequirement>

  <!-- If this decision depends on another decision's output -->
  <informationRequirement>
    <requiredDecision href="#Decision_PreviousDecision"/>
  </informationRequirement>

  <!-- The decision table itself -->
  <decisionTable hitPolicy="FIRST">
    <input id="inp_..." label="...">
      <inputExpression typeRef="boolean">actual code expression</inputExpression>
    </input>
    <output id="out_..." label="..." typeRef="string"/>
    <rule id="rule_...">
      <description>BR-NNN: What this rule means</description>
      <inputEntry><text>true</text></inputEntry>
      <outputEntry><text>"Result"</text></outputEntry>
    </rule>
  </decisionTable>
</decision>
```

### 4.4 Decision Table Rules

**Hit policies** (use the one that matches the code logic):
- `FIRST` — first matching rule wins (most common for if/else chains)
- `UNIQUE` — exactly one rule can match (mutually exclusive conditions)
- `COLLECT` — all matching rules produce output (aggregation)
- `ANY` — multiple rules can match but must agree

**Input expressions** — use the ACTUAL code condition, not pseudo-code:
```xml
<!-- GOOD: Actual code reference -->
<inputExpression typeRef="boolean">_configuration["Monitoring:WorkingFolder"] != null</inputExpression>

<!-- BAD: Vague pseudo-code -->
<inputExpression typeRef="boolean">config is present</inputExpression>
```

> ⚠️ **WHY DMN PRECISION MATTERS**: The DMN file is the most valuable of the three for future reuse. When someone feeds these files to an AI for gap analysis, migration planning, or compliance review, the DMN decision tables are where the AI (and the human) can see EXACTLY what business logic drives each branch — without reading the source code. If a decision table says `config is present` instead of `_configuration["Monitoring:WorkingFolder"] != null`, the reader has to go back to the source code, which defeats the entire purpose. The DMN file should be precise enough that someone who has NEVER seen the source code can understand every business rule and its conditions.
>
> This applies in every language:
> - Python: `len(os.listdir(source_path)) > 0` not `directory has files`
> - PowerShell: `Test-Path $configPath` not `config exists`
> - SQL: `COUNT(*) > 0 FROM dbo.PolicyBaseline WHERE IsActive = 1` not `baseline exists`
> - JavaScript: `req.headers['x-api-key'] === process.env.API_KEY` not `API key valid`

**Rules** — one rule per branch in the code. Include:
- `<description>` with business rule ID (BR-NNN) and explanation
- `<inputEntry>` with the condition value (true/false for boolean, specific values for enums)
- `<outputEntry>` with the decision result

### 4.5 Decision-to-Gateway Mapping

The ID suffix of a decision should semantically relate to its gateway. The mapping does NOT require identical suffixes — Unity Studio uses fuzzy word-stem matching — but consistency helps:

| Gateway ID | Decision ID | Match Method |
|---|---|---|
| `GW_ConfigCheck` | `Decision_ConfigValidation` | Stem: "config" |
| `GW_SourceExists` | `Decision_PathDerivation` | Manual UDM link (semantic gap) |
| `GW_ZipsFound` | `Decision_ZipDiscovery` | Stem: "zip" |
| `GW_FilesValid` | `Decision_ValidateEntries` | Stem: "valid" |
| `GW_BaselineExists` | `Decision_BaselinePromotion` | Stem: "baseline" |
| `GW_HasDrift` | `Decision_CompareAttributes` | Manual UDM link (semantic gap) |

**When fuzzy matching cannot link a gateway to its decision** (e.g., `GW_SignalExists` ↔ no matching decision name), you MUST add explicit cross-references in the UDM file (see Section 6).

---

## 5. File 3: UDM XML

**Standard**: UDM 1.0 (Custom — CVIS Unity)
**Namespace**: `urn:cvis:unity:datamodel:1.0`
**Schema**: `DataModel.xsd`
**Filename**: `{AppName}.udm`

### 5.1 Root Structure

```xml
<?xml version="1.0" encoding="UTF-8"?>
<udm:dataModel xmlns:udm="urn:cvis:unity:datamodel:1.0"
               xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
               xsi:schemaLocation="urn:cvis:unity:datamodel:1.0 DataModel.xsd"
               id="UDM_{AppName}"
               name="{AppName} Data Model"
               namespace="{AppNamespace}"
               version="1.0.0"
               applicationId="Process_{AppName}">

  <udm:dataSources>
    <!-- Where data physically lives -->
  </udm:dataSources>

  <udm:dataObjects>
    <!-- DTO definitions with typed fields -->
  </udm:dataObjects>

  <udm:relationships>
    <!-- How DTOs relate to each other -->
  </udm:relationships>

  <udm:bpmnLinks>
    <!-- Which BPMN elements use which DTOs (INCLUDES GATEWAYS) -->
  </udm:bpmnLinks>

  <udm:dmnLinks>
    <!-- Which DMN decisions use which DTOs -->
  </udm:dmnLinks>

</udm:dataModel>
```

### 5.2 Data Sources

One `dataSource` per distinct physical data location:

```xml
<udm:dataSource id="DS_PolicyDriftEval" name="unity.PolicyDriftEval"
                category="db-table" location="SQL Server — UnityDB">
  <udm:description>One row per evaluation run</udm:description>
  <udm:ddl>CREATE TABLE unity.PolicyDriftEval (...)</udm:ddl>
  <udm:linkedObject objectRef="DTO_PolicyDriftEval"/>
</udm:dataSource>
```

**ID Prefix**: `DS_`

**Available categories** (choose the most specific one):
| Category | Use When |
|---|---|
| `db-table` | SQL table, NoSQL collection |
| `db-sproc` | Stored procedure |
| `db-view` | Database view |
| `file-custom` | Proprietary/custom format file |
| `file-csv` | CSV / TSV files |
| `file-xml` | XML files |
| `file-json` | JSON files |
| `file-zip` | ZIP/archive files |
| `config` | Configuration files (appsettings.json, web.config) |
| `api-request` | Outbound API request payload |
| `api-response` | Inbound API response payload |
| `api-external` | External third-party API |
| `event-kafka` | Kafka topic |
| `event-queue` | Message queue (RabbitMQ, Azure Service Bus) |
| `event-webhook` | Webhook endpoint |
| `html-template` | HTML template / generated report |
| `log-entry` | Log output |
| `cache` | In-memory cache, Redis |
| `other` | Anything not fitting above |

**Include `<ddl>` for database sources** — the actual CREATE TABLE statement if visible in migrations/EF config.
**Include `<filePattern>` for file sources** — the glob pattern (e.g., `*.csv`, `appsettings.json`).
**Always include `<linkedObject objectRef="DTO_..."/>** — links the source to its DTO.

### 5.3 Data Objects (DTOs)

One `dataObject` per class/struct/record that carries data through the process:

```xml
<udm:dataObject id="DTO_PolicyDriftEval" name="PolicyDriftEval"
                namespace="PolicyDrift.Data.Entities" sourceCategory="db-table">
  <udm:description>DB entity — one row per evaluation run</udm:description>
  <udm:fields>
    <udm:field name="evalId" type="Guid" required="true" isKey="true"/>
    <udm:field name="policyId" type="string" required="true" maxLength="128">
      <udm:description>CyberArk policy identifier</udm:description>
    </udm:field>
    <!-- ... more fields ... -->
  </udm:fields>
</udm:dataObject>
```

**ID Prefix**: `DTO_`
**`sourceCategory`**: Must match one of the `tDataSourceCategory` enum values.
**`namespace`**: The C# namespace where this class lives.

**Field type values** — use the type name from the source language, normalized to CLR-style names when possible:
`string`, `int`, `long`, `double`, `decimal`, `bool`, `DateTime`, `DateTimeOffset`, `Guid`, `byte[]`, `object`, `List<T>`, `Dictionary<K,V>`, or a custom type name referencing another dataObject.

For non-C# sources, map to the closest CLR type:
| Source Language | Source Type | UDM Type |
|---|---|---|
| Python | `str` | `string` |
| Python | `int` | `int` |
| Python | `float` | `double` |
| Python | `bool` | `bool` |
| Python | `datetime` | `DateTime` |
| Python | `list[T]` | `List<T>` |
| Python | `dict[K,V]` | `Dictionary<K,V>` |
| JavaScript | `string` | `string` |
| JavaScript | `number` | `double` |
| JavaScript | `boolean` | `bool` |
| JavaScript | `Date` | `DateTime` |
| JavaScript | `Array<T>` | `List<T>` |
| SQL | `varchar(N)` / `nvarchar(N)` | `string` (set maxLength=N) |
| SQL | `int` / `bigint` | `int` / `long` |
| SQL | `bit` | `bool` |
| SQL | `datetime` / `datetime2` | `DateTime` |
| SQL | `uniqueidentifier` | `Guid` |
| PowerShell | `[string]` | `string` |
| PowerShell | `[int]` | `int` |
| PowerShell | `[bool]` | `bool` |
| PowerShell | `[datetime]` | `DateTime` |

**Field attributes**:
- `required="true"` — for non-nullable fields
- `isKey="true"` — for primary key fields
- `isNullable="true"` — for nullable fields (default)
- `maxLength="N"` — for string fields with length constraints
- `columnName="..."` — when DB column name differs from property name

### 5.4 Relationships

Document how DTOs relate to each other:

```xml
<udm:relationship id="Rel_Eval_Detail"
                  sourceRef="DTO_PolicyDriftEval"
                  targetRef="DTO_PolicyDriftEvalDetail"
                  type="has-many" foreignKey="detailId">
  <udm:description>Each evaluation references multiple detail records</udm:description>
</udm:relationship>
```

**ID Prefix**: `Rel_`

**Relationship types**:
| Type | Meaning |
|---|---|
| `has-one` | 1:1 relationship |
| `has-many` | 1:N relationship |
| `belongs-to` | Inverse of has-one/has-many |
| `uses` | References without ownership |
| `extends` | Inheritance |
| `maps-to` | Transformation target |
| `produces` | Input that creates output |
| `consumes` | Reads/processes another DTO |

---

## 6. Cross-Reference Rules (CRITICAL)

> ⚠️ **This is the most important section. If cross-references are wrong, the entire visual model is structurally incorrect and cannot be validated.**

### 6.1 BPMN Links (`<udm:bpmnLinks>`)

**Rule 1: Every task that reads, writes, transforms, or produces a DTO MUST have a bpmnLink.**

```xml
<udm:bpmnLink objectRef="DTO_AppConfiguration" bpmnElementRef="Task_ReadConfig" role="input"/>
```

**Rule 2: EVERY exclusive gateway that evaluates data MUST have bpmnLinks to the DTOs it evaluates.**

```xml
<!-- Gateway BPMN Links — gateways evaluate DMN decisions using these DTOs -->
<udm:bpmnLink objectRef="DTO_AppConfiguration" bpmnElementRef="GW_ConfigCheck" role="input"/>
<udm:bpmnLink objectRef="DTO_FileEntry" bpmnElementRef="GW_SourceExists" role="input"/>
<udm:bpmnLink objectRef="DTO_DriftResult" bpmnElementRef="GW_HasDrift" role="input"/>
```

This is not optional. If a gateway decides based on data, that gateway MUST have bpmnLinks to the DTOs that carry that data. The role for gateway bpmnLinks is always `"input"` — the gateway reads/evaluates the data, it doesn't produce it.

**Rule 3: Send tasks that publish events MUST link to the event DTO.**

```xml
<udm:bpmnLink objectRef="DTO_PolicyEvent" bpmnElementRef="Send_DriftDetected" role="output"/>
```

**Rule 4: The `bpmnElementRef` MUST be the exact `id` from the BPMN file.**

```xml
<!-- CORRECT: Uses actual BPMN element ID -->
<udm:bpmnLink objectRef="DTO_FileEntry" bpmnElementRef="Task_ScanZips" role="output"/>

<!-- WRONG: Made-up ID that doesn't exist in BPMN -->
<udm:bpmnLink objectRef="DTO_FileEntry" bpmnElementRef="ScanZipFiles" role="output"/>
```

**Available roles**: `input`, `output`, `uses`, `transforms`, `produces`, `consumes`, `logs`

| Role | Use When |
|---|---|
| `input` | Task/gateway reads this DTO |
| `output` | Task creates/returns this DTO |
| `transforms` | Task modifies this DTO in place |
| `produces` | Task generates this DTO as a side effect |
| `consumes` | Task reads and depletes/processes this DTO |
| `uses` | General-purpose reference |
| `logs` | Task writes to a log entry |

### 6.2 DMN Links (`<udm:dmnLinks>`)

**Rule 5: Every DMN decision MUST have at least one dmnLink to a DTO.**

```xml
<udm:dmnLink objectRef="DTO_AppConfiguration" dmnDecisionRef="Decision_ConfigValidation" role="input"/>
```

A decision that has no linked DTO is claiming to make a business judgment without looking at any data — this is always wrong.

**Rule 6: The `dmnDecisionRef` MUST be the exact `id` from the DMN file.**

```xml
<!-- CORRECT -->
<udm:dmnLink objectRef="DTO_DriftResult" dmnDecisionRef="Decision_CompareAttributes" role="output"/>

<!-- WRONG -->
<udm:dmnLink objectRef="DTO_DriftResult" dmnDecisionRef="CompareAttributes" role="output"/>
```

**Rule 7: Use `role="input"` for data the decision evaluates, `role="output"` for data it produces.**

### 6.3 The Complete Chain (Validation Rule)

For every exclusive gateway that is NOT a merge gateway, verify this chain exists:

```
1. Gateway GW_X exists in BPMN
2. Decision Decision_Y exists in DMN
3. Gateway GW_X can be matched to Decision_Y via:
   a. Fuzzy word-stem matching on IDs (preferred), OR
   b. Explicit bpmnLink + dmnLink referencing the same DTO
4. UDM has bpmnLink(s): objectRef=DTO_Z, bpmnElementRef=GW_X
5. UDM has dmnLink(s): objectRef=DTO_Z, dmnDecisionRef=Decision_Y
```

**If any link in this chain is missing, ADD IT.**

### 6.4 How Fuzzy Matching Works in Unity Studio

Unity Studio's reconciliation uses CamelCase word splitting and stem matching:

1. `GW_ConfigCheck` → splits to words: ["config", "check"]
2. `Decision_ConfigValidation` → splits to words: ["config", "validation"]
3. Stemming: "check" → "check", "validation" → "valid"
4. Overlap: "config" matches → score = 1, threshold met → AUTO-LINKED

**When fuzzy matching will FAIL** (you must compensate with explicit UDM links):
- Completely different vocabulary: `GW_HasDrift` ↔ `Decision_CompareAttributes` (no word overlap)
- Reversed word order with different roots: `GW_SignalExists` ↔ no direct match
- Very short names: `GW_OK` ↔ `Decision_Validation` (not enough words to match)

**Strategy**: Name your gateway IDs and decision IDs using related vocabulary whenever possible. When you can't, ensure the UDM bpmnLinks and dmnLinks create the bridge.

---

## 7. ID Naming Conventions

### 7.1 Mandatory Prefixes

| Element Type | Prefix | Example |
|---|---|---|
| BPMN Process | `Process_` | `Process_PolicyDrift` |
| BPMN Service Task | `Task_` | `Task_ReadConfig` |
| BPMN Script Task | `Task_` | `Task_DerivePaths` |
| BPMN Business Rule Task | `Task_` | `Task_ValidateEntries` |
| BPMN Send Task | `Send_` | `Send_DriftDetected` |
| BPMN Exclusive Gateway | `GW_` | `GW_ConfigCheck` |
| BPMN Start Event | `Start_` | `Start_Batch` |
| BPMN End Event | `End_` | `End_ConfigAbort` |
| BPMN Sub Process | `SubProc_` | `SubProc_EachZip` |
| BPMN Sequence Flow | `F_` | `F_L01` |
| BPMN Message | `MSG_` | `MSG_DRIFT_DETECTED` |
| BPMN Error | `ERR_` | `ERR_MISSING_CONFIG` |
| BPMN Participant | `Pool_` | `Pool_Database` |
| BPMN Message Flow | `MF_` | `MF_LogDrift_DB` |
| BPMN Collaboration | `Collab_` | `Collab_PolicyDrift` |
| BPMN Definitions | `Definitions_` | `Definitions_PolicyDrift` |
| DMN Input Data | `InputData_` | `InputData_Config` |
| DMN Decision | `Decision_` | `Decision_ConfigValidation` |
| UDM Data Source | `DS_` | `DS_PolicyDriftEval` |
| UDM Data Object (DTO) | `DTO_` | `DTO_PolicyDriftEval` |
| UDM Relationship | `Rel_` | `Rel_Eval_Detail` |
| UDM Data Model | `UDM_` | `UDM_PolicyDrift` |

### 7.2 Suffix Conventions

- **Use PascalCase** for the descriptive suffix: `Task_ReadConfig`, not `Task_read_config`
- **Be descriptive but concise**: `Task_FetchBaseline`, not `Task_FetchTheActiveBaselineFromDatabase`
- **Use verb+noun for tasks**: `Task_ScanZips`, `Task_LogDrift`, `Task_BuildHtml`
- **Use noun+question for gateways**: `GW_ConfigCheck` ("Config set?"), `GW_HasDrift` ("Drift?")
- **Use noun+noun for decisions**: `Decision_ConfigValidation`, `Decision_ZipDiscovery`
- **Keep related items semantically aligned**: If a gateway is `GW_BaselineExists`, name the decision `Decision_BaselinePromotion` or `Decision_BaselineCheck` (share "baseline" stem)

---

## 8. Validation Checklist

Run this checklist BEFORE submitting your files. Every item must pass.

### 8.1 BPMN Validation
- [ ] Root element is `<definitions>` with BPMN 2.0 namespace
- [ ] `id="Definitions_{AppName}"` on root
- [ ] Single `<process id="Process_{AppName}">` element
- [ ] Every element has `id`, `name`, and `<documentation>`
- [ ] Every `exclusiveGateway` has at least 2 outgoing sequence flows (or is a merge)
- [ ] Conditional flows from gateways have `<conditionExpression>`
- [ ] Default flow uses `default="F_..."` attribute on the gateway
- [ ] No dangling sequence flows (every flow has valid sourceRef and targetRef)
- [ ] Every pool has matching messageFlows to its connected tasks
- [ ] All IDs follow prefix conventions (Section 7)

### 8.2 DMN Validation
- [ ] Root element is `<definitions>` with DMN 1.3 namespace
- [ ] Every non-merge exclusive gateway in BPMN has a corresponding `<decision>`
- [ ] Every decision has `<question>` and `<allowedAnswers>`
- [ ] Every decision has at least one `<informationRequirement>`
- [ ] Decision tables have correct `hitPolicy`
- [ ] Input expressions reference actual code conditions
- [ ] Rules have `<description>` with business rule IDs
- [ ] Decision IDs share word stems with their gateway IDs where possible

### 8.3 UDM Validation
- [ ] Root element validates against `DataModel.xsd`
- [ ] `applicationId` matches the BPMN process ID
- [ ] Every data source has a `<linkedObject>` pointing to its DTO
- [ ] Every DTO field has `name` and `type`
- [ ] Key fields have `isKey="true"`
- [ ] Relationships use valid `sourceRef` and `targetRef` (must be DTO IDs)

### 8.4 Cross-Reference Validation (CRITICAL)
- [ ] **Every BPMN task** that touches data has at least one `<bpmnLink>`
- [ ] **Every exclusive gateway** (except merge gateways) has at least one `<bpmnLink>` with `role="input"`
- [ ] **Every DMN decision** has at least one `<dmnLink>`
- [ ] All `bpmnElementRef` values in bpmnLinks match actual BPMN element IDs exactly
- [ ] All `dmnDecisionRef` values in dmnLinks match actual DMN decision IDs exactly
- [ ] All `objectRef` values in both link types match actual DTO IDs exactly
- [ ] The gateway→decision→DTO chain is complete for every decision-point gateway
- [ ] Gateway bpmnLinks use `role="input"` (gateways evaluate data, they don't produce it)
- [ ] Send tasks have bpmnLinks with `role="output"` to their event DTOs

### 8.5 Cross-File ID Consistency Check

Extract all IDs and verify cross-file references:

```
FROM BPMN: collect all element IDs (Task_*, GW_*, Send_*, etc.)
FROM DMN:  collect all Decision_* IDs
FROM UDM:  collect all DTO_* IDs

VERIFY:
  Every bpmnLink.bpmnElementRef ∈ BPMN element IDs
  Every dmnLink.dmnDecisionRef ∈ DMN decision IDs
  Every bpmnLink.objectRef ∈ UDM DTO IDs
  Every dmnLink.objectRef ∈ UDM DTO IDs
  Every relationship.sourceRef ∈ UDM DTO IDs
  Every relationship.targetRef ∈ UDM DTO IDs
  Every dataSource.linkedObject.objectRef ∈ UDM DTO IDs
```

If ANY cross-file reference points to an ID that doesn't exist in the target file, the files are broken. Fix it before submitting.

---

## 9. Format Reference Example

> **Note**: The examples below use a sample application called "PolicyDrift" purely to
> demonstrate the correct XML format, naming conventions, and cross-reference patterns.
> You will NOT be working on PolicyDrift — apply these same patterns to whatever
> applications you discover in the repository you are analyzing.

### Scale reference (what a medium-complexity app looks like):

- BPMN — 37 process elements, 11 gateways, 58 sequence flows
- DMN — 10 input data nodes, 8 decisions with full decision tables
- UDM — 9 data sources, 12 DTOs, 9 relationships, 45 bpmnLinks (including 11 gateway links), 8 dmnLinks

Your applications may be simpler or more complex. A simple CRUD app might have 5 tasks, 2 gateways, 2 decisions. A complex orchestrator might have 50+ tasks and 20+ gateways. Scale to fit the application.

### Key patterns to replicate:

**1. Gateway→Decision naming alignment:**
```
GW_ConfigCheck     → Decision_ConfigValidation    (stem: "config")
GW_ZipsFound       → Decision_ZipDiscovery        (stem: "zip")
GW_FilesValid      → Decision_ValidateEntries     (stem: "valid")
GW_BaselineExists  → Decision_BaselinePromotion   (stem: "baseline")
```

**2. Gateway bpmnLinks (every decision gateway has one):**
```xml
<udm:bpmnLink objectRef="DTO_AppConfiguration" bpmnElementRef="GW_ConfigCheck" role="input"/>
<udm:bpmnLink objectRef="DTO_FileEntry" bpmnElementRef="GW_SourceExists" role="input"/>
<udm:bpmnLink objectRef="DTO_ZipArchiveContents" bpmnElementRef="GW_ZipsFound" role="input"/>
```

**3. DMN links (every decision has at least one):**
```xml
<udm:dmnLink objectRef="DTO_AppConfiguration" dmnDecisionRef="Decision_ConfigValidation" role="input"/>
<udm:dmnLink objectRef="DTO_FileEntry" dmnDecisionRef="Decision_PathDerivation" role="input"/>
```

**4. Complete chain example (GW_ConfigCheck):**
```
BPMN:  <exclusiveGateway id="GW_ConfigCheck" name="Config Set?"/>
DMN:   <decision id="Decision_ConfigValidation" name="Configuration Validation (BR-001)">
         <informationRequirement><requiredInput href="#InputData_Config"/></informationRequirement>
       </decision>
UDM:   <udm:bpmnLink objectRef="DTO_AppConfiguration" bpmnElementRef="GW_ConfigCheck" role="input"/>
       <udm:dmnLink objectRef="DTO_AppConfiguration" dmnDecisionRef="Decision_ConfigValidation" role="input"/>
```

The DTO_AppConfiguration connects the gateway to the decision through data flow. Unity Studio's reconciliation sees that GW_ConfigCheck and Decision_ConfigValidation share the stem "config", auto-links the gateway to the decision, and then propagates the DTO link from the dmnLink to the gateway's bpmnLink.

---

## Common Mistakes to Avoid

1. **Missing gateway bpmnLinks** — The #1 error. If a gateway has no bpmnLinks, it appears as a disconnected decision point with no data context. ALWAYS add them.

2. **Using made-up IDs in cross-references** — Every `bpmnElementRef` and `dmnDecisionRef` must be copy-pasted from the actual BPMN/DMN file. Never guess.

3. **Forgetting merge gateways** — When two paths converge, you need a merge gateway. These do NOT need DMN decisions (they're not evaluating conditions).

4. **Inconsistent naming between gateway and decision** — If you name a gateway `GW_IsValid` and a decision `Decision_CheckComplete`, fuzzy matching will fail. Use shared vocabulary.

5. **Missing dmnLinks** — Every decision must link to at least one DTO. A decision without data input is meaningless.

6. **Wrong DMN namespace** — Use `https://www.omg.org/spec/DMN/20191111/MODEL/` (note: `https`, not `http`; and the trailing `/`).

7. **Wrong BPMN namespace** — Use `http://www.omg.org/spec/BPMN/20100524/MODEL` (note: `http`, not `https`; NO trailing `/`).

8. **Putting pseudo-code in decision tables** — Use actual code expressions from the source, not descriptions of what the code does.

9. **Missing documentation elements** — Every BPMN element should have `<documentation>` with the source file and line reference. This is how reviewers trace back to code.

10. **Forgetting the applicationId on UDM root** — The `applicationId="Process_{AppName}"` attribute links the UDM to its BPMN process. Without it, Unity Studio can't associate them.
