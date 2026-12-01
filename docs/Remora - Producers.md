# Remora - Producers

## **Overview**

Producers in Remora define how data is extracted from sources and specify the structure and characteristics of that data. They act as the data extraction layer between sources and consumers, providing schema definition, data transformation, and security controls.

Each producer configuration specifies:

- **Data source connection** (which source to use)
- **Data schema** (dimensions)
- **Extraction settings** (file type, compression type, SQL tables, processing options and more)
- **Security controls** (data classification and masking)

## **Core Components**

### **Producer Structure**

All producers follow this basic structure:

```json
{
  "$schema": "https://raw.githubusercontent.com/ForzaLabs/remora-public/refs/heads/main/json_schemas/producer-schema.json",
  "name": "producer-name",
  "description": "Producer description",
  "source": "source-name",
  "settings": {/* extraction settings */ },
  "dimensions": [/* field definitions */ ]
}
```

### **Producer Types by Source Engine**

| Source Engine | Data Type | Use Cases |
| --- | --- | --- |
| `local` | Files (JSON, CSV, Excel, XML, etc.) | Development, testing, file-based processing |
| `aws-s3` | Cloud storage files | Data lakes, archives, distributed file processing |
| `aws-redshift` | SQL tables/views | Data warehousing, analytics, structured data |
| `delta-share` | Shared datasets | Cross-organization data sharing |
| `http-api` | REST API responses | External services, SaaS integrations |

### **Environment Variables in Settings**

Any string in `settings` can read an environment variable as `${VAR}`, in whole or in part, the same
way a source's `authentication` does (see the Sources guide):

```json
{
  "settings": {
    "fileKey": "${INBOX}/claims_%.csv",
    "fileType": "CSV",
    "delimiter": "${CLAIMS_DELIMITER:-,}"
  }
}
```

`${VAR:-default}` gives a fallback and `$${` is a literal `${`. A variable that is not set, with no
default, fails `npx @forzalabs/remora compile` and the run, naming it and the setting. References are resolved when
the producer is read, never stored in the loaded configuration. The older `{VAR}` form is not read in
`settings`. A dimension's `mask` reads a variable the same way, e.g. `"mask": "${MASK_MODE}"`.

### **Per-Environment Overrides**

A producer can carry `environments`, like a source: when `REMORA_ENV` names one, that block is
merged over the producer. `settings` merges key by key; `source`, `dimensions` and `description` are
replaced. `name` cannot change.

```json
{
  "name": "claims",
  "source": "warehouse",
  "settings": { "sqlTable": "billing.claims", "fileKey": "claims.csv", "fileType": "CSV" },
  "dimensions": [{ "name": "claim_id", "type": "string", "pk": true }],
  "environments": {
    "dev": { "source": "local-samples" }
  }
}
```

A producer may set `sqlTable` and `fileKey` together: a SQL source reads `sqlTable`, a file source
reads `fileKey` (and `fileType`). This is how a producer survives its source switching between SQL
and files per environment, whether the switch is in the producer's `environments` (as above) or in
the source's. `npx @forzalabs/remora compile` checks every environment, each producer against its source's
variant in that environment.

---

## **File-Based Producers**

File-based producers work with local files or S3 storage, supporting various file formats.

### **Common Configuration Schema**

```json
{
  "$schema": "https://raw.githubusercontent.com/ForzaLabs/remora-public/refs/heads/main/json_schemas/producer-schema.json",
  "name": "file-producer",
  "description": "File-based data producer",
  "source": "local",
  "settings": {
    "fileKey": "data-file.csv",
    "fileType": "CSV",
    "delimiter": ",",
    "hasHeaderRow": true},
  "dimensions": [/* field definitions */ ]
}
```

### **Settings Properties**

