---
id: dq-0004
title: Handling PII with masking, tokenization, column and row security, retention and deletion
topic: data-quality-governance/pii-and-access-control
level: [3-5y, 5-8y]
difficulty: hard
roles: [data-engineer, azure-data-engineer, aws-data-engineer, lakehouse-platform-engineer, snowflake-developer]
rounds: [scenario, system-design]
platforms: [databricks, delta-lake, snowflake, generic-sql]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Handling PII with masking, tokenization, column and row security, retention and deletion

## Question

Your lakehouse holds customer names, phone numbers and emails for an Indian e-commerce company. Support agents, analysts in different regions and data scientists all use it. How do you protect the personal data? And when a customer asks you to delete their data, what do you actually do?

## 30-second answer

First I find and tag the personal columns, then I give each group only what it needs. Masking hides part of a value at read time, so support sees `XXXXXXXX10` instead of the full phone number. Tokenization replaces the value with a random token and keeps the real value in a separate, locked-down vault, so analysts can still join and count on the token. Column-level security controls who sees a column, and row-level security controls which rows, for example analysts see only their region. For retention, I keep data only as long as the purpose needs, and for deletion I remove the person from every layer, then clean up old file versions, because in Delta or Iceberg a delete does not remove history until you vacuum.

## Full answer

**Step 1: know where the PII is.** You cannot protect what you have not found. Tag columns in the catalog (for example `pii = phone`), keep a list of which tables hold personal data, and scan new tables for columns that look like phones, emails or ID numbers.

**Step 2: collect and copy less.** The safest PII is the one you never loaded. Do not bring national ID numbers into analytics if no report needs them. Keep raw PII in as few tables as possible and keep it out of gold where you can.

**Step 3: pick a protection for each use.**

| Technique | What it does | Can you join on it? | Can you get the original back? | Good for |
|---|---|---|---|---|
| Masking | Hides part or all of the value when read | No | Yes, for people allowed to see it | Support screens, wide analyst access |
| Tokenization | Swaps the value for a random token, real value kept in a vault | Yes, on the token | Only through the vault | Analytics on customers without seeing identities |
| Hashing with a secret key | Same input gives the same output | Yes | No, but guessable for small value sets like phone numbers if the key leaks | Joining datasets on a pseudonymous key |
| Encryption | Value unreadable without a key | No (unless deterministic) | Yes, with the key | Storage and transport, and deletion by destroying the key |

Plain hashing of a phone number without a secret key is not real protection. There are only so many 10-digit numbers, and they can all be hashed and matched.

**Column-level and row-level security.**

- Column-level: only some groups see a column at all, or see it masked.
- Row-level: a filter is applied for each user, so a South analyst sees only South rows.

On Databricks with Unity Catalog, you do both with SQL functions attached to the table (Databricks SQL, not run here):

```sql
CREATE FUNCTION gov.mask_phone(phone STRING)
RETURN CASE WHEN is_account_group_member('pii_readers') THEN phone
            ELSE concat('XXXXXXXX', right(phone, 2)) END;

ALTER TABLE silver.customers ALTER COLUMN phone SET MASK gov.mask_phone;

CREATE FUNCTION gov.region_filter(region STRING)
RETURN is_account_group_member('admins')
    OR (region = 'South' AND is_account_group_member('analysts_south'));

ALTER TABLE silver.customers SET ROW FILTER gov.region_filter ON (region);
```

Snowflake has the same ideas as masking policies and row access policies. In a plain database you can use views plus grants.

**A small runnable version of the same ideas.** Python's built-in `sqlite3`, with a token vault table, masking functions and a row filter done with a mapping table:

```python
def mask_phone(p):
    return "X" * (len(p) - 2) + p[-2:]

def mask_email(e):
    user, domain = e.split("@")
    return user[0] + "***@" + domain

def tokenize(phone):                       # real value goes only to the vault
    token = "tok_" + secrets.token_hex(4)
    con.execute("INSERT INTO token_vault VALUES (?, ?)", (token, phone))
    return token

rls_sql = """SELECT c.customer_id, c.name, c.region FROM customers c
             JOIN user_regions u ON u.region = c.region WHERE u.user_name = ?"""
```

Output (the token is random, so it changes on every run):

```text
Masked for support screens:
  C1 p***@example.com XXXXXXXX10
  C2 a***@example.com XXXXXXXX80
  C3 m***@example.com XXXXXXXX55
analyst_south sees: [('C1', 'Priya', 'South'), ('C2', 'Arun', 'South')]
analyst_west sees:  [('C3', 'Meena', 'West')]
vault rows left: 2
token tok_ec926442 now resolves to: None
```

The last two lines show deletion with tokenization: once C2's vault entry is deleted, the token left in any other table no longer leads to the phone number.

**Retention.** Write down how long each kind of data is kept and why, then enforce it with a scheduled job that deletes or anonymizes older records. Raw landing files and logs need retention rules too. People forget them.

**The right to delete, step by step.**

1. Find the person in every table, using lineage and the PII tags. That includes bronze, silver, gold, feature tables, exports and backups that your policy covers.
2. Delete or anonymize their rows. If the law or the business needs to keep a record, such as an invoice for tax, keep only what is needed and remove the rest.
3. Clean history. In Delta Lake, `DELETE` writes a new version but old files stay for time travel until `VACUUM` removes them after the retention period. If deletion vectors are on, the rows are only marked as deleted, so rewrite the files (for example `REORG TABLE ... APPLY (PURGE)`) before vacuuming.
4. Stop them coming back. If tomorrow's full reload brings the person back from the source, you have not deleted anything. Keep a list of deletion requests and apply it in the pipeline.
5. Log that it was done, with the date, but not the deleted data.

Tokenization and per-person encryption keys make this much easier, because you delete one vault row or one key instead of rewriting many large tables.

**India's DPDP Act, 2023, at a high level.** India's Digital Personal Data Protection Act, 2023 covers digital personal data. It calls the person the Data Principal and the organization that decides why and how data is processed the Data Fiduciary. In broad terms it expects processing for a clear purpose, usually with consent, reasonable security, deleting data once the purpose is served, honoring requests to correct and erase, and reporting breaches. For details and timelines, check the current Act and Rules with your legal team. Engineers build the controls; legal decides the policy.

## Follow-ups they ask

- **Masking or tokenization for an analytics team?** Tokenization, if they need to count or join customers. Masking, if they only need to see that a value exists.
- **Where do you mask, at write time or at read time?** Read-time masking keeps one copy and lets allowed users see the real value. Write-time masking is safer when the table goes to places you do not control, like a vendor export.
- **How do you test row-level security?** Run the same query as users from different groups and compare. Make it a test in CI so a change to the filter cannot quietly open data.
- **What about PII in logs and error messages?** Do not log full rows. Log keys and counts. Error tables and quarantine tables often hold raw PII, so protect them like silver.
- **How do you delete from backups?** Usually you do not rewrite backups. Let them expire within a short, written retention, and re-apply the deletion list if you ever restore one.

## Common mistakes

- Hashing phone numbers without a secret key and calling them anonymous.
- Deleting from the main table but leaving the person in old Delta versions, quarantine tables or CSV exports.
- Giving everyone `SELECT` on the raw table and protecting only the dashboard.
- Copying production PII into dev and test environments for convenience.

## Related questions

- [Unity Catalog objects, managed vs external tables, and grants](../databricks/db-0002-unity-catalog-objects-and-grants.md)
- [Delta time travel and VACUUM](../databricks/db-0004-delta-time-travel-and-vacuum.md)
- [Data lineage and a data catalog](dq-0005-data-lineage-and-catalog-for-incident-response.md)
- [Securely connect Databricks to ADLS Gen2](../azure/az-0002-secure-databricks-to-adls.md)

---

**Darunz** · Darun N · Chennai