| Property | Required | Description | Example |
| --- | --- | --- | --- |
| `fileKey` | ✅ | File name or path pattern | `"data.csv"`, `"files/data%.json"` |
| `fileType` | ✅ | File format type | `"CSV"`, `"JSON"`, `"JSONL"`, `"XLSX"`, `"XLS"`, `"XML"`, `"TXT"`, `"PARQUET"`, `"FIXED"` |
| `delimiter` | ❌ | CSV delimiter character | `","`, `";"`, `"\t"` |
| `hasHeaderRow` | ❌ | Whether CSV/TXT has header row. For `FIXED` it defaults to `false` — set it to `true` only if the file starts with a line to skip | `true`, `false` |
| `recordSelector` | ❌ | `FIXED`: read only the lines whose marker at a given position matches, optionally asserting a `minLength` | `{ "position": { "start": 1, "length": 1 }, "equals": "D", "minLength": 2400 }` |
| `trimValues` | ❌ | Whether values are trimmed of leading and trailing whitespace as they are read. Defaults to `true` everywhere but `JSON`/`JSONL`. See [Whitespace and padding](#whitespace-and-padding). | `true`, `false` |
| `sheetName` | ❌ | Excel sheet name to read | `"Sheet1"`, `"Data"` |
| `xmlRecordPath` | ❌ | XML: which element is one record. Omitted, Remora finds the repeating element itself — see [XML Files](#xml-files) | `"..claim"`, `"feed.claims.claim"` |
| `jsonRecordPath` | ❌ | JSON: where the records sit inside one document. Omitted, Remora reads the document's own shape — see [JSON Files](#json-files) | `"entry[].resource"`, `"..resource"` |
| `compressionType` | ❌ | Decompress the source file before parsing | `"GZ"`, `"ZIP"`, `"TAR"` |
| `startRow` | ❌ | Excel: 1-indexed row to start reading from | `1`, `3` |
| `startColumn` | ❌ | Excel: 1-indexed column to start reading from | `1`, `2` |

### **Supported File Types**

### **CSV Files**

```json
{
  "settings": {
    "fileKey": "customers.csv",
    "fileType": "CSV",
    "delimiter": ",",
    "hasHeaderRow": true}
}
```

### **JSON Files**

```json
{
  "settings": {
    "fileKey": "transactions.json",
    "fileType": "JSON"
  }
}
```

A JSON file is read one record at a time, so its size is not a limit: a document far larger than
memory reads the same way a small one does, and so does a `sample` of it.

#### Which value is one record

With no setting, Remora reads the file for what it is:

| The file | Reads as |
| --- | --- |
| An array at the root — `[{…},{…}]` | one record per entry |
| Several values at the root, one per line (NDJSON in a `.json`) | one record per value |
| A single object — a Bundle, an API envelope | **one record**, the whole document |

Set `jsonRecordPath` to read a document's records out of it instead. It takes the same two forms
`xmlRecordPath` does, over keys rather than elements:

| Form | Matches |
| --- | --- |
| `entry[].resource` | the `resource` of every entry of the root's `entry` array |
| `..resource` | a `resource` key **wherever it sits** below the root |

An array is transparent to the path, so `entry` and `entry[]` address the same place and reading an
array reads its entries, one record each. A path that matches nothing stops the run with an error
naming the path; an unreadable file is never quietly read as an empty one.

A single document is held while it is read, so one larger than 4 MB stops with an error asking for
`jsonRecordPath` rather than reading on into memory. Name where its records sit and the size of the
file stops mattering.

A file cut short — one that ends inside an object, an array or a string, as a transfer that did not
finish leaves it — stops the run with an error naming the file, rather than reading as the records
before the cut.

```json
{
  "settings": {
    "fileKey": "bundle.json",
    "fileType": "JSON",
    "jsonRecordPath": "entry[].resource"
  }
}
```

### **JSON Lines (JSONL/NDJSON)**

```json
{
  "settings": {
    "fileKey": "events.jsonl",
    "fileType": "JSONL"
  }
}
```

### **Nested Values and Repeating Levels**

A `JSON`, `JSONL` or `XML` record is a document, not a row: the value you want often sits a level or
two down. A dimension says where with `path`.

```json
{
  "settings": { "fileKey": "claims.jsonl", "fileType": "JSONL" },
  "dimensions": [
    { "name": "claim_id",     "type": "string", "path": "id", "pk": true },
    { "name": "patient_id",   "type": "string", "path": "patient.reference" },
    { "name": "service_date", "type": "string", "path": "billablePeriod.start" }
  ]
}
```

| Rule | |
| --- | --- |
| Dots descend into objects | `patient.reference` reads the `reference` key of the `patient` object |
| A `path` replaces `alias` | the path *is* the address |
| No `path` | the dimension reads its own key (or its `alias`), exactly as it always has |
| A path matching nothing | reads `null`, the way any missing value does — `nullable` covers it |
| A path landing on an object or a list | the value arrives whole, as JSON text |
| `[]` | marks a repeating level, and belongs only on a group (below) |

A path is a **static location and nothing more**: no filters, no conditions, no computed steps.
Anything computed belongs in a consumer field `transform`. `path` is refused at compile on a CSV,
TXT, Excel, Parquet or FIXED producer, which address a value by column or by `position` instead.

#### One document, many rows

A document usually holds a list where the dataset wants a row each. A **group** — a dimension
declaring its own `dimensions` — fans it out: its `path` ends in `[]`, the array's own length is how
many records the document produces, and each child's `path` is read inside **one entry**.

```json
{
  "name": "line",
  "path": "item[]",
  "emit": "rows",
  "occurrenceField": "line_index",
  "dimensions": [
    { "name": "line_no",     "type": "number", "path": "sequence" },
    { "name": "line_amount", "type": "number", "path": "net.value" }
  ]
}
```

A claim document carrying two items comes out as two records:

```json
{"claim_id":"CLM-1","patient_id":"Patient/7","line_index":0,"line_no":1,"line_amount":10.5}
{"claim_id":"CLM-1","patient_id":"Patient/7","line_index":1,"line_no":2,"line_amount":4}
```

This is the same `emit: "rows"` a fixed-width group declares (see [Occurrences as
Rows](#occurrences-as-rows)), located by a path instead of by a column, so what holds there holds
here: the children keep their **own names**, every dimension outside the group **repeats** on each
record, and `occurrenceField` names the generated index field — default `{group}Occurrence`,
counted from `indexFrom`.

Notes:

- **One group per producer.** Two repeating levels would multiply their entries together: read the
  second array with a producer of its own and join them in a consumer. A group inside a group is
  refused for the same reason.
- **The `[]` goes on the end of the group's path**, once — the group *is* the array.
- **No `occurs`**: the array's length is the count, so a declared one could only disagree with the
  document.
- **Empty entries are dropped** by default, as they are in a fixed-width group. Set
  `skipEmptyOccurrences: false` to keep them. A document whose array is missing or empty produces no
  record at all.
- A `"meta": "lineCount"` field still means the **source line**, so the records fanned out of one document
  share it. Dataset row counts (`min_rows`/`max_rows`) count output records.
- A child declaring no `path` reads its own key inside the entry, exactly as a dimension outside the
  group reads its own key in the document.
- An XML record carrying the repeated tag **once** stages it as the value rather than as a list of
  one, and is read as a single entry — so one-line and two-line records read the same way.

#### An array of plain values

Where the entries are values rather than objects — a repeated text-only XML tag, a JSON array of
strings — there is no key inside an entry to address. A child reads the entry **itself** with
`"path": "."`:

```xml
<account id="A-1">
  <tag>finance</tag>
  <tag>vip</tag>
</account>
```

```json
{
  "name": "tags",
  "path": "tag[]",
  "emit": "rows",
  "occurrenceField": "tag_index",
  "dimensions": [
    { "name": "tag_value", "type": "string", "path": "." }
  ]
}
```

```json
{"account_id":"A-1","tag_index":0,"tag_value":"finance"}
{"account_id":"A-1","tag_index":1,"tag_value":"vip"}
```

`.` is only a path **inside** a fanned-out group, where the value it names is one entry. On a
dimension reading the record it would name the whole record, and on the group itself it would name
no array to fan out — both are refused at compile.

### **Excel Files**

```json
{
  "settings": {
    "fileKey": "report.xlsx",
    "fileType": "XLSX",
    "sheetName": "Data"
  }
}
```

### **XML Files**

```json
{
  "settings": {
    "fileKey": "accounts.xml",
    "fileType": "XML"
  }
}
```

An XML file is read one record at a time, so its size is not a limit: a file far larger than memory
reads the same way a small one does, and so does a `sample` of it.

#### Which element is one record

By default Remora works it out from the file: it reads until it sees the same element name twice at
the same level under the root, and that element is the record. For the file below that is
`<account>`, and the producer needs no setting at all.

Set `xmlRecordPath` when that guess is wrong — a wrapper element that happens to repeat, the same
tag name used at two levels — or when nothing repeats. It takes two forms:

| Form | Matches |
| --- | --- |
| `..account` | an `<account>` element **wherever it sits**, at any depth |
| `feed.accounts.account` | **only** that exact path, anchored at the root element |

Steps are separated by dots, not slashes, and an anchored path starts with the **root element's own
name**: for a file whose root is `<accounts>`, that is `accounts.account`. A plain `account` is
anchored too, so it matches nothing unless `<account>` is itself the root — write `..account` to
match it at any depth. A path that matches no element stops the run with an error naming the path;
an unreadable file is never quietly read as an empty one.

The same happens when the setting is omitted and nothing repeats in the first 4 MB: the read stops
with an error asking for `xmlRecordPath`, rather than reading on. A file whose root holds a single
record is read as that one record.

#### What a record decodes to

Given this file:

```xml
<accounts>
    <account id="A-1" plan="pro">
        <name>Alice Rossi</name>
        <monthly_spend>1200.50</monthly_spend>
        <address>
            <city>Milan</city>
            <region>Lombardy</region>
        </address>
        <tag>finance</tag>
        <tag>vip</tag>
        <price currency="EUR">12.50</price>
    </account>
</accounts>
```

each `<account>` becomes one record, which the producer's dimensions read **by key**:

| Shape in the file | Key | What the dimension reads |
| --- | --- | --- |
| Attribute — `id="A-1"` | `@_id` | `A-1`. Address it with `"alias": "@_id"` |
| Text-only element — `<name>Alice Rossi</name>` | `name` | `Alice Rossi` |
| Nested element — `<address>…</address>` | `address` | the element as JSON text: `{"city":"Milan","region":"Lombardy"}` |
| Tag repeated in the record — `<tag>` twice | `tag` | a JSON list: `["finance","vip"]` |
| The same tag occurring **once** in a record | `tag` | the bare value, `finance` — a list only where the record repeats it |
| Element with attributes **and** text — `<price currency="EUR">12.50</price>` | `price` | JSON text, the element's own text under `#text`: `{"@_currency":"EUR","#text":"12.50"}` |
| Empty element — `<note/>` or `<note></note>` | `note` | the empty string |
| An element this record does not carry | — | `null`, or the type's empty value if the dimension declares `nullable: false` |

Four rules hold across all of them:

- **Values arrive as text, and the dimension's declared `type` is what casts them.** Nothing is
  guessed from the file, so `<code>007</code>` reaches a `string` dimension as `007` and not as `7`,
  and `<amount>12.50</amount>` reaches a `number` dimension as `12.5`.
- **Whitespace is trimmed** from both ends of every value. A newline *inside* a value is kept, and
  the record stays whole around it.
- **Entities and CDATA are decoded**: `&amp;` reads as `&`, and a `<![CDATA[…]]>` section reads as
  its contents.
- **Attributes come first** in the record, ahead of the child elements. Every read is by key, so
  this only affects the order `discover` lists the fields in.

#### Addressing a value inside a record

A dimension reads **one key** of the record unless it declares a `path`, which addresses a value
further in: `"path": "address.city"` reads the `<city>` of the `<address>` element, and a repeated
tag can be fanned out into one record each. It works on XML exactly as it does on JSON — see
[Nested Values and Repeating Levels](#nested-values-and-repeating-levels).

`alias` is still one key and never a path: `"alias": "address.city"` names no key and reads as
`null`. Where a dimension declares no path, a key holding a nested element or a repeated tag gets
the whole thing as JSON text, as in the table above, which keeps the value intact and re-parsable
downstream instead of losing it.

The same applies to `#text`: an element carrying both attributes and text is read whole, not as its
text alone.

#### Dimensions and heterogeneous files

An XML file has no header, so the dimensions a producer declares are the record's shape. A dimension
whose key is missing from the **first** record is named in a warning and read as missing from then
on, which is what lets a feed whose records differ from each other be read at all. Check that
warning when a column comes back entirely null — a typo'd dimension name looks exactly like an
element the file does not have.

A producer reading the file above:

```json
{
  "settings": {
    "fileKey": "accounts.xml",
    "fileType": "XML",
    "xmlRecordPath": "..account"
  },
  "dimensions": [
    { "name": "account_id", "alias": "@_id", "type": "string", "pk": true },
    { "name": "plan", "alias": "@_plan", "type": "string" },
    { "name": "name", "type": "string" },
    { "name": "monthly_spend", "type": "number" },
    { "name": "address", "type": "string" },
    { "name": "tag", "type": "string" }
  ]
}
```

### **Text Files**

```json
{
  "settings": {
    "fileKey": "log.txt",
    "fileType": "TXT",
    "delimiter": "\t",
    "hasHeaderRow": false}
}
```

### **Fixed-Width Files (FIXED)**

A fixed-width (positional) flat file has no delimiter and no header: every field is identified by where it sits in the line. Each dimension declares a `position`, and that position *is* the mapping — `alias` and `delimiter` are unused.

Coordinates are **1-based and inclusive**, exactly how a file layout spec is written ("columns 21-30"). Give the width as either `length` or `end` (never both):

| Property | Required | Description | Example |
| --- | --- | --- | --- |
| `position.start` | ✅ | 1-based position of the field's first character | `21` |
| `position.length` | ⚠️ | How many characters the field spans (or use `end`) | `10` |
| `position.end` | ⚠️ | 1-based position of the field's last character, inclusive (or use `length`) | `30` |

```json
{
  "settings": {
    "fileKey": "claims.txt",
    "fileType": "FIXED"
  },
  "dimensions": [
    { "name": "member_id", "type": "string", "position": { "start": 1, "length": 12 } },
    { "name": "service_date", "type": "datetime", "format": "YYYYMMDD", "position": { "start": 13, "length": 8 } },
    { "name": "amount", "type": "number", "position": { "start": 21, "end": 30 } }
  ]
}
```

Notes:

- Values are **trimmed**, so space- and zero-padded fields (`"0000123.45"`, `"ABC   "`) read as their real value. A field that is entirely padding reads as `null` — or as its type's empty value, if the dimension declares `nullable: false`.
- Gaps are fine: filler columns you don't map simply have no dimension. Overlaps are fine too — a composite field and its subfields can both be declared.
- Combine `position` with `format` to parse dates written as bare digits, as in `service_date` above. Day-of-year ("Julian") dates use `DDD`: `"format": "YYYYDDD"` reads `2007305` as 1 November 2007.
- An amount written **without its decimal point** — `0012345` meaning `123.45`, the way a COBOL `PIC S9(7)V99` field is written — needs `scale`. See [Implied decimals](#implied-decimals).
- An amount whose **sign is written in the last byte** — `123J` meaning `-1231`, the way a signed COBOL `DISPLAY` field is — needs `sign`. See [Written signs](#written-signs).
- A dimension marked `sourceFilename` needs no `position`: it isn't in the line.
- A feed unloaded from a mainframe has to be converted before any of this reads — ASCII, display digits, one record per line. See [Mainframe unloads](#mainframe-unloads).
- `discover` cannot be used on a `FIXED` producer — a positional layout can only come from the file's spec. Use `sample` to check that your positions line up. If the spec is a COBOL copybook, [`import-copybook`](#importing-a-cobol-copybook) writes the whole producer from it.

### **Repeating Groups (OCCURS)**

Flat files transcribed from a COBOL copybook repeat a segment of fields a fixed number of times — three address slots, 36 reimbursement rows. Declaring each occurrence by hand means writing the same fields once per slot, with every offset shifted. A **group dimension** declares them once instead: a dimension that carries its own nested `dimensions` and no `type` of its own.

```json
{
  "name": "addr",
  "description": "Address segment, 3 occurrences",
  "position": { "start": 32, "length": 30 },
  "occurs": 3,
  "dimensions": [
    { "name": "street",  "type": "string", "position": { "start": 1,  "length": 20 } },
    { "name": "state",   "type": "string", "position": { "start": 21, "length": 2 } },
    { "name": "zip",     "type": "string", "position": { "start": 23, "length": 5 } }
  ]
}
```

Two rules carry the whole feature:

- **The group's `position` is the extent of ONE occurrence** — `start` is where the *first* occurrence begins, and `length` is the bytes *per occurrence*, not the group's whole span. (The `end` form means the same thing: `{ "start": 32, "end": 61 }` is occurrence 1 only.)
- **A child's `position` is relative to its occurrence**, so it reads exactly as the copybook writes it: `street` is characters 1-20 *of an address*, not of the line.

The group expands into one dimension per (occurrence × child) when the project loads — `addr0Street`, `addr0State`, `addr0Zip`, `addr1Street`, … `addr2Zip` above, at 32-51, 52-53, 54-58, then 62-81, … 114-118. Everything downstream sees plain dimensions, so a group changes nothing about how consumers, transforms, validations or exports work: it is purely a way to write the layout once.

| Property | Required | Description | Example |
| --- | --- | --- | --- |
| `dimensions` | ✅ | The fields that repeat, each `position` relative to one occurrence | see above |
| `position` | ✅ | Extent of **one** occurrence: `start` of the first, `length` per occurrence | `{ "start": 32, "length": 30 }` |
| `occurs` | ❌ | Number of occurrences. Default `1`, max `1000`. An object when the count varies per line — see [Variable Occurrences](#variable-occurrences-and-anchoring) | `3` |
| `indexFrom` | ❌ | First index used in generated names: `0` (default) or `1` | `1` |
| `naming` | ❌ | Name template. Tokens `{group}`, `{index}`, `{field}`, `{Field}` (capitalized), plus `{index1}`…`{indexN}` inside a nested group. `{index}` is required unless `occurs` is `1`. Default `{group}{index}{Field}` | `{group}_{index}_{field}` → `addr_0_street` |

Notes:

- A group **expands in place**, at its own index, so the columns follow the physical order of the record. A dimension declared after the group stays after it.
- A group carries no `type`, `alias`, `pk`, `mask`, `synth`, `format` or `sourceFilename` — it produces no column of its own, so those belong on its children.
- `occurs: 1` is useful on its own: a group is then simply a way to **structure** a segment of the layout, and with `"naming": "{field}"` the children keep their own names.
- Unpopulated occurrences read as `null`, exactly like any all-padding field.
- A child position that doesn't fit inside one occurrence is rejected — that is the classic transcription slip, an absolute offset pasted where a relative one belongs.
- Groups **nest**, the way a copybook's `OCCURS` clauses do — see [Nested groups](#nested-groups).

### **Nested Groups**

A copybook nests `OCCURS` clauses routinely — an address segment that repeats, each occurrence holding two phone slots that repeat in turn. A group's child may itself be a group, and the same two rules apply one level down: its `position` is the extent of **one** of its own occurrences, measured **relative to one occurrence of the group it sits in**.

```json
{
  "name": "addr",
  "position": { "start": 1, "length": 30 },
  "occurs": 2,
  "dimensions": [
    { "name": "street", "type": "string", "position": { "start": 1, "length": 10 } },
    {
      "name": "phone",
      "position": { "start": 11, "length": 10 },
      "occurs": 2,
      "dimensions": [
        { "name": "area", "type": "string", "position": { "start": 1, "length": 3 } },
        { "name": "num",  "type": "string", "position": { "start": 4, "length": 7 } }
      ]
    }
  ]
}
```

Each level names what the level below it generated, so the default template gives `addr0Street`, `addr0Phone0Area`, `addr0Phone0Num`, `addr0Phone1Area`, … `addr1Phone1Num` — ten dimensions at columns 1-10, 11-13, 14-20, 21-23, 24-30, then 31-40, 41-43, … 54-60.

Notes:

- Inside a nested group's `naming`, **`{index}` is that group's own occurrence** and `{index1}`…`{indexN}` reach N levels outward, for a template that wants the outer index somewhere of its own: `"naming": "{group}{index1}_{index}_{field}"` on `phone` above gives `phone0_1_area`.
- All of a nested group's occurrences must fit inside **one** occurrence of the group it sits in. `phone` above takes columns 11-30 of a 30-character address, and a position that runs past the end is rejected.
- `occurs` is capped at 1000 **per level**, so a group nested in another is bounded at the product.
- A nested group repeats a **fixed** number of times: `occurs` as an object, and `emit`, belong to the outermost group only. A per-line count can only be read along the line, not inside another group's occurrence.
- Everything else is unchanged: the whole tree flattens to plain positioned dimensions when the project loads, so nothing downstream knows a group was nested.

### **Occurrences as Rows**

By default a group's occurrences become **columns** — `addr0Street`, `addr1Street`, `addr2Street`. `"emit": "rows"` turns them into **records** instead: one output record per occurrence, which is usually what you want from a slot list that is mostly empty.

```json
{
  "name": "addr",
  "position": { "start": 39, "length": 30 },
  "occurs": 3,
  "emit": "rows",
  "occurrenceField": "addr_occurrence",
  "dimensions": [
    { "name": "street", "type": "string", "position": { "start": 1,  "length": 20 } },
    { "name": "state",  "type": "string", "position": { "start": 21, "length": 2 } }
  ]
}
```

One line with two populated addresses comes out as two records:

```json
{"id":"USR-1","addr_occurrence":0,"street":"12 MAIN ST","state":"OR","plan":"free"}
{"id":"USR-1","addr_occurrence":1,"street":"7 ELM AVE","state":"WA","plan":"free"}
```

The children keep their **own names** (there is no index to tell them apart, so `naming` defaults to `{field}` and a `{index}` token is rejected), every dimension outside the group **repeats** on each record, and a generated field carries the occurrence index.

| Property | Required | Description | Example |
| --- | --- | --- | --- |
| `emit` | ❌ | `columns` (default) or `rows` | `"rows"` |
| `occurrenceField` | ❌ | Name of the generated occurrence-index field. Default `{group}Occurrence` | `"addr_occurrence"` |
| `skipEmptyOccurrences` | ❌ | Drop occurrences whose fields are all empty. Default `true` | `false` |

Notes:

- **At most one group per producer** may fan out — two would multiply their occurrences together.
- Records stay flat, so CSV/TXT export, `pivot`, `distinctOn`, transforms and validations all keep working exactly as they do on any other producer.
- Empty occurrences are dropped by default: a layout reserving 121 slots usually populates a handful, and the empty records would bury the real ones. Set `skipEmptyOccurrences: false` to keep them.
- A `"meta": "lineCount"` field still means the **source line**, so the records fanned out of one line share it. Dataset row counts (`min_rows`/`max_rows`) count output records, which is what fanning out changes.
- `indexFrom` numbers the occurrences here too, as the value of the occurrence field rather than part of a name.

### **Variable Occurrences and Anchoring**

Some layouts repeat a segment a number of times that **changes from line to line** — 34 reimbursement rows on one record, 36 on the next. Every field after such a block sits at a different column on almost every line, so an absolute `position` there doesn't fail: it reads plausible, wrong values. Two properties close that gap.

**`occurs` as an object** declares a count the line decides:

```json
{
  "name": "reimb",
  "position": { "start": 500, "length": 24 },
  "occurs": { "min": 34, "max": 36, "while": { "position": { "start": 1, "length": 1 }, "equals": "R" } },
  "dimensions": [ ... ]
}
```

```json
{
  "name": "progId",
  "position": { "after": "reimb", "length": 18 },
  "occurs": { "from": "$slotCount", "max": 61 },
  "dimensions": [ ... ]
}
```

| Property | Required | Description | Example |
| --- | --- | --- | --- |
| `occurs.max` | ✅ | Upper bound, and **how many columns the group generates** | `36` |
| `occurs.min` | ❌ | Occurrences every line has, whatever the rule reports. Default `0` | `34` |
| `occurs.while` | ⚠️ | Take occurrences while this marker matches. Its `position` is relative to one occurrence, like a child's | `{ "position": { "start": 1, "length": 1 }, "equals": "R" }` |
| `occurs.from` | ⚠️ | Read the count from an earlier dimension, referenced with `$`. Floored at `min`, capped at `max` | `"$slotCount"` |

Exactly one of `while` / `from` is required, and `max` is mandatory in both forms: the output columns have to be knowable before a single line is read.

**`position.after`** anchors a position to the end of a group's *actual* occurrences on that line, instead of to the start of the line:

```json
{ "name": "plan_code", "type": "string", "position": { "after": "progId", "length": 10 } }
```

`after` replaces `start`. To sit further into the anchored region, keep `start` as an offset inside it: `{ "after": "progId", "start": 11, "length": 2 }` reads characters 11-12 after the block. It must name a **group declared earlier** in the layout, and both groups and plain dimensions can use it.

Notes:

- **The column set stays fixed at `max`.** A line carrying fewer occurrences reads the missing ones as `null` — never as the characters of whatever follows the block.
- Only producers that need it pay for it: positions are still resolved once, and only a layout with a variable group or an `after` anchor is resolved per line.
- A dimension declared after a variable group but pinned to an absolute column is **warned** about at compile, not rejected — a layout is free to leave a variable block last, or to pad records to a fixed length.
- `occurs.from` must reference a single field at an absolute position, declared before the group: the count has to be readable before the occurrences it counts.

### **Flag Bitmaps**

Flat files often pack a set of yes/no indicators into one string, one character each (`"01101000"`). `flags` decodes such a field into one dimension per character, named after each flag:

```json
{
  "name": "addressUse",
  "type": "string",
  "position": { "start": 40, "length": 8 },
  "flags": ["mailing", "home", "billing", "emergency", "work", "school", "temp", "other"]
}
```

That yields `addressUseMailing` … `addressUseOther`, each a 1-character slice starting at `position.start`. `flags` must list exactly one name per character the dimension spans.

Each character is **sliced, never interpreted**, so a value that isn't strictly binary survives as itself (`"3"` stays `"3"`) — decode the characters into real values downstream with a consumer `conditional` or `code_lookup` transform if you need to.

Use `naming` to shape the generated names, with the tokens `{field}`, `{Field}`, `{flag}` and `{Flag}` — e.g. `"naming": "{field}_{flag}"` gives `addressUse_mailing`. `flags` works on a `string` dimension, including one inside a repeating group, where the group's naming applies first.

### **Mixed Record Types (H/D/T)**

Flat files often interleave record types in one file — a header, many detail records and a trailer — that share no layout. `recordSelector` reads only the lines whose marker matches, so one producer describes exactly one record layout:

```json
{
  "settings": {
    "fileKey": "claims.txt",
    "fileType": "FIXED",
    "recordSelector": {
      "position": { "start": 1, "length": 1 },
      "equals": "D"
    }
  }
}
```

Every other line (the `H` header and `T` trailer above) is dropped before parsing. `equals` also takes a list (`["D", "E"]`) when several record types share the same layout. To read the header or trailer records too, add a second producer over the same file with its own selector and positions, and combine them in a consumer.

A matching marker only says the line *claims* to be that record type, not that all of it is there. `minLength` asserts the rest of it is:

```json
{
  "settings": {
    "recordSelector": {
      "position": { "start": 1, "length": 1 },
      "equals": "D",
      "minLength": 2400,
      "onLengthMismatch": "skip"
    }
  }
}
```

A matching line shorter than `minLength` is dropped and logged at debug level (`"skip"`, the default), or fails the run (`"onLengthMismatch": "fail"`). Without it a truncated record parses into a plausible half-record whose missing tail reads as `null`. The check applies only to lines the marker already matched, so a short header or trailer is unaffected.

| Property | Required | Description | Example |
| --- | --- | --- | --- |
| `position` | ✅ | Where the record-type marker sits in the line | `{ "start": 1, "length": 1 }` |
| `equals` | ✅ | Marker value(s) to keep, compared against the trimmed marker | `"D"`, `["D", "E"]` |
| `minLength` | ❌ | Shortest a valid line of this record type can be, in characters | `2400` |
| `onLengthMismatch` | ❌ | What to do with a matching line that is too short | `"skip"` (default), `"fail"` |

### **Mainframe Unloads**

Remora does not connect to VSAM. A VSAM file is reached through z/OS access-method calls, not as a byte stream, so there is nothing at the other end of a connection to read. What Remora reads is the **unload**: the flat file an `IDCAMS REPRO` step writes, described by the COBOL copybook of the record it holds. Producing that unload, and converting it, belongs on the mainframe side of the handover — Remora's side starts at the file that arrives.

**The unload has to arrive as ASCII display data.** That is a requirement of reading a mainframe feed, not a preference. Before the file leaves z/OS, a conversion step — the `DFSORT`/`OUTREC` job most shops already run, or the equivalent in whichever sort product is installed — has to do three things:

- **Translate the record from EBCDIC to ASCII.** Remora reads the file as text and carries no EBCDIC codepage.
- **Expand every `COMP-3` (packed decimal) and `COMP` (binary) field to display digits**, each at the DISPLAY width of its `PIC` clause. Packed decimal holds two digits per byte and binary holds no digits at all, so there are no characters at those columns for a positional read to address.
- **Write one record per line**, newline-terminated, each record padded to its full width. `RECFM=FB` writes no separator between records and `RECFM=VB` prefixes each record with a 4-byte RDW; neither of those is a line.

Nothing else about the record has to change, and nothing else should. An overpunched sign and an implied decimal point are ordinary characters once the record is ASCII, and Remora reads both as the copybook spells them — see [Implied decimals](#implied-decimals) and [Written signs](#written-signs). Ask for the layout itself to be left exactly as the copybook describes it: the columns are what the producer is written from, so a conversion that re-aligns, re-orders or trims fields makes the copybook wrong.

**Positions are counted in characters**, everywhere in a `FIXED` producer. In a converted single-byte record a character is a byte and both agree with the copybook's offsets — which is why the conversion happens before the file is sent, rather than being described in the layout.

If a feed arrives unconverted:

| What arrives | What happens |
| --- | --- |
| A record still in EBCDIC | No column reads as itself: text fields hold unrelated characters and numeric ones fail on them. Sample a first delivery before trusting it. |
| `RECFM=FB`, no newlines | The whole file reads as one very long line, so only the first record's columns land anywhere. |
| `RECFM=VB`, no newlines | The same, and each record's four RDW bytes shift every position after them. |
| A `COMP-3` or `COMP` field | `npx @forzalabs/remora compile` fails, naming the dimension and the conversion the feed needs. [`import-copybook`](#importing-a-cobol-copybook) writes `"usage": "comp-3"` (or `"comp"`) on such a field for exactly that reason: once the conversion job expands it, delete `usage` and the producer compiles. |

`COMP-1` and `COMP-2` (floating point) are not supported, converted or not: `import-copybook` refuses a copybook that declares one rather than writing a field that cannot be read.

**What to ask for.** One request to the team that owns the job covers it — an `IDCAMS REPRO` unload of the file, converted to ASCII with `COMP-3` and `COMP` fields expanded to display digits, written as newline-delimited records of fixed length, together with the copybook that describes the record. With the copybook in hand, [`import-copybook`](#importing-a-cobol-copybook) writes the producer from it.

### **Importing a COBOL Copybook**

A fixed-width feed unloaded from a mainframe comes with a COBOL copybook, and the copybook is the only place the width, the implied decimals and the written sign of each field are stated. `import-copybook` reads it and writes the producer:

```bash
# Write remora/producers/p_orders.json from the copybook
npx @forzalabs/remora import-copybook ./layouts/ORDERS.cpy -n p_orders

# Without -n, the producer is named after the copybook file ("ORDERS.cpy" -> "p_orders")
npx @forzalabs/remora import-copybook ./layouts/ORDERS.cpy
```

The parse is deterministic, never inferred: level numbers, `PIC` clauses, `USAGE`, `OCCURS` (fixed and `DEPENDING ON`) and `REDEFINES`. **Every `position` is computed from the PIC widths**, so no offset is transcribed by hand — which is the point of the command on a layout of several hundred fields.

| Copybook | Producer |
| --- | --- |
| `PIC X(12)` | `"type": "string"`, `"position": { "length": 12 }` |
| `PIC 9(8)` | `"type": "number"` |
| `PIC S9(7)V99` | `"type": "number"`, `"scale": 2`, `"sign": "overpunch"` |
| `PIC S9(5) SIGN IS TRAILING SEPARATE` | `"type": "number"`, `"sign": "trailing"`, one character wider |
| `PIC ZZ,ZZ9.99` | `"type": "string"` — an edited picture holds its insertion characters, so the field is text |
| `OCCURS 3` | a [repeating group](#repeating-groups-occurs), `"indexFrom": 1` so the names match the copybook |
| `OCCURS 1 TO 10 DEPENDING ON ORD-COUNT` | `"occurs": { "max": 10, "min": 1, "from": "$ordCount" }`, and everything after it [anchored](#variable-occurrences-and-anchoring) |
| `REDEFINES` | the first reading only; the alternates are named in the dimension's `description` |
| `FILLER` | nothing — it carries width, not a value |

Names are the copybook's own: `ORD-TOTAL-AMT` becomes `ordTotalAmt`, and a name two groups share is qualified with the group it sits in. Groups that do not repeat are flattened, since they structure the copybook rather than the record.

Both source formats are read: a fixed-format copybook (sequence numbers in columns 1-6, an indicator in column 7, text in columns 8-72) and a free-format one. Comment lines are skipped.

**The feed still has to arrive as display characters**, as every mainframe unload does — see [Mainframe unloads](#mainframe-unloads). A `COMP-3` or `COMP` field is emitted with its `usage` recorded (`"usage": "comp-3"`) and `npx @forzalabs/remora compile` rejects it by name, so the conversion job expands the field; the `usage` property is then removed and the producer compiles.

A clause the importer cannot read **fails, naming the copybook line**, rather than producing a layout that is nearly right: a field read from the wrong column holds a plausible value that no run and no validation can catch. `OCCURS DEPENDING ON` inside another repeating group, a `PIC` using `P`, `COMP-1`/`COMP-2`, level 66 `RENAMES`, a `REDEFINES` of an item declared after it or wider than it across its occurrences, and a second record description in one copybook are all refused this way. Read each record type of a mixed file with its own producer and a [`recordSelector`](#mixed-record-types-hdt).

The written producer points at a placeholder source and file: set `source` and `settings.fileKey`, then run `npx @forzalabs/remora compile` and `npx @forzalabs/remora sample` to check the positions against a real line.

### **Whitespace and Padding**

A value is trimmed of its leading and trailing whitespace as it is read. That is what a padded file
means by a value: a `FIXED` field is filled out to its width, a `CSV` or `TXT` field carries the
spaces the writer left around it, an Excel cell the ones the typist left, and an XML value the
indentation of the document it sits in. `JSON` and `JSONL` are the exception — their values arrive
typed, with no width to fill out, and are read exactly as written.

Set `settings.trimValues` to `false` where the spaces are data, or `trim` on the one dimension that
needs them:

```json
{
  "settings": { "fileKey": "claims.dat", "fileType": "FIXED", "trimValues": false },
  "dimensions": [
    { "name": "claim_id", "type": "string", "position": { "start": 1, "length": 12 }, "trim": true },
    { "name": "narrative", "type": "string", "position": { "start": 13, "length": 80 } }
  ]
}
```

Three things are worth knowing before turning it off:

- **It applies to `string` dimensions only.** Padding around a number or a date belongs to whoever
  wrote the field, never to the value, so those are always trimmed. Declaring `trim` on one is a
  compile error rather than a setting that does nothing.
- **An untrimmed `FIXED` field is never null.** A trimmed field of nothing but padding reads as a
  missing value, and `nullable` and consumer validations treat it as one. Untrimmed, it reads as the
  padding itself — nothing about it is interpreted.
- **On a delimited file, trimming becomes the dimension's own business.** A quoted `CSV` value is
  always read exactly as written, trimming or not. But once any dimension of the producer turns
  trimming off, the row parser stops trimming the row, and each dimension that still wants it trims
  its own value — a quoted one included.

A sample, a preview and a run all read a value the same way, so `npx @forzalabs/remora sample` shows what the run
will produce.

### **File Pattern Matching**

Use wildcards to process multiple files matching a pattern:

```json
{
  "settings": {
    "fileKey": "sales_%.csv",
    "fileType": "CSV"
  }
}
```

This processes files like:

- `sales_2023.csv`
- `sales_2024.csv`
- `sales_january.csv`

### **Compressed Files**

Set `compressionType` to have Remora decompress the source file before parsing. Supported values: `GZ`, `ZIP`, `TAR`. The `fileType` still describes the *decompressed* content.

```json
{
  "settings": {
    "fileKey": "events.jsonl.gz",
    "fileType": "JSONL",
    "compressionType": "GZ"
  }
}
```

`GZ` wraps a single file. `ZIP` and `TAR` are archives and may hold several: every file inside is read, so one `fileKey` naming an archive produces the same result as a wildcard `fileKey` matching those files individually. Every member must therefore be the same `fileType` and share the same shape, exactly as the files behind a wildcard must.

```json
{
  "settings": {
    "fileKey": "daily_exports.zip",
    "fileType": "CSV",
    "delimiter": ",",
    "hasHeaderRow": true,
    "compressionType": "ZIP"
  }
}
```

Archives are decompressed a member at a time, streamed to disk rather than held in memory, so the size of the archive and of the largest file in it are not bound by the worker's memory. A single archive may hold up to 10 000 files; an encrypted member is refused.

A file that cannot be decompressed fails the run naming the file and the declared format, so a producer staging hundreds of files through a wildcard `fileKey` says which one to go and look at. Three cases are worth knowing apart, because the compression libraries report the first two identically:

| What is wrong | What the run says |
| --- | --- |
| The file is empty (0 bytes) | `Source file "..." is empty (0 bytes), so there is no GZ archive in it to read` |
| The file is a real archive that stops mid-stream | `Failed to decompress "..." as GZ: unexpected end of file. The archive ends mid-stream, so it is truncated` |
| The file is not that format at all | `Source file "..." is declared as GZ but does not start with the GZ signature 1f 8b` |

The first two are what a **drop folder** produces when a run reads a file while something else is still writing it: the file exists at zero bytes before it holds anything, and holds a partial archive until the write completes. Nothing on Remora's side can tell that file from a finished one, so have the writer stage it under a temporary name and rename it into place once written — a rename within a filesystem is atomic, so a run either sees the whole file or does not see it at all.

The third is a configuration mistake: `compressionType` names a format the file is not in. Remora checks the file's leading bytes against the declared format before decompressing it (`1f 8b` for `GZ`, `50 4b` for `ZIP`), so this is refused by name rather than reported as whatever the decompressor made of the first chunk. `TAR` carries no signature at the start of the file, so a mislabelled `TAR` is reported by the extractor instead.

A `TAR` cut short is refused too, wherever the cut falls: a finished `TAR` ends on a block of zeros, and one that does not fails the run with `Archive ... ends without the zero block that closes a TAR, so it is truncated` rather than reading as the files before the cut.

### **Excel Start Row / Column**

For Excel files, `startRow` and `startColumn` (both 1-indexed) let you skip leading rows/columns before the data begins:

```json
{
  "settings": {
    "fileKey": "report.xlsx",
    "fileType": "XLSX",
    "sheetName": "Data",
    "startRow": 3,
    "startColumn": 2
  }
}
```

### **Example Configurations**

**CSV Data Processing:**

```json
{
  "$schema": "https://raw.githubusercontent.com/ForzaLabs/remora-public/refs/heads/main/json_schemas/producer-schema.json",
  "name": "customer-data",
  "description": "Customer information from CSV file",
  "source": "local",
  "settings": {
    "fileKey": "customers.csv",
    "fileType": "CSV",
    "delimiter": ",",
    "hasHeaderRow": true},
  "dimensions": [
    {
      "name": "customer_id",
      "type": "string",
      "pk": true,
      "description": "Unique customer identifier"
    },
    {
      "name": "first_name",
      "type": "string",
      "classification": ["PII"],
      "mask": "hash"
    },
    {
      "name": "email",
      "type": "string",
      "classification": ["PII"],
      "mask": "mask"
    },
    {
      "name": "registration_date",
      "type": "datetime"
    }
  ]
}
```

**JSON Lines Processing:**

```json
{
  "$schema": "https://raw.githubusercontent.com/ForzaLabs/remora-public/refs/heads/main/json_schemas/producer-schema.json",
  "name": "event-logs",
  "description": "Application event logs",
  "source": "s3-bucket",
  "settings": {
    "fileKey": "logs/events.jsonl",
    "fileType": "JSONL"
  },
  "dimensions": [
    {
      "name": "timestamp",
      "type": "datetime",
      "description": "Event timestamp"
    },
    {
      "name": "user_id",
      "type": "string",
      "classification": ["PII"]
    },
    {
      "name": "event_type",
      "type": "string"
    },
    {
      "name": "session_id",
      "type": "string"
    }
  ]
}
```

---

## **SQL-Based Producers**

SQL-based producers work with database sources like Redshift, providing structured data access.

### **Configuration Schema**

```json
{
  "$schema": "https://raw.githubusercontent.com/ForzaLabs/remora-public/refs/heads/main/json_schemas/producer-schema.json",
  "name": "sql-producer",
  "description": "SQL-based data producer",
  "source": "redshift-warehouse",
  "settings": {
    "sqlTable": "customers"
  },
  "dimensions": [/* field definitions */ ]
}
```

### **Settings Properties**

| Property | Required | Description | Example |
| --- | --- | --- | --- |
| `sqlTable` | ✅ | Database table name, `table` or `schema.table` | `"customers"`, `"analytics.sales_summary"` |
| `disablePushdown` | ❌ | Stop the run's filters and record limit being sent to the server as a `WHERE` and a `LIMIT`, so the whole table is read and narrowed locally. Both still apply either way — this only costs bandwidth | `true`, `false` (default) |

`sqlTable` is the only way to say where a SQL producer reads. A hand-written statement is not accepted: Remora builds the statement itself, from the table and the producer's own dimensions, so what a producer reads is always what it declares.

### **Filter and Limit Pushdown**

A consumer's filters, the filters an API or queue request carries, and the run's record limit (`npx @forzalabs/remora run -l`) are sent to the server as part of the staging statement whenever Remora can guarantee they prune nothing the run would keep:

```sql
SELECT "id", "country", "score" FROM "public"."accounts" WHERE "country" IN ('Italy', 'Spain') LIMIT 100
```

This is an optimization and nothing else: every filter is applied per record and the limit enforced regardless, so a statement built without them reads more rows and returns the same result. Remora is deliberately conservative about what it pushes — the server is asked only for what it can be *proven* to agree with Remora about:

- The column's type in the database's own catalog must match the dimension's declared `type`, so the catalog is read once per producer when there is a filter to push. A `timestamptz` column declared as a `string` is read whole and filtered locally.
- Only `string` and `number` columns are pushed. A `datetime` bound names a different instant depending on how the value was parsed and on the session timezone, and a `boolean` is read back from a staged file differently than the server compares it.
- Only the operators that mean the same thing on both sides: `equals`, `in`, `contains`, `startsWith` and `endsWith` on text, and `equals`, `in`, `between` and the four comparisons on numbers. Every negation, null check and regular expression stays local.
- A filter on a field whose value is touched between the source and the filter — a transform, a default, a mask, a validation — is never pushed, since the record's value and the column's are no longer the same thing.
- The limit is pushed only when nothing between the source and the output can drop a record: no filters, `distinct`, `distinctOn`, `pivot`, `"onFail": "skip"` validation, producer `recordSelector` or row-fanning group.

Anything that does not qualify is simply read and narrowed locally, exactly as before. Set `"disablePushdown": true` on the producer to turn both off.

### **Read-Only Access**

Remora queries the SQL source directly — it builds `SELECT <dimensions> FROM <sqlTable>`, projecting the producer's dimensions in declaration order, and creates no view or table, so read-only access to the table is enough.

### **Example Configurations**

**Simple Table Access:**

```json
{
  "$schema": "https://raw.githubusercontent.com/ForzaLabs/remora-public/refs/heads/main/json_schemas/producer-schema.json",
  "name": "claims-data",
  "description": "Healthcare claims from data warehouse",
  "source": "redshift-warehouse",
  "settings": {
    "sqlTable": "claims"
  },
  "dimensions": [
    {
      "name": "claim_id",
      "type": "string",
      "pk": true,
      "description": "Unique claim identifier"
    },
    {
      "name": "member_id",
      "type": "string",
      "classification": ["PHI"],
      "mask": "hash"
    },
    {
      "name": "provider_id",
      "type": "string"
    },
    {
      "name": "service_date",
      "type": "datetime"
    },
    {
      "name": "amount",
      "type": "number"
    }
  ]
}
```

---

## **Delta Share Producers**

Delta Share producers access shared datasets through the Delta Share protocol.

### **Configuration Schema**

```json
{
  "$schema": "https://raw.githubusercontent.com/ForzaLabs/remora-public/refs/heads/main/json_schemas/producer-schema.json",
  "name": "shared-data",
  "description": "Data from Delta Share",
  "source": "delta-share-source",
  "settings": {
    "sqlTable": "shared_table_name",
    "fileType": "PARQUET"
  },
  "dimensions": [/* field definitions */ ]
}
```

### **Settings Properties**

| Property | Required | Description | Example |
| --- | --- | --- | --- |
| `sqlTable` | ✅ | Shared table name | `"customer_segments"`, `"market_data"` |
| `fileType` | ❌ | Specify PARQUET for Delta tables | `"PARQUET"` |
| `disableHistory` | ❌ | Skip sending the current table version in the Delta Share query request | `true`, `false` (default) |
| `disablePushdown` | ❌ | Stop the run's filters and record limit being sent to the source as query hints, so the whole table is read and narrowed locally. Both still apply either way — this only costs bandwidth | `true`, `false` (default) |

### **Example Configuration**

```json
{
  "$schema": "https://raw.githubusercontent.com/ForzaLabs/remora-public/refs/heads/main/json_schemas/producer-schema.json",
  "name": "shared-claims",
  "description": "Shared healthcare claims data",
  "source": "partner-delta-share",
  "settings": {
    "sqlTable": "claim_share_external",
    "fileType": "PARQUET"
  },
  "dimensions": [
    {
      "name": "hvid",
      "type": "number",
      "pk": true,
      "description": "Health plan member ID"
    },
    {
      "name": "claim_id",
      "type": "number",
      "description": "Unique claim identifier"
    },
    {
      "name": "service_date",
      "type": "datetime",
      "description": "Date of service"
    },
    {
      "name": "diagnosis_code",
      "type": "string",
      "description": "Primary diagnosis code"
    },
    {
      "name": "patient_state",
      "type": "string",
      "description": "Patient location state"
    }
  ]
}
```

---

## **HTTP API Producers**

HTTP API producers read data from a REST endpoint exposed by an `http-api` source. The `fileKey` holds the endpoint path, and `fileType` describes the response body (usually `JSON`).

### **Settings Properties**

| Property | Required | Description | Example |
| --- | --- | --- | --- |
| `fileKey` | ✅ | The API endpoint path (appended to the source's base URL) | `"/api/v1/users"` |
| `fileType` | ✅ | The format of the response body | `"JSON"` |
| `httpApi.dataProperty` | ❌ | If the records are wrapped in a property of the response object, its name | `"result"`, `"data"` |

### **Example Configuration**

If the API returns `{ "size": 10, "success": true, "result": [ ... ] }`, point `dataProperty` at `result` so Remora reads the array inside it:

```json
{
  "$schema": "https://raw.githubusercontent.com/ForzaLabs/remora-public/refs/heads/main/json_schemas/producer-schema.json",
  "name": "api-users",
  "description": "User data from a REST API",
  "source": "rest-api-source",
  "settings": {
    "fileKey": "/api/v1/users",
    "fileType": "JSON",
    "httpApi": {
      "dataProperty": "result"
    }
  },
  "dimensions": [
    { "name": "user_id", "type": "string", "pk": true },
    { "name": "username", "type": "string" },
    { "name": "email", "type": "string", "classification": ["PII"], "mask": "mask" }
  ]
}
```

---

## **Dimensions (Fields)**

Dimensions define the structure and characteristics of data fields in your producer.

### **Dimension Schema**

```json
{
  "name": "field_name",
  "description": "Field description",
  "type": "string",
  "alias": "source_column_name",
  "pk": false,
  "classification": ["PII"],
  "mask": "hash"
}
```

### **Properties Reference**

| Property | Required | Description | Values |
| --- | --- | --- | --- |
| `name` | ✅ | Field name in Remora | Any valid identifier |
| `description` | ❌ | Field description. No runtime effect, but it is shown under the dimension in `npx @forzalabs/remora ui-preview` and the field filter matches it | Descriptive text |
| `type` | ✅ | Data type. Omitted only on a repeating group, which produces no column of its own | `string`, `number`, `datetime`, `boolean` |
| `alias` | ❌ | Source column/field name | Source-specific field name |
| `pk` | ❌ | Primary key indicator | `true`, `false` (default) |
| `nullable` | ❌ | Whether the field may hold null/missing values. **Defaults to `true`**: a missing value (including the empty field a SQL `NULL` is staged as) is kept as `null`. Set `false` to get the type's own empty value instead — `""` for `string`, `0` for `number`, `false` for `boolean`; a `datetime` has none and stays `null`. To reject a missing value rather than fill it, use a consumer field `required` validation. | `true`, `false` |
| `classification` | ❌ | Data privacy classification | `["PII"]`, `["PHI"]`, `["GDPR"]` |
| `mask` | ❌ | Data masking method | `hash`, `mask`, `crypt`, `random`, `seeded-random`, `none` |
| `format` | ❌ | Source parse/cast format (e.g. a date format). `DDD` reads a day-of-year ("Julian") date | `"YYYYMMDD"`, `"DD-MM-YYYY"`, `"YYYYDDD"` |
| `scale` | ❌ | Implied decimal places of a `number` written without a decimal point. See [Implied decimals](#implied-decimals). | `2` |
| `sign` | ❌ | How a `number` written as text carries its sign. See [Written signs](#written-signs). | `overpunch`, `leading`, `trailing` |
| `usage` | ❌ | How the source system stores the field, as a copybook's `USAGE` clause declares it. Written by [`import-copybook`](#importing-a-cobol-copybook); `comp` and `comp-3` are rejected at compile | `display`, `comp`, `comp-3` |
| `trim` | ❌ | Whether this dimension's value is trimmed as it is read. Overrides the producer's `trimValues`. `string` dimensions only. See [Whitespace and padding](#whitespace-and-padding). | `true`, `false` |
| `sourceFilename` | ❌ | Populate this dimension with the source file name (file producers only; one per producer) | `true`, `false` (default) |
| `position` | ⚠️ | Where the value sits in the line, for `FIXED` (fixed-width) producers — required on every dimension of one, ignored elsewhere. See [Fixed-Width Files](#fixed-width-files-fixed). | `{ "start": 21, "length": 10 }`, `{ "start": 21, "end": 30 }` |
| `position.after` | ❌ | Anchors the position to the end of an earlier group's actual occurrences instead of to the start of the line. See [Variable Occurrences](#variable-occurrences-and-anchoring). | `{ "after": "reimb", "length": 18 }` |
| `dimensions` | ❌ | Makes this a repeating group (`FIXED` only): the fields that repeat, positioned relative to one occurrence. Groups nest — see [Repeating Groups](#repeating-groups-occurs) and [Nested Groups](#nested-groups). | see Repeating Groups |
| `occurs` | ❌ | Occurrences of a repeating group. Default `1`, max `1000` per level; an object when the count varies per line, on the outermost group only | `3`, `{ "max": 36, "while": { ... } }` |
| `indexFrom` | ❌ | First index used in the names a group generates | `0` (default), `1` |
| `naming` | ❌ | Name template for the dimensions a group or `flags` generates | `"{group}_{index}_{field}"`, `"{field}_{flag}"` |
| `emit` | ❌ | Whether a group's occurrences become columns (default) or one record each. See [Occurrences as Rows](#occurrences-as-rows). | `"columns"`, `"rows"` |
| `occurrenceField` | ❌ | Name of the occurrence-index field an `emit: "rows"` group generates. Default `{group}Occurrence` | `"addr_occurrence"` |
| `skipEmptyOccurrences` | ❌ | Whether an `emit: "rows"` group drops all-empty occurrences. Default `true` | `false` |
| `flags` | ❌ | Decodes a per-character bitmap into one dimension per character (`FIXED` only). See [Flag Bitmaps](#flag-bitmaps). | `["mailing", "billing", "physical"]` |
| `synth` | ❌ | Synthetic-data configuration for this dimension, used only by `synth`. See [Synthetic data properties](#synthetic-data-properties) below. | `{ "decimals": 0 }` |

### **Synthetic Data Properties**

Everything that shapes a dimension's *generated* values lives under `synth`. None of it affects a real
producer read — it only applies when you run `synth`:

```json
{
  "name": "gap_status",
  "type": "string",
  "synth": { "codeSet": "gap_statuses" }
}
```

| Property | Required | Description | Values |
| --- | --- | --- | --- |
| `synth.decimals` | ❌ | Decimal places for generated `number` values. `0` forces whole integers (loads into an `integer` column); a positive value rounds to that many decimals. | `0`, `4` |
| `synth.min` / `synth.max` | ❌ | Inclusive bounds for generated values — a number range, a date window for a `datetime`, or a length in characters for a `string`. Either can be given alone. Works on key/ID columns too. Not for `boolean` dimensions, and not combined with `allowedValues`/`codeSet`/`references`. | `{ "min": 18, "max": 90 }`, `{ "min": "2024-01-01", "max": "2024-12-31" }`, `{ "max": 20 }` |
| `synth.unique` | ❌ | Emit a distinct value in every row, for a column that must not repeat without being the primary key. Generated as an identifier from the key pool, not from the column's topic. `string`/`number` dimensions only, and not combined with `allowedValues`/`codeSet`/`references`. | `true` |
| `synth.allowedValues` | ❌ | Inline closed set of values. See [Code Sets](Remora%20-%20Code%20Sets.md). Mutually exclusive with `synth.codeSet`. | e.g. `["Y", "N"]` |
| `synth.codeSet` | ❌ | Reference to a named [code set](Remora%20-%20Code%20Sets.md). Mutually exclusive with `synth.allowedValues`. | `"gap_statuses"` or `{ "name": "hedis_measures", "field": "code" }` |
| `synth.references` | ❌ | Declares this dimension as a foreign key into another producer's field. Generated values are drawn from the referenced field's key domain so joins/unions line up. Single-column only. Mutually exclusive with `synth.allowedValues`/`synth.codeSet`. | `{ "producer": "p_members", "field": "member_id" }` |

> These properties used to sit directly on the dimension (`"codeSet": "gap_statuses"`). They must now be
> nested under `synth`; a leftover top-level property is rejected with an error telling you to move it.

### **Data Types**

### **String**

```json
{
  "name": "customer_name",
  "type": "string",
  "description": "Customer full name"
}
```

For synthetic data (`synth`), `synth.min` / `synth.max` are the value's **length in characters**, both ends inclusive, and either can be given alone. On a string the bounds *clamp* the generated value rather than replace it — a value longer than `max` is cut to it, a value shorter than `min` is filled out with letters — so a column keeps generating plausible names or cities while still fitting the width it has to load into:

```json
{
  "name": "member_last_name",
  "type": "string",
  "synth": { "max": 20 }
}
{
  "name": "external_ref",
  "type": "string",
  "synth": { "min": 8, "max": 8 }
}
```

Lengths must be whole numbers (`min` at least 0, `max` at least 1). A cut value is trimmed, so it never ends on a space.

#### Key and ID columns

A key column — a primary key, or one whose name reads like an identifier (`member_id`, `account_key`, …) — is not generated from a topic. Its values come from a shared pool, so the same key name means the same value domain in every producer that has it and datasets relate to each other. Bounds work there too, and mean the same thing, but they are applied differently: the pool is **generated at** the declared width instead of being clamped to it, because cutting `member_id_10` and `member_id_100` down to a width would make them the same value and break the relationships the pool exists to keep.

```json
{
  "name": "member_id",
  "type": "string",
  "pk": true,
  "synth": { "min": 10, "max": 10 }
}
```

That generates `memberid01`, `memberid02`, … — a name-derived prefix plus a sequence number, together exactly 10 characters. The prefix gives way to the digits when the width is tight, so a narrow key still gets a distinct value per row. When both ends are given the pool is generated at `max`, so the value fills the column that declared it.

On a `number` key, `min`/`max` are the value range as usual and the pool is taken from the start of it: `{ "min": 500000, "max": 999999 }` yields `500000`, `500001`, …

A **primary key** (`"pk": true`) walks that pool by row, so every row gets its own value. Any other key draws from it at random, which is what makes a `customer_id` repeat across rows the way a real one does. When a column has to be distinct without being the primary key — a natural key, an external reference, an account number — declare `synth.unique`:

```json
{
  "name": "external_ref",
  "type": "string",
  "synth": { "unique": true }
}
```

That column is then served from the pool too (`external_ref_1`, `external_ref_2`, …) and walked by row, so no two rows share a value. Note what it costs: a unique column is generated as an *identifier*, not from its name — uniqueness is not something a name-based generator can promise, so `synth.unique` on `email` gives you `email_1`, not a realistic address. It applies to `string` and `number` columns, combines with `min`/`max` the way any key does, and is rejected on a column whose values come from an `allowedValues`/`codeSet` list (those repeat by definition) or from `references` (a unique foreign key is a one-to-one relation, which `synth` does not generate yet).

Because the pool holds one value per generated record, a run that asks for more records than the pool can hold (100,000) while something has to stay distinct fails with an error rather than quietly repeating values.

Two rules follow from the pool being shared, and both fail with an error rather than quietly producing something wrong:

- **The width has to hold the pool.** The pool has one value per generated record (`--records`), so `{ "max": 3 }` cannot serve 5,000 rows. Widen the column or generate fewer records.
- **Same-named keys must agree.** If two producers both have `member_id` and declare different bounds for it, there is no single domain left to share.

Bound the **parent** field of a foreign key, never the child: a `synth.references` column's values *are* the parent's, so it inherits the parent's width automatically.

### **Number**

```json
{
  "name": "transaction_amount",
  "type": "number",
  "description": "Transaction amount in dollars"
}
```

#### Implied decimals

Flat files from mainframe and other legacy systems write an amount **without its decimal point**: the field holds digits only, and the layout says how many of the trailing ones are the fraction. A COBOL `PIC S9(7)V99` amount of `123.45` is written `000012345`. Read as-is that is `12345` — a perfectly plausible amount, 100× wrong, and nothing downstream can tell.

`scale` says how many of the trailing digits are the fraction:

```json
{
  "name": "claim_amount",
  "type": "number",
  "scale": 2,
  "position": { "start": 21, "length": 9 }
}
```

`000012345` then reads as `123.45`, and `000000005` as `0.05`.

- `number` dimensions only, and 1 or more. A field written *with* its decimal point, or with no fraction at all, omits `scale` entirely.
- A field declaring `scale` holds digits and an optional leading sign, nothing else. A decimal point in the value contradicts the layout, so the run fails naming the value rather than guessing which of the two readings was meant.
- Not restricted to `FIXED`: a CSV column written the same way reads the same way.
- Only text is decoded. A source that already hands Remora a number (JSON, SQL) hands over the value itself, so `scale` leaves it alone.
- `synth` generates values with `scale` decimal places, so synthetic data fits the column it describes. `synth.decimals` overrides that.

#### Written signs

The same files rarely write a negative amount with a leading `-`. A signed COBOL `DISPLAY` field carries its sign in the **last byte**, which also holds the last digit: `-1231` is written `123J`, and `+1231` as `123A`. Read as-is, `Number("123J")` is `NaN` — the whole column arrives empty.

`sign` says how the sign is written:

| `sign` | The field holds | `-123` is written |
|---|---|---|
| `overpunch` | digits, the last byte carrying the sign as well as its digit: `{` and `A`-`I` positive, `}` and `J`-`R` negative | `12L` |
| `leading` | an optional `+`/`-`, then digits | `-123` |
| `trailing` | digits, then an optional `+`/`-` | `123-` |

```json
{
  "name": "claim_amount",
  "type": "number",
  "scale": 2,
  "sign": "overpunch",
  "position": { "start": 21, "length": 10 }
}
```

`000001234E` then reads as `123.45`, and `000001234N` as `-123.45`.

- `number` dimensions only, and never inferred. Without `sign`, a letter in a numeric field is a malformed record rather than a sign — so a column whose feed uses overpunched signs has to say so, and one that does not keeps failing loudly on a stray letter.
- `overpunch` reads overpunched signs only. A field whose conversion writes a real `+`/`-` is `leading` or `trailing` instead; a plain digit in the last byte is the unsigned form and reads as positive.
- Combines with `scale`, which is applied after the sign is taken off: `0012345-` at `"scale": 2` is `-123.45`.
- Like `scale`, it decodes text only, and is not restricted to `FIXED`.

For synthetic data (`synth`), use `synth.decimals` to control how many decimal places generated `number` values get, so they load into the destination column. `decimals: 0` forces whole integers (fits an `integer` column); a positive value rounds to that many decimals:

```json
{
  "name": "readmission_probability",
  "type": "number",
  "synth": { "decimals": 0 }
}
{
  "name": "days_covered_percentage",
  "type": "number",
  "synth": { "decimals": 4 }
}
```

Use `synth.min` / `synth.max` to pin the range a generated `number` is drawn from — both ends inclusive, and either one can be given alone. Bounds replace the name-based generator, so this is how you keep a column inside a real-world range the field name can't imply (a plausible age, a rate between 0 and 1, an amount that has to fit a fixed-width column):

```json
{
  "name": "member_age",
  "type": "number",
  "synth": { "min": 18, "max": 90, "decimals": 0 }
}
{
  "name": "risk_factor",
  "type": "number",
  "synth": { "min": 0.5, "max": 2.5, "decimals": 3 }
}
```

Values are whole numbers unless `decimals` asks otherwise. Bounds apply to `number`, `datetime` and `string` dimensions (never `boolean`), and not to a dimension whose value already comes from somewhere else — `allowedValues`, `codeSet` or `references` — where they would be silently ignored; `synth` fails with an error naming the dimension instead.

### **DateTime**

```json
{
  "name": "created_at",
  "type": "datetime",
  "description": "Record creation timestamp"
}
```

For synthetic data (`synth`), `synth.min` / `synth.max` set the window dates are drawn from, instead of the default 2020–2024 one. Write them the way the column's own values are written: with the dimension's `format` if it has one, otherwise as a plain or ISO date. Either bound can be given alone, and the other then spans the default window's width from it:

```json
{
  "name": "measurement_year_start",
  "type": "datetime",
  "synth": { "min": "2024-01-01", "max": "2024-12-31" }
}
{
  "name": "claim_paid_date",
  "type": "datetime",
  "format": "YYYYMMDD",
  "synth": { "min": "20240101", "max": "20240131" }
}
{
  "name": "event_at",
  "type": "datetime",
  "synth": { "min": "2025-06-01T08:00:00Z", "max": "2025-06-01T17:00:00Z" }
}
```

A bound that names a day covers that whole day, so the `20240101`–`20240131` window above generates every date in January including the 31st. Give a time (as in the third example) when you want the window to end at a precise instant. Dates are parsed and rendered in UTC, so a window means the same thing on every machine.

### **Boolean**

```json
{
  "name": "is_active",
  "type": "boolean",
  "description": "Whether the record is active"
}
```

### **Field Aliases**

Use aliases when source field names differ from desired Remora field names:

```json
{
  "name": "customer_id",
  "alias": "cust_id",
  "type": "string",
  "description": "Maps cust_id column to customer_id field"
}
```

### **Primary Keys**

Mark fields that uniquely identify records:

```json
{
  "name": "transaction_id",
  "type": "string",
  "pk": true,
  "description": "Unique transaction identifier"
}
```

### **Source Format**

When the source represents a value in a format Remora can't infer (most often dates), set `format` to tell Remora how to parse it while casting to the dimension's `type`:

```json
{
  "name": "service_date",
  "type": "datetime",
  "format": "YYYYMMDD"
}
```

### **Source Filename**

Set `sourceFilename: true` on a dimension to populate it with the name of the file each record came from. This is especially useful with wildcard `fileKey` patterns that merge many files into one dataset. Only one dimension per producer can use it, and only for file-based sources (`local`, `aws-s3`). The dimension does not need to exist in the source data.

```json
{
  "name": "source_file",
  "type": "string",
  "sourceFilename": true
}
```

### **Value Constraints (Code Sets)**

For **synthetic data generation** (the `synth` command), you can constrain a dimension to a closed set of values — inline with `synth.allowedValues`, or by referencing a reusable, named **code set** with `synth.codeSet`. Code sets also keep related fields coherent (e.g. a measure code and its description on the same row). Like everything under `synth`, these only affect `synth`; they have no effect on normal producer reads.

```json
{
  "name": "gender_code",
  "type": "string",
  "synth": { "allowedValues": ["M", "F", "U"] }
}
```

See [Remora - Code Sets](Remora%20-%20Code%20Sets.md) for the full feature, including structured (correlated) code sets and the built-in healthcare sets.

---

## **Data Classification and Masking**

Protect sensitive data with classification and masking controls.

### **Data Classifications**

### **Personally Identifiable Information (PII)**

```json
{
  "name": "social_security_number",
  "type": "string",
  "classification": ["PII"],
  "mask": "hash"
}
```

### **Protected Health Information (PHI)**

```json
{
  "name": "patient_id",
  "type": "string",
  "classification": ["PHI"],
  "mask": "crypt"
}
```

### **GDPR Protected Data**

```json
{
  "name": "email_address",
  "type": "string",
  "classification": ["GDPR", "PII"],
  "mask": "mask"
}
```

### **Multiple Classifications**

```json
{
  "name": "medical_record_number",
  "type": "string",
  "classification": ["PII", "PHI", "GDPR"],
  "mask": "hash"
}
```

### **Masking Methods**

### **Hash Masking**

- **Purpose**: One-way transformation for analytics
- **Use case**: Customer IDs, account numbers
- **Reversible**: No

```json
{
  "name": "customer_id",
  "type": "string",
  "classification": ["PII"],
  "mask": "hash"
}
```

### **Field Masking**

- **Purpose**: Partial data hiding
- **Use case**: Email addresses, phone numbers
- **Reversible**: No

```json
{
  "name": "email",
  "type": "string",
  "classification": ["PII"],
  "mask": "mask"
}
```

### **Encryption**

- **Purpose**: Secure, reversible protection
- **Use case**: Highly sensitive data
- **Reversible**: Yes (with proper keys)

```json
{
  "name": "medical_record",
  "type": "string",
  "classification": ["PHI"],
  "mask": "crypt"
}
```

### **Random Replacement**

- **Purpose**: Replace with random values
- **Use case**: Testing and development
- **Reversible**: No

```json
{
  "name": "phone_number",
  "type": "string",
  "classification": ["PII"],
  "mask": "random"
}
```

### **Seeded Random**

- **Purpose**: Consistent random values
- **Use case**: Repeatable test data
- **Reversible**: No

```json
{
  "name": "address",
  "type": "string",
  "classification": ["PII"],
  "mask": "seeded-random"
}
```

### **No Masking**

- **Purpose**: Explicitly disable masking
- **Use case**: Public data, overriding defaults

```json
{
  "name": "product_name",
  "type": "string",
  "mask": "none"
}
```

---

## **Schema Discovery**

Remora can automatically discover field schemas from your data sources.

### **Auto-Discovery Command**

```bash
# Discover the schema and merge the fields into the producer's dimensions
npx @forzalabs/remora discover producer-name

# Rewrite the dimensions from the source instead of merging into them
npx @forzalabs/remora discover producer-name --replace
```

A producer can be authored with **no dimensions at all** — `"dimensions": []`, which is what `create-producer` writes — and filled in by the first `npx @forzalabs/remora discover`. Nothing to place first, nothing to delete afterwards. A producer that still declares none is refused when it is run or sampled, naming the command above.

Where the fields come from depends on the source:

- **File sources** (local, S3, Delta Share) have no schema to ask for, so discovery reads a sample of the data and infers each field's type from its values.
- **SQL sources** (Redshift, Postgres) declare their own schema, so discovery reads the table's columns from `information_schema` — the table named in `settings.sqlTable`, not the dimensions the producer already declares. It therefore finds the columns you have **not** declared yet, which is the point of running it, and it types them from the column's SQL type rather than from a handful of values: a `numeric` column is a `number` even if every row sampled from it happened to be whole. No data is read at all.

### **What Discovery Writes**

Discovery **merges** into the producer you already have. It never rewrites a dimension you wrote: re-running it on a curated producer is safe, and the only thing it changes about an existing dimension is to supply a property that dimension declared nothing for.

| What discovery found | What it does |
| --- | --- |
| A field the producer does not declare | Adds a dimension for it |
| A dimension that declares no `nullable`, where the source states the column is `NOT NULL` | Fills in `"nullable": false` |
| A dimension whose declared `type` is not the one the source reports | **Leaves it alone** and prints the difference |
| A dimension the source has no field for | **Keeps it** and prints it |

Everything else a dimension carries — `pk`, `description`, `alias`, `format`, `mask`, `classification`, `synth` — is yours, and is never touched. So is the rest of the producer: its `description` and `settings` are written back exactly as you left them.

A declared type is left alone on purpose. A producer is free to read a `timestamptz` as a `string` or a padded `char(n)` as one, and that decision is not discovery's to undo — it tells you about the disagreement and lets you decide.

A dimension that is matched by `alias` rather than by `name` is still recognised, including an `alias` that reaches into a field (`address.city` matches the field `address`), so a renamed or decomposed column is not re-added as a duplicate.

A **new** dimension is created as:

```json
{
  "name": "field_name",
  "type": "string",
  "description": "Auto-mapped field: field_name"
}
```

A column a SQL table declares as `NOT NULL` also gets `"nullable": false`, since that is something the catalog states and a sample cannot. A nullable column carries no declaration, because [`nullable` already defaults to `true`](#dimension-properties).

### **Rewriting Instead of Merging**

```bash
npx @forzalabs/remora discover producer-name --replace
```

`--replace` rebuilds the dimension list from the source: a dimension the source has no field for is **dropped**, and a declared type the source disagrees with is **overwritten**. Everything hand-written on the dimensions goes with it, so this is for one situation — a column that is gone upstream, which a merge keeps and only a rewrite deletes. Bootstrapping does not need it: `create-producer` writes an empty `dimensions` list, and a plain `npx @forzalabs/remora discover` fills it.

Dimensions the source could never describe are kept even here: a [`sourceFilename`](#dimension-properties) dimension holds the name of the file it was read from, not a field of the data, so no discovery can speak for it.

### **Manual Schema Refinement**

After auto-discovery, manually refine the schema:

1. **Update data types** for better precision
2. **Add classifications** for sensitive data
3. **Configure masking** for privacy protection
4. **Set primary keys** for unique identifiers
5. **Add descriptions** for business context

All of it survives the next `npx @forzalabs/remora discover` — that is what the merge above is for. Re-run discovery whenever the source gains a column.

**Before Refinement:**

```json
{
  "name": "customer_email",
  "type": "string",
  "description": "Auto-mapped field: customer_email"
}
```

**After Refinement:**

```json
{
  "name": "customer_email",
  "type": "string",
  "description": "Customer email address for communications",
  "classification": ["PII", "GDPR"],
  "mask": "mask"
}
```

---

## **Validation and Testing**

### **Configuration Validation**

```bash
# Compile & validate all resource configurations in the project
npx @forzalabs/remora compile

# Validate a single producer (checks its config against its source)
npx @forzalabs/remora verify producer-name
```

### **Producer Testing**

```bash
# Read a few records from the producer to inspect the extracted data
npx @forzalabs/remora sample producer-name

# Show a specific number of sample rows
npx @forzalabs/remora sample producer-name -s 10
```

The rows come back exactly as the producer reads them: dimensions renamed to their declared names,
values cast to their declared types, repeating groups expanded, and any dimension carrying a `mask`
already masked. A column declared `"mask": "hash"` is therefore shown hashed here, the same as in a
run — sampling never shows a masked value in the clear.

### **Common Validation Errors**

| Error | Cause | Solution |
| --- | --- | --- |
| `Source not found` | Invalid source reference | Check source name exists |
| `Invalid file type` | Unsupported file format | Use supported file types |
| `Invalid dimension type` | Wrong data type | Use valid dimension types |

---

## **Performance Optimization**

### **File-Based Producers**

1. **Use appropriate file formats**
    - JSON Lines for streaming large datasets
    - CSV for simple tabular data
    - Parquet for analytics workloads
2. **Optimize file patterns**
    - Use specific patterns to limit file scanning
    - Partition large datasets by date/category
3. **Configure memory settings**
    - Adjust `MAX_ITEMS_IN_MEMORY` for large files
    - Use streaming for files exceeding memory limits

### **SQL-Based Producers**

1. **Declare only the columns you need**: a SQL producer selects exactly its dimensions
2. **Index source tables** for better query performance
3. **Limit data with WHERE clauses** in custom SQL

### **Memory Management**

Configure memory settings in your project configuration:

```json
{
  "settings": {
    "MAX_ITEMS_IN_MEMORY": 100000,
    "SQL_MAX_QUERY_ROWS": 1000000,
    "INDICATIVE_THREAD_LINE_COUNT": 10000
  }
}
```

---

## **Migration and Versioning**

### **Schema Evolution**

When evolving producer schemas:

1. **Add new dimensions** at the end of the dimensions array
2. **Mark deprecated fields** with descriptions
3. **Use aliases** to maintain compatibility
4. **Test thoroughly** before deploying changes

### **Backwards Compatibility**

Maintain backwards compatibility by:

```json
{
  "dimensions": [
    {
      "name": "customer_id",
      "alias": "legacy_cust_id",
      "type": "string",
      "description": "Mapped from legacy system"
    }
  ]
}
```

---

## **Best Practices**

### **Naming Conventions**

- **Producer names**: Use descriptive, lowercase with hyphens (`customer-orders`)
- **Dimension names**: Use snake_case (`customer_id`, `order_date`)

### **Security**

1. **Classify sensitive data** appropriately
2. **Apply masking** to protected fields
3. **Use least-privilege** source access
4. **Document data lineage** in descriptions

### **Performance**

1. **Declare only the dimensions you need**
2. **Limit data scope** with filters
3. **Index source tables** for better performance
4. **Monitor query performance** in production

### **Documentation**

1. **Add meaningful descriptions** to all components
2. **Explain data transformations** in comments
3. **Maintain schema documentation** separately

### **Testing**

1. **Validate configurations** before deployment
2. **Test with sample data** during development
3. **Monitor data quality** in production
4. **Set up alerts** for schema changes

---

## **Troubleshooting**

### **Common Issues**

**File Not Found:**

```
Error: File 'data.csv' not found in source 'local'
```

- Verify file exists in source path
- Check file name spelling and case sensitivity
- Ensure source path is correct

**Invalid SQL Table:**

```
Error: Table 'customers' does not exist
```

- Verify table name in database
- Check schema permissions
- Ensure source connection is valid

**Type Mismatch:**

```
Error: Cannot convert 'abc' to number for field 'amount'
```

- Review data types in source
- Update dimension type or add data cleaning
- Check for null/empty values

**Permission Denied:**

```
Error: permission denied for relation claims
```

- Grant the source's user `SELECT` on the table: a SQL producer needs read access only
- Check database permissions
- Verify source credentials

### **Debug Mode**

Enable detailed logging in project configuration:

```json
{
  "settings": {
    "LOG_LEVEL": "DEBUG",
    "DEBUG_MODE": true}
}
```

### **Support Resources**

- **Schema validation**: Automatic validation against JSON schemas
- **CLI help**: Run `npx @forzalabs/remora --help` for command documentation
- **Error messages**: Include specific guidance for resolution
- **Discovery tools**: Use `npx @forzalabs/remora discover` for schema generation

---

## **Example Producer Library**

### **Simple CSV Producer**

```json
{
  "$schema": "https://raw.githubusercontent.com/ForzaLabs/remora-public/refs/heads/main/json_schemas/producer-schema.json",
  "name": "sales-data",
  "description": "Daily sales transactions",
  "source": "local",
  "settings": {
    "fileKey": "sales.csv",
    "fileType": "CSV",
    "hasHeaderRow": true},
  "dimensions": [
    {
      "name": "transaction_id",
      "type": "string",
      "pk": true},
    {
      "name": "customer_id",
      "type": "string",
      "classification": ["PII"],
      "mask": "hash"
    },
    {
      "name": "product_name",
      "type": "string"
    },
    {
      "name": "amount",
      "type": "number"
    },
    {
      "name": "sale_date",
      "type": "datetime"
    }
  ]
}
```

### **Healthcare Claims Producer**

```json
{
  "$schema": "https://raw.githubusercontent.com/ForzaLabs/remora-public/refs/heads/main/json_schemas/producer-schema.json",
  "name": "healthcare-claims",
  "description": "Healthcare claims from data warehouse",
  "source": "redshift-warehouse",
  "settings": {
    "sqlTable": "claims"
  },
  "dimensions": [
    {
      "name": "claim_id",
      "type": "string",
      "pk": true,
      "description": "Unique claim identifier"
    },
    {
      "name": "member_id",
      "type": "string",
      "classification": ["PHI"],
      "mask": "hash",
      "description": "Patient member ID"
    },
    {
      "name": "provider_npi",
      "type": "string",
      "description": "Healthcare provider NPI number"
    },
    {
      "name": "service_date",
      "type": "datetime",
      "description": "Date of medical service"
    },
    {
      "name": "diagnosis_code",
      "type": "string",
      "description": "Primary diagnosis ICD-10 code"
    },
    {
      "name": "procedure_code",
      "type": "string",
      "description": "Medical procedure CPT code"
    },
    {
      "name": "billed_amount",
      "type": "number",
      "description": "Amount billed by provider"
    },
    {
      "name": "allowed_amount",
      "type": "number",
      "description": "Amount allowed by insurance"
    }
  ]
}
```

### **Multi-File JSON Producer**

```json
{
  "$schema": "https://raw.githubusercontent.com/ForzaLabs/remora-public/refs/heads/main/json_schemas/producer-schema.json",
  "name": "application-logs",
  "description": "Application event logs from multiple files",
  "source": "s3-logs",
  "settings": {
    "fileKey": "logs/app-%.jsonl",
    "fileType": "JSONL"
  },
  "dimensions": [
    {
      "name": "timestamp",
      "type": "datetime",
      "description": "Event timestamp"
    },
    {
      "name": "level",
      "type": "string",
      "description": "Log level (INFO, WARN, ERROR)"
    },
    {
      "name": "user_id",
      "type": "string",
      "classification": ["PII"],
      "mask": "hash",
      "description": "User performing the action"
    },
    {
      "name": "action",
      "type": "string",
      "description": "Action performed"
    },
    {
      "name": "ip_address",
      "type": "string",
      "classification": ["PII"],
      "mask": "mask",
      "description": "User IP address"
    },
    {
      "name": "response_time_ms",
      "type": "number",
      "description": "Response time in milliseconds"
    }
  ]
}
```