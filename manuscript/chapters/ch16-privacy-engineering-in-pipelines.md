← [15. Serving Data](ch15-serving-data.md) · [Contents](../../README.md) · [17. Encryption and Secrets in Data Code](ch17-encryption-and-secrets-in-data-code.md) →

<a id="sec-privacy-engineering-pipelines"></a>

# 16. Privacy Engineering in Pipelines

A data platform gathers personal data from many systems into one place. That is its purpose and its danger. A pipeline credential may reach more customer data than any single application. A copy made for a test may outlive the customer’s account by years. A deletion request answered in the order system may leave the same customer in forty tables of the lakehouse. Privacy law sets the duties. Governance turns them into rules, and the *Data Governance Handbook*, Chapters <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">10</a> (Privacy Governance) and 11 (De-identification and Obfuscation), describes those rules: which classes of data exist, how long they are kept, when they must be masked. The *Security Architecture Handbook* ([Chapter 16](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture)) describes privacy engineering as an architectural discipline. This chapter shows the code. It covers detecting personal data, masking and tokenization, format-preserving encryption, deletion requests that reach every copy, and test data without personal data. It closes with the retailer’s effort to erase a customer everywhere.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - You do not know which tables in the platform hold personal data.
> - Developers test pipelines on copies of production customer data.
> - Deletion requests take weeks and nobody can prove they reached every copy.
> - Analysts need customer behavior without seeing who the customers are.
> - A new rule from governance must be applied to hundreds of pipelines at once.

> [!TIP]
>
> ### Key Takeaway
>
> Find personal data automatically, protect it by default and remove it on request everywhere it went. Each of the three steps needs code that runs in every pipeline, not a project that runs once.

<a id="sec-detecting-personal-data"></a>

## 16.1 Detecting Personal Data

Personal data cannot be protected if nobody knows where it is. Detection finds it in columns, files and free text, and keeps finding it as new data arrives (<a href="#fig-16-1">Figure 16.1</a>).



<a id="fig-16-1"></a>

![Detection feeds classification, which drives protection, with the retailer’s example](../../assets/diagrams/rendered/ch16-detect.png)

*Figure 16.1: Detection feeds classification, which drives protection, with the retailer’s example*



<a id="sec_16_1_1"></a>

### 16.1.1 What Counts as Personal Data

**Definition.** Personal data is any information relating to an identified or identifiable natural person. Data protection law, such as the General Data Protection Regulation, sets this definition.

**Purpose.** The definition sets the scope of everything that privacy engineering must protect.

**What it includes.** Direct identifiers such as name, e-mail, phone number, customer number and payment tokens. Indirect identifiers such as date of birth, postcode, device identifiers and IP addresses, which identify people in combination. Behavioral data linked to a person, such as purchases and app events. Special categories such as health data, which have stricter rules. Data about employees as well as customers. Pseudonymized data remains personal data for the company that can link it back. In 2025, the EU Court of Justice held (case C-413/23 P) that it may not be personal for a recipient unable to re-identify anyone.

**Why it is needed.** Engineers often think of personal data as names and e-mails only. A table of purchases by loyalty number is personal data too. Under-counting the scope leaves most of the risk unprotected.

<a id="sec_16_1_2"></a>

### 16.1.2 Rule-Based Detection

**Definition.** Rule-based detection finds personal data by matching column names, value patterns and checksums against known forms.

**Purpose.** It finds the common identifiers cheaply and explainably.

**What it includes.** Column name rules such as “email”, “phone” or “dob” in several languages. Value patterns for e-mail addresses, phone numbers, national identifiers and bank account numbers, with checksum validation where it exists. Dictionaries of first names and street types. Sampling of values rather than full scans. Confidence scores combining several signals. Rules for each country where the company operates.

**Why it is needed.** Most personal data in structured tables follows recognizable patterns. Rules find it with few false alarms and explain why they flagged a column. They miss data hidden in free text and in unusual columns.

<a id="sec_16_1_3"></a>

### 16.1.3 Model-Based Detection

**Definition.** Model-based detection uses trained models, including language models, to find personal data in free text and in columns that rules cannot classify.

**Purpose.** It finds personal data where patterns fail, such as names in comments.

**What it includes.** Named entity recognition for people, places and organizations in text. Classifiers for column content when names and patterns are inconclusive. Language models that read samples and propose classifications. Combination with rules: rules for confident cases, models for the rest. Models run on samples inside the platform, so that personal data does not leave for detection.

**Why it is needed.** Customer service notes, delivery instructions and free-text fields contain names, phone numbers and sometimes health details. Rules miss most of them. Models find a large share, at the cost of more false alarms and the need for review.

<a id="sec_16_1_4"></a>

### 16.1.4 Scanning Files and Documents

**Definition.** Scanning files and documents is detection applied to unstructured content in object storage, file shares and collaboration drives.

**Purpose.** It extends privacy controls to the files where much personal data actually sits.

**What it includes.** Extraction of text from documents, spreadsheets, images and archives. Detection on the extracted text. Results stored per file with locations and types found. Prioritization by sensitivity and exposure, such as files shared widely. Incremental scans of new and changed files. The retailer’s 12 million files in shares and drives were scanned this way, as the *Data Governance Handbook*, [Chapter 6 (Classification and Sensitivity)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch06-classification-and-sensitivity.md#sec-classification-sensitivity), describes.

**Why it is needed.** Spreadsheets exported from reports and attached to e-mails carry customer lists far from any protected table. Without scanning, they are invisible. <a href="ch21-building-ingestion-for-retrieval.md#sec-building-ingestion-retrieval">Chapter 21</a> shows that the same extraction feeds retrieval, which makes scanning there essential.

<a id="sec_16_1_5"></a>

### 16.1.5 Detection in Pipelines

**Definition.** Detection in pipelines is the scanning of new data and schema changes as part of ingestion and transformation runs.

**Purpose.** It catches personal data when it first arrives, not months later.

**What it includes.** A step in ingestion that samples new sources and new columns. A check in continuous integration that flags new columns with personal names or patterns. Alerts to owners when a column without a personal classification starts to contain personal values. Propagation of classifications through lineage, as <a href="ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a> describes. Results written to the catalog as proposals for review.

**Why it is needed.** Periodic scans find personal data after it has spread. A pipeline step finds it at the door. A new field “notes” added by a source system is flagged on its first load, before it is copied into ten tables.

<a id="sec_16_1_6"></a>

### 16.1.6 Review and Classification

**Definition.** Review and classification is the confirmation by an owner of detected personal data and the recording of its class in the catalog and contract.

**Purpose.** It turns detection results into decisions that drive protection.

**What it includes.** Proposals from detection with evidence, such as sample patterns and confidence. Owner review with accept, reject or reclassify. Classes defined by governance, such as personal, sensitive personal and special category. Recording in the contract of <a href="ch12-data-contracts-in-code.md#sec-data-contracts-in-code">Chapter 12</a> and in the catalog. Automatic acceptance for very confident cases, with review sampling. Records of decisions for audit.

**Why it is needed.** Detection is never perfect. Without review, false positives mask harmless data, and false negatives leave personal data open. A short review by the owner settles each case and creates an auditable decision.

<a id="tbl-16-1"></a>



Table 16.1: Market examples of sensitive data detection (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source detection libraries | <span data-product="microsoft-presidio">Microsoft Presidio</span>, <span data-product="spacy">spaCy</span> (named-entity models) | Run in house; rules and models adjustable; operation is yours |
| Detection services of cloud providers | <span data-product="amazon-macie">Amazon Macie</span>, Google Cloud <span data-product="google-sensitive-data-protection">Sensitive Data Protection</span>, <span data-product="microsoft-purview">Microsoft Purview</span> | Scans storage in that cloud; managed classifiers |
| Detection in catalogs and governance suites | <span data-product="bigid">BigID</span>, <span data-product="collibra">Collibra</span>, <span data-product="informatica-idmc">Informatica</span> | Detection tied to catalog and policy workflows; license cost |



Examples, not recommendations; check the provider’s current documentation.

<a id="tbl-16-2"></a>



Table 16.2: Detection methods for sensitive data

| Method | Finds well | Misses | Cost |
|:---|:---|:---|:---|
| Column name rules | Labelled columns | Badly named columns | Very low |
| Value patterns and checksums | Identifiers with formats | Names, free text | Low |
| Dictionaries | Names, places | Rare names, other languages | Low |
| Entity recognition models | Names in free text | Context-dependent data | Medium |
| Language model review | Ambiguous columns | Large volumes, cost limits | Higher |



**Example.** The retailer ran rule-based detection on the 2,400 lakehouse tables. It proposed 3,100 personal columns. Owners confirmed 2,700 and rejected 400, mostly product codes that looked like phone numbers. A model-based scan of free-text columns then found personal data in 38 columns that rules had missed. Delivery instructions contained phone numbers and door codes. Customer service notes contained health remarks such as “customer is in hospital”. The notes were reclassified as sensitive, and their access was limited to the service domain.

> [!WARNING]
>
> ### Common Pitfall
>
> Scanning once. A detection project that classifies the estate and stops leaves every new source unclassified. Put detection into ingestion and continuous integration, so that classification keeps pace with change.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how personal data is detected.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rules and patterns only | Mostly structured data with clear names | Cheap and explainable; free text missed |
> | Rules plus models for text | Free-text fields and documents | Broader coverage; review effort for false alarms |
> | A service of the cloud or catalog | Large estates, little capacity | Fast coverage; data scanned by the service, cost per volume |

<a id="sec-masking-tokenization"></a>

## 16.2 Masking and Tokenization Implemented

Once personal data is found, most consumers should not see it in clear. Masking hides it; tokenization replaces it with a stand-in that can, under control, be reversed (<a href="#fig-16-2">Figure 16.2</a>).



<a id="fig-16-2"></a>

![Masking for display, tokenization for joins, both applied by policy](../../assets/diagrams/rendered/ch16-protect.png)

*Figure 16.2: Masking for display, tokenization for joins, both applied by policy*



<a id="sec_16_2_1"></a>

### 16.2.1 Static and Dynamic Masking

**Definition.** Static masking replaces personal values in a stored copy; dynamic masking hides values at query time according to the reader’s permissions.

**Purpose.** The two serve different needs: safe copies versus one copy with views for each reader.

**What it includes.** Static masking writes a new table or file with values replaced, used for test environments and for exports. Dynamic masking keeps clear values in storage and applies masking functions in views or policies. The *Data Architecture Handbook*, [Chapter 16 (Data Security Architecture)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch16-data-security-architecture.md#sec-data-security-architecture), designs it. Dynamic masking depends on the engine’s policy features and on correct classification. Static masking produces data that can leave the protected zone.

**Why it is needed.** Using dynamic masking for a test copy leaves clear data in an environment with weaker controls. Using static masking for analysts multiplies copies. Each method fits its own case, and confusing them creates either risk or waste.

<a id="sec_16_2_2"></a>

### 16.2.2 Masking Functions

**Definition.** Masking functions are the transformations that replace or hide personal values.

**Purpose.** They decide how much of the original value remains useful.

**What it includes.** Redaction, which replaces the value with a constant. Partial masking, which keeps part of the value, such as the domain of an e-mail. Generalization, such as a postcode cut to its first digits or a date of birth turned into an age band. Noise added to numbers within a range. Shuffling values within a column, which keeps distributions but breaks links. Each function is chosen per field and use, following governance rules.

**Why it is needed.** Redacting everything makes data useless for analysis. Keeping too much makes it identifying. Choosing the function per field and purpose keeps the value that analysis needs and removes the rest.

<a id="sec_16_2_3"></a>

### 16.2.3 Tokenization

**Definition.** Tokenization replaces a personal value with a token that has no meaning on its own. Only an authorized service can map it back.

**Purpose.** It lets data be joined and counted by person without revealing who the person is.

**What it includes.** Vault tokenization stores a mapping from value to random token in a protected database. Vaultless tokenization derives tokens with a keyed function, such as a keyed hash or encryption, without a mapping table. Deterministic tokens give the same token for the same value, which enables joins across tables. Scope rules decide whether tokens are the same across domains or different per domain. Re-identification is a separate, audited service. Card numbers in the retailer’s case are tokenized by the payment provider and never enter the platform.

**Why it is needed.** Analysts need to count customers, follow journeys and join tables. They rarely need names. Deterministic tokens give them everything except identity. The ability to re-identify stays with a small, audited service.

<a id="sec_16_2_4"></a>

### 16.2.4 Keyed Hashing and Its Limits

**Definition.** Keyed hashing produces a token by applying a cryptographic hash with a secret key to a value.

**Purpose.** It creates stable tokens without a mapping table.

**What it includes.** A hash function with a secret key, such as HMAC with SHA-256. A key kept in the key service of <a href="ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">Chapter 17</a>. Normalization of values before hashing, such as lower-case e-mails without spaces. No reversal, so re-identification needs a separate lookup if required. Rotation of the key changes every token, which breaks joins with older data. Plain hashes without keys are not tokenization: values with few possibilities, such as phone numbers, can be found by trying them all.

**Why it is needed.** Teams often “anonymize” with an unkeyed hash and believe the data is safe. A list of all phone numbers in a country is small enough to hash in minutes. A secret key makes that attack impossible without the key. Even keyed tokens remain personal data for the retailer, which holds the key.

<a id="sec_16_2_5"></a>

### 16.2.5 Applying Protection by Policy

**Definition.** Applying protection by policy means that masking and tokenization are chosen by the classification of a field, not coded separately in each pipeline.

**Purpose.** It applies governance rules consistently across hundreds of pipelines.

**What it includes.** A mapping from classes to protections, such as personal e-mail to tokenized and phone to masked except the last two digits. Shared functions in the platform library or the engine’s policy features. Pipelines that read the classification from the contract or catalog and apply the mapped protection. Tests that check protected outputs contain no clear values. Changes to the mapping deployed once for all pipelines. A short example in plain Python, with the key fetched from the key service at start-up:

``` python
import hashlib, hmac

# Governance mapping from class to protection (Data Governance Handbook).
POLICY = {"email": "pseudonymize", "phone": "mask", "birth_date": "generalize",
          "name": "drop", "store_id": "keep"}

def pseudonym(value: str, key: bytes, key_id: str) -> str:
    # Keyed hash: stable for joins, not reversible without the key.
    mac = hmac.new(key, value.strip().lower().encode(), hashlib.sha256)
    return f"{key_id}:{mac.hexdigest()[:32]}"

def protect(row: dict, classes: dict, key: bytes, key_id: str) -> dict:
    out = {}
    for col, value in row.items():
        rule = POLICY[classes[col]]          # unknown class -> KeyError, fail closed
        if rule == "keep":
            out[col] = value
        elif rule == "pseudonymize":
            out[col] = pseudonym(value, key, key_id)
        elif rule == "mask":
            out[col] = "*" * (len(value) - 2) + value[-2:]
        elif rule == "generalize":
            out[col] = value[:4]             # year only
    return out                               # "drop": column left out
```

The key id in each pseudonym tells readers which key made it, so a rotated key does not silently break joins. In a data frame engine, the same mapping runs as column expressions over whole batches.

**Why it is needed.** Protection written by hand in each pipeline differs between pipelines and changes slowly when rules change. A policy applied by a shared function changes everywhere at once. When governance tightens the rule for dates of birth, one change covers every table.

<a id="sec_16_2_6"></a>

### 16.2.6 Measuring Residual Risk

**Definition.** Measuring residual risk is the assessment of how easily people can be re-identified in a protected data set.

**Purpose.** It shows whether masking and tokenization actually protect people.

**What it includes.** Counts of unique combinations of indirect identifiers, such as age band, postcode and gender. Thresholds such as k-anonymity, where each combination appears for at least k people. Checks for rare values that single out individuals. Tests with outside data that an attacker might hold. Results reviewed with the privacy office before data is shared beyond the company.

**Why it is needed.** A data set with names removed can still identify the only 90-year-old customer in a village. Counting combinations finds such cases before the data leaves. It turns “anonymized” from a claim into a measurement.

<a id="tbl-16-3"></a>



Table 16.3: De-identification techniques

| Technique | Reversible | Joinable | Typical use |
|:---|:---|:---|:---|
| Redaction | No | No | Exports, logs |
| Partial masking | No | No | Display to service agents |
| Generalization | No | By band | Analytics, sharing |
| Deterministic token, vault | Yes, via vault | Yes | Analytics by person |
| Keyed hash | No (lookup needed) | Yes | Joins without re-identification |
| Dynamic masking | Clear for allowed readers | Yes, for allowed readers | One copy, many readers |



<a id="sec_16_2_7"></a>

### 16.2.7 Card Data and PCI DSS

**Definition.** Card data is the card number and the authentication data of payment cards, protected under the PCI Data Security Standard.

**Purpose.** It keeps card numbers out of the data platform, or makes them unreadable where they must be stored.

**What it includes.** <span data-source="pci-dss-4-0-1">PCI DSS</span> version 4.0.1 (2024) requires the primary account number to be unreadable wherever it is stored: by a token, truncation, a keyed hash of the whole number or strong encryption (requirement 3.5). Sensitive authentication data, such as the security code, is never stored after authorization. Displays show at most the first six and last four digits. A truncated and a hashed form of the same number must never sit side by side, because together they can be reversed. Every system that stores, processes or carries card numbers is in scope for assessment. Scanners with a check-digit test find card numbers in files, logs and free text before they spread.

**Why it is needed.** Card numbers that reach the lake bring the whole lake into the assessment. The usual engineering answer is to keep them out: the payment provider returns a token, and pipelines carry only the token and the last four digits. The policy is set in the *Data Governance Handbook*, [Chapter 11 (De-identification and Obfuscation)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch11-de-identification-and-obfuscation.md#sec-de-identification), and the security design in the *Security Architecture Handbook* ([Chapter 14](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-data-security-architecture)).

**Example.** The retailer’s analysts used the customer profile with clear e-mails, phones and addresses. About 410 people could read the full table. The privacy team and data engineers introduced a protected analytics copy. E-mails became deterministic tokens, phones were masked, addresses were generalized to postcode area, and dates of birth to age bands. Clear values stayed in the customer domain, readable by 38 people through dynamic masking. Analyses of journeys and segments kept working on tokens. Two analyses needed re-identification for campaigns, which moved to the audited service.

> [!WARNING]
>
> ### Common Pitfall
>
> Unkeyed hashes as anonymization. Hashing an e-mail or phone number without a secret key is reversible by trying likely values. Use keyed tokens, keep the key in a key service, and treat the result as personal data still.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how analysts receive customer data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Protected copy with tokens and generalization | Most analysis needs patterns, not identities | Safe to share widely; a second copy to maintain |
> | Dynamic masking on one table | Engine supports policies, few copies wanted | One copy; relies on correct policies |
> | Clear data with access control only | Very small team with a need for identity | Simple; widest exposure |

<a id="sec-format-preserving-encryption"></a>

## 16.3 Format-Preserving Encryption

Some systems require that a protected value keep the format of the original: a card-like number must still look like a card number, a phone number like a phone number. Format-preserving encryption meets that need (<a href="#fig-16-3">Figure 16.3</a>).



<a id="fig-16-3"></a>

![Format-preserving encryption keeps length and alphabet of a value](../../assets/diagrams/rendered/ch16-fpe.png)

*Figure 16.3: Format-preserving encryption keeps length and alphabet of a value*



<a id="sec_16_3_1"></a>

### 16.3.1 What Format-Preserving Encryption Is

**Definition.** Format-preserving encryption is encryption whose output has the same length and alphabet as its input.

**Purpose.** It protects values in systems and formats that cannot accept arbitrary ciphertext.

**What it includes.** A block cipher used in a mode that maps a domain of values onto itself. For example, every ten-digit number maps to another ten-digit number. A key and an optional tweak, which changes the output for the same key, such as one tweak per field. Reversal with the key. Standardized modes in NIST Special Publication 800-38G, of which FF1 is the one in general use. The 2019 draft revision replaced FF3 with FF3-1 after attacks and set a minimum domain of one million values; the 2025 second draft removes FF3-1 too.

**Why it is needed.** Legacy systems validate lengths and characters. A column defined as ten digits cannot hold a 44-character encrypted string. Format-preserving encryption protects the value without changing the schema of every system on the path.

<a id="sec_16_3_2"></a>

### 16.3.2 Where It Fits

**Definition.** The fit of format-preserving encryption is the set of cases where it is better than tokenization or ordinary encryption.

**Purpose.** It avoids using a specialized technique where a simpler one would do.

**What it includes.** Fields whose format is checked by downstream systems that cannot change. Test environments that need realistic-looking identifiers. Data shared with partners who must store values in fixed formats. Cases where a vault is unwanted and reversibility is required. It does not fit free text, values with very small domains or cases where plain tokenization works.

**Why it is needed.** Format-preserving encryption is more complex and has more pitfalls than tokenization. Teams that use it everywhere add risk for little gain. Teams that use it where formats truly matter avoid rewriting many systems.

<a id="sec_16_3_3"></a>

### 16.3.3 Small Domains and Their Risk

**Definition.** The small domain risk is the weakness of format-preserving encryption when the set of possible input values is small.

**Purpose.** It warns engineers against protecting values that can be guessed.

**What it includes.** A domain of a million values, such as six-digit numbers, is the smallest the draft revision allows. Anyone with encryption access can still enumerate it. Larger domains are safer. Fields such as birth years, postcodes or two-digit codes are too small to protect by encryption alone. Combining fields or using tweaks per record changes the domain but must be analysed. For small domains, generalization or redaction is safer.

**Why it is needed.** Encrypting a field with a hundred possible values gives a false sense of safety. An attacker with a few known pairs can rebuild the mapping. Knowing the domain size avoids that mistake.

<a id="sec_16_3_4"></a>

### 16.3.4 Keys and Tweaks

**Definition.** Keys and tweaks are the secret and non-secret inputs that decide the output of format-preserving encryption.

**Purpose.** Their management decides who can reverse values and how values relate across fields.

**What it includes.** Keys held in the key service of <a href="ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">Chapter 17</a>, never in code or configuration. A separate key per purpose or domain, so that one exposure does not reveal everything. Tweaks per field, so that the same number in two fields encrypts differently. Rotation that changes every encrypted value, which needs a plan for re-encryption or dual reading. Access to decryption limited to an audited service.

**Why it is needed.** A key copied into a configuration file turns encryption into obfuscation. Tweaks forgotten make the same customer number encrypt identically in every table. Treating keys and tweaks as part of the design keeps the protection real.

<a id="sec_16_3_5"></a>

### 16.3.5 Implementation Practice

**Definition.** Implementation practice for format-preserving encryption covers libraries, testing and performance.

**Purpose.** It avoids the mistakes that make a sound algorithm unsafe in code.

**What it includes.** Vetted libraries or services that implement the standard, never home-made modes. Tests with the standard’s published test vectors. Tests that check output format and reversibility on edge cases, such as leading zeros. Performance tests, since format-preserving modes are slower than ordinary encryption. Clear documentation of which fields use it and why.

**Why it is needed.** A wrong implementation can look correct and still leak information. Test vectors catch the most common mistakes. Documentation tells the next engineer why a field is encrypted this way and not tokenized.

<a id="tbl-16-4"></a>



Table 16.4: Tokenization and encryption compared

| Need | Tokenization | Format-preserving encryption | Ordinary encryption |
|:---|:---|:---|:---|
| Keep format | Possible with format-aware tokens | Yes | No |
| Reversible | Through vault or key | With key | With key |
| Joinable by value | Yes, if deterministic | Yes, with same key and tweak | Only if deterministic |
| Small domains | Vault handles them | Weak | Weak if deterministic |
| Complexity | Low to medium | Higher | Low |



**Example.** The retailer’s warehouse management system needed loyalty numbers in test environments. Its screens and interfaces required 13 digits with a check digit. Vault tokens would have needed a format-aware token service and a lookup on every screen. The team used format-preserving encryption with a test-only key and a per-field tweak. A check digit was recomputed after encryption, so the values passed validation. The test key was kept in a separate key service account, with no path to the production key.

> [!WARNING]
>
> ### Common Pitfall
>
> Encrypting small fields. Applying format-preserving encryption to birth years, short codes or flags protects nothing, because the few possible values can be enumerated. Generalize or redact such fields instead.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to protect an identifier that must keep its format.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Format-preserving encryption | Downstream systems validate format and need reversibility | Schema unchanged; key management and small domain care |
> | Format-aware tokens from a vault | Vault available, reversibility through service | Simple to reason about; vault to operate |
> | Change downstream schemas, use ordinary tokens | Few systems involved | Cleaner long term; more changes now |

<a id="sec-deletion-requests"></a>

## 16.4 Deletion Requests in Pipelines

A person may ask to be erased. Law sets a deadline, usually a month. Meeting it means finding every copy and removing it, including copies that pipelines made (<a href="#fig-16-4">Figure 16.4</a>).



<a id="fig-16-4"></a>

![A deletion request fanned out to every system and data set that holds the person](../../assets/diagrams/rendered/ch16-erase.png)

*Figure 16.4: A deletion request fanned out to every system and data set that holds the person*



<a id="sec_16_4_1"></a>

### 16.4.1 The Right to Erasure in Data Platforms

**Definition.** The right to erasure is the right of a person to have their personal data deleted when conditions apply. Article 17 of the General Data Protection Regulation is one source of it.

**Purpose.** It sets a duty that pipelines must be built to meet.

**What it includes.** A request received, identity verified and scope decided by the privacy office. Exceptions where data must be kept, such as invoices for tax law. A response within one month, extendable in some cases. Deletion in every place the data was copied, not only in the source. The retailer receives about 1,100 erasure requests and 4,000 access requests a year. The *Data Governance Handbook*, <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a> (Privacy Governance), sets the process and its exceptions.

**Why it is needed.** A source system that deletes a customer while forty tables keep them has not met the request. Data platforms are where copies multiply. They must be part of the answer from the start.

<a id="sec_16_4_2"></a>

### 16.4.2 Finding Every Copy

**Definition.** Finding every copy is the identification of all data sets and systems that hold data about the requesting person.

**Purpose.** It defines the scope of deletion.

**What it includes.** An index of identifiers per data set, built from classifications and lineage, as <a href="ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a> describes. Customer number, tokens, e-mail and device identifiers mapped to each other by an identity service. Tables marked as holding personal data, with the key column for deletion. Exports and tools reached by reverse ETL, listed with their deletion interfaces. Files in storage indexed by the detection of the first section.

**Why it is needed.** Searching every table for one e-mail address at each request is slow and costly. An index built ahead tells the orchestrator exactly where to go. Lineage also finds derived tables that the index might miss.

<a id="sec_16_4_3"></a>

### 16.4.3 Deleting in Open Tables

**Definition.** Deleting in open tables is the removal of rows in lakehouse tables such that the data is physically gone after maintenance.

**Purpose.** It makes deletion real in storage that keeps history.

**What it includes.** Delete statements by key in table formats that support row-level deletes, as <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a> describes. Deletion vectors or rewrites that mark rows deleted. Snapshot expiry and file clean-up that physically remove old files after a retention period. With deletion vectors or delete files, the row stays in a live data file until a rewrite or compaction removes it. Time travel limited to that period, so that deleted data is not readable through history. Batching of requests, such as daily, to reduce rewrites.

**Why it is needed.** A delete in an open table first hides the row; old files still contain it. Until snapshots expire, time travel can bring it back. A deletion is complete only when maintenance has removed those files. The snapshot retention of personal tables must fit within the legal deadline. Their longer recovery window, required by <a href="ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">Chapter 18</a>, comes from table-level backups that expire on their own schedule, with deletions re-applied after any restore.

<a id="sec_16_4_4"></a>

### 16.4.4 Deleting in Streams and Derived Data

**Definition.** Deleting in streams and derived data covers event logs, aggregates, features and indexes that contain the person.

**Purpose.** It extends deletion beyond tables to every derived form.

**What it includes.** Event topics with limited retention, so that events age out within the deadline. Compacted topics where a deletion marker removes the key. Aggregates that no longer identify the person, which may be kept. Feature tables and training sets, as <a href="ch20-data-pipelines-for-machine-learning.md#sec-data-pipelines-machine-learning">Chapter 20</a> describes. Search and vector indexes, which need deletes by document or record, as <a href="ch22-working-with-vector-and-search-stores.md#sec-vector-and-search-stores">Chapter 22</a> describes. Models trained on the data, where governance decides how to treat them.

**Why it is needed.** Deletion that stops at tables leaves the person in a search index or a feature store. Assistants may then quote data that should be gone. Each derived form needs its own deletion path.

<a id="sec_16_4_5"></a>

### 16.4.5 Backups and Archives

**Definition.** Backups and archives are copies kept for recovery or retention, for which deletion follows special rules.

**Purpose.** They balance the duty to delete with the duty to recover.

**What it includes.** Backups are not edited to remove individuals; they expire under their retention, such as the 35 days of the retailer’s backups. A record of deletions is kept, so that a restore is followed by a re-application of deletions. Archives with long retention apply deletion where possible or are excluded by legal exceptions. The approach is documented and accepted by the privacy office. <a href="ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">Chapter 18</a> treats restores.

**Why it is needed.** Editing immutable backups defeats their purpose against ransomware. Ignoring deletion after a restore brings erased people back. Expiry by retention and re-application after restore meet both duties.

<a id="sec_16_4_6"></a>

### 16.4.6 Orchestrating and Proving Deletion

**Definition.** Orchestrating deletion is the coordination of deletion across all systems; proving it is the evidence that each step completed.

**Purpose.** It makes deletion reliable and auditable within the deadline.

**What it includes.** A deletion orchestrator that receives requests and calls each system’s deletion interface. A standard deletion hook on each data product’s control port, as <a href="ch13-building-data-products.md#sec-building-data-products">Chapter 13</a> describes. Retries and escalation for failures. Status per request and per system. Evidence recorded without keeping the personal data itself, such as a hash of the request identifier. Reports of time to complete and of failures.

``` python
# Interface that every data product and tool implements for erasure.
from dataclasses import dataclass
from datetime import datetime

@dataclass
class DeletionReceipt:
    request_id: str
    data_set: str
    rows_removed: int
    files_purged_after: datetime   # when maintenance removes old files
    completed_at: datetime

class DeletionHook:
    def delete(self, request_id: str, subject_ids: list[str]) -> DeletionReceipt:
        """Delete every row for the subjects; idempotent for the same request."""
        raise NotImplementedError
```

**Why it is needed.** Manual deletion by tickets to each team takes weeks and leaves no proof. An orchestrator with hooks finishes in days and records each step. Auditors and the people concerned can be told when and where deletion happened.

<a id="tbl-16-5"></a>



Table 16.5: Deletion in each location

| Location | Deletion method | Completes when |
|:---|:---|:---|
| Source system | Application delete or anonymize | Source confirms |
| Open table | Row-level delete, rewrite of affected files, then expiry | Old files removed |
| Event topic | Retention or compaction marker | Retention passes or compaction runs |
| Search and vector index | Delete by document or record id | Index refreshed |
| Operational tools | Delete through tool interface | Tool confirms |
| Backups | Expire by retention; re-apply after restore | Retention passes |



<a id="sec_16_4_7"></a>

### 16.4.7 Retention and Legal Holds in Code

**Definition.** Retention in code is the scheduled expiry of data by its retention class, suspended for data under legal hold.

**Purpose.** It makes the retention schedule happen on time, with evidence, without destroying data that litigation needs.

**What it includes.** The retention class as table metadata in the catalog or contract. A scheduled expiry job per class that counts first, deletes, then records evidence. Partition drops where tables are partitioned by date. Lifecycle rules for files, kept as code. A hold table, written by the legal process, that every expiry job and deletion hook reads. Object lock in legal hold mode for files under hold. A test that inserts a held record and checks that it survives expiry. A short example in SQL:

``` sql
-- Expiry job for class "service-2y": dry run first, then delete and record.
CREATE TEMP TABLE expiring AS
SELECT c.case_id, c.customer_id
FROM customer.service_case AS c
WHERE c.closed_at < current_date - INTERVAL '2' YEAR
  AND NOT EXISTS (SELECT 1 FROM governance.legal_hold AS h
                  WHERE h.subject_id = c.customer_id
                    AND h.released_at IS NULL);

DELETE FROM customer.service_case
WHERE case_id IN (SELECT case_id FROM expiring);

INSERT INTO governance.expiry_evidence
SELECT 'customer.service_case', 'service-2y', current_timestamp, count(*)
FROM expiring;
```

**Why it is needed.** Retention written in a policy but not in code does not happen, and data kept too long is a liability. Expiry that ignores holds is worse: it destroys evidence. An erasure request for held data is recorded and completed when the hold is released, as legal advises. The schedule and the holds are set in the *Data Governance Handbook*, [Chapter 16 (Retention Schedules and Legal Hold)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold).

**Example.** The retailer’s deletion orchestrator sends each request to 23 deletion hooks. Each hook returns a receipt with the data set, the rows removed and the time. A request closes when every hook has answered. Each receipt records when maintenance will physically remove the old files, and a follow-up check confirms it. A receipt missing after three days pages the owning team. Auditors receive the receipts, never the customers’ data.

> [!WARNING]
>
> ### Common Pitfall
>
> Deleting rows but keeping history. A delete in an open table hides the row while snapshots still hold it for weeks. Set snapshot expiry and clean-up so that deleted data is physically gone within the legal deadline.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how deletion reaches derived data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Hooks on every product and index, called by an orchestrator | Many derived data sets | Complete and provable; hooks to build and test |
> | Rebuild derived data from cleaned sources | Derived data rebuilt often anyway | Simple; waits for the next rebuild |
> | Short retention on derived data | Temporary or intermediate data | Deletion by expiry; limits reuse |

*Developed as a case:* [A restore is a time machine](https://cesarcastrocuba.github.io/docforge-data-engineering/site/erase-rotate-restore/index.html).

<a id="sec-test-data"></a>

## 16.5 Test Data without Personal Data

Developers need realistic data to build and test pipelines. Production copies give realism and risk. Better test data gives realism without the risk (<a href="#fig-16-5">Figure 16.5</a>).



<a id="fig-16-5"></a>

![Three ways to obtain test data, from riskiest to safest](../../assets/diagrams/rendered/ch16-testdata.png)

*Figure 16.5: Three ways to obtain test data, from riskiest to safest*



<a id="sec_16_5_1"></a>

### 16.5.1 Why Not Production Copies

**Definition.** A production copy is a full or partial copy of production data used in development or test environments.

**Purpose.** Naming its risks explains why other methods are needed.

**What it includes.** Test environments have weaker access controls, more users and more tools. Copies outlive their purpose and escape deletion requests. Developers and vendors see data they have no need to see. Laws require purpose limitation and minimization, which test use rarely meets. Breaches of test environments are common and are reported like any other.

**Why it is needed.** A full copy of the customer database in a test environment multiplies exposure for a convenience. Most testing needs realistic shapes and edge cases, not real people.

<a id="sec_16_5_2"></a>

### 16.5.2 Masked Subsets

**Definition.** A masked subset is a sample of production data in which personal fields have been masked or tokenized statically and relations preserved.

**Purpose.** It gives realistic data for integration tests with reduced risk.

**What it includes.** Sampling that keeps referential integrity, such as customers with their orders and returns. Static masking of every personal field by policy, as the second section describes. Consistent tokens so that joins still work. Checks that the subset contains no clear values. Refresh on a schedule, with old subsets deleted. Residual risk measured before use.

**Why it is needed.** Masked subsets keep the oddities of real data, such as strange encodings and rare combinations, which synthetic data may miss. They still derive from real people, so they need controls, but far fewer than clear copies.

<a id="sec_16_5_3"></a>

### 16.5.3 Synthetic Data

**Definition.** Synthetic data is artificial data generated to reproduce the structure and statistical properties of real data without containing real records.

**Purpose.** It provides realistic test and development data with low privacy risk.

**What it includes.** Generators that learn distributions and relations from production data and sample new records. Rule-based generators that create data from schemas and business rules. Checks of fidelity: distributions, correlations and referential integrity. Checks of privacy: no generated record too close to a real one. Training of generators inside the protected zone. Synthetic data also fills gaps, such as rare cases that real data lacks.

**Why it is needed.** Synthetic data can be shared with vendors, used on laptops and kept long term without the duties of personal data. When well made, it exercises pipelines as real data does. It is not perfect, and generators can memorize real records, so privacy checks matter.

<a id="sec_16_5_4"></a>

### 16.5.4 Hand-Made Fixtures

**Definition.** Hand-made fixtures are small data sets written by engineers to test specific rules and edge cases.

**Purpose.** They give exact control over what a test checks.

**What it includes.** A few rows per case: normal, null, duplicate, boundary, error. Names and identifiers that are obviously fictitious. Fixtures stored in the repository beside tests, as <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a> describes for unit tests. Generated fixtures from templates for larger cases. No production values copied in, even partially.

**Why it is needed.** Unit tests need precise inputs. Production samples rarely contain the edge case a test targets. Fixtures make the case explicit and free of personal data by construction.

<a id="sec_16_5_5"></a>

### 16.5.5 Controls for Test Environments

**Definition.** Controls for test environments are the rules and checks that keep personal data out of development and test.

**Purpose.** They enforce the choice of safe test data.

**What it includes.** A policy that forbids clear personal data outside production, with named exceptions approved by the privacy office. Scans of test environments with the detection of the first section. Blocked replication paths from production to test except through masking. Automatic expiry of test data sets. Reporting of findings to owners and the privacy office.

**Why it is needed.** Policies without checks are broken quietly when a deadline looms. A scan that finds clear e-mails in a test schema and alerts its owner keeps the policy alive.

<a id="tbl-16-6"></a>



Table 16.6: Market examples of synthetic and test data tools (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source synthetic data libraries | <span data-product="synthetic-data-vault">Synthetic Data Vault</span> (SDV), <span data-product="synthpop">Synthpop</span> | Run in house; fidelity and privacy checks partly yours |
| Synthetic data and test data services | <span data-product="mostly-ai">MOSTLY AI</span>, <span data-product="tonic-ai">Tonic.ai</span> | Generators with fidelity and privacy reports; data or models processed by the service |
| Test data management suites | <span data-product="perforce-delphix">Delphix</span> (Perforce), <span data-product="k2view">K2view</span> | Masked subsets and provisioning of environments; broader scope, heavier setup |



Examples, not recommendations; check the provider’s current documentation.

<a id="tbl-16-7"></a>



Table 16.7: Methods for test data

| Method | Realism | Privacy risk | Effort | Fits |
|:---|:---|:---|:---|:---|
| Production copy | Full | High | Low | Rarely justified |
| Masked subset | High | Medium | Medium | Integration tests |
| Synthetic data | Good, depends on generator | Low | Medium | Development, vendors, demos |
| Hand-made fixtures | Exact for chosen cases | None | Low per case | Unit tests |



**Example.** A scan of the retailer’s test environments found 41 schemas with clear customer data, some copied three years before. Two belonged to a vendor’s project that had ended. The team deleted them and blocked direct replication from production. Integration tests moved to a masked subset of 200,000 customers with their orders, refreshed monthly. Development and vendor work moved to synthetic data generated in the production zone. A follow-up scan three months later found one schema with clear data, created by a script that bypassed the block. The script was fixed, and the scan became weekly.

> [!WARNING]
>
> ### Common Pitfall
>
> Synthetic data without privacy checks. Generators can reproduce real records, especially rare ones. Test generated data for records too close to real people before releasing it outside the protected zone.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how test environments get data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Masked subsets refreshed regularly | Integration tests need real oddities | Realistic; still derived from people, needs controls |
> | Synthetic data | Development, vendors, long-lived environments | Low risk; fidelity must be checked |
> | Hand-made fixtures only | Unit and contract tests | No risk; limited realism |

<a id="sec-erasing-a-customer-everywhere"></a>

## 16.6 Worked Example — Erasing a Customer Everywhere

**Context and constraints.** The retailer received about 1,100 erasure requests a year. The privacy office handled them by sending tickets to system owners. On average, completion took 19 days, and several requests came close to the one-month limit. An audit sampled 20 erased customers and found 14 still present in the lakehouse. Customer data was found in 23 data sets beyond the source systems: copies, derived tables, feature tables, the search index of the web shop and two operational tools fed by reverse ETL.

**Alternatives considered.** The team compared three approaches.

<a id="tbl-16-8"></a>



Table 16.8: Options considered for erasing a customer

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| More tickets, with a checklist of 23 data sets | No new system | Rejected: the list would go stale as data sets changed |
| Delete only in sources and rebuild everything weekly | Simple rule | Rejected: some data sets were not rebuilt; weekly rebuilds too costly |
| Deletion orchestrator with hooks, guided by lineage | Complete, provable, scales | Chosen |



**Outcome.** The team built an orchestrator that received verified requests from the privacy office’s tool. It resolved the customer’s identifiers through the identity service. It used the classification index and lineage to list affected data sets. It called deletion hooks on each product, the open tables, the indexes and the operational tools. Personal tables got 7-day snapshot expiry. Backups kept their 35-day retention, and a deletion log was re-applied after any restore. Evidence was stored per request, with a hashed identifier.

<a id="tbl-16-9"></a>



Table 16.9: Erasure before and after one year

| Measure | Before | After one year |
|:---|:---|:---|
| Mean time to complete erasure | 19 days | 4 days |
| Data sets covered automatically | 0 | 23 of 23, plus 9 new ones added since |
| Audit sample still present | 14 of 20 | 0 of 20 |
| Requests near the deadline | ~6 a year | 0 |
| Manual tickets per request | ~12 | 1, for a legacy system |





<a id="fig-16-6"></a>

![The erasure orchestrator: from a verified request to evidence, the places it reaches, and the restore that brought 43 customers back. Dashed: the fix added after the failure.](../../assets/diagrams/rendered/ch16-retailer-erase.png)

*Figure 16.6: The erasure orchestrator: from a verified request to evidence, the places it reaches, and the restore that brought 43 customers back. Dashed: the fix added after the failure.*



**Costs and measures.** Building the orchestrator and the first hooks took four months for three engineers. Each new data product got its hook from the product template of <a href="ch13-building-data-products.md#sec-building-data-products">Chapter 13</a>. One legacy system without an interface still needed a manual ticket. Daily batching of deletes in open tables kept compute costs low, at about 600 euros a month for rewrites and clean-up (<a href="#fig-16-6">Figure 16.6</a>).

**Failure scenario.** In the ninth month, the support desk restored a customer service database after a faulty upgrade. The upgrade had also corrupted the archived logs, so the last clean point was a backup from 12 days earlier. The team re-applied the deletion log, as planned. But the log covered only deletions from the lakehouse and products, not from the service database itself, which had its own deletion path. Forty-three erased customers reappeared in the service tool. Their records then flowed back into the lakehouse through the next night’s ingestion.

A data engineer noticed when the orchestrator flagged identifiers it had already deleted. The team extended the deletion log to every system with a hook, including the source systems. The restore runbook of <a href="ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">Chapter 18</a> gained a step: re-apply deletions before reconnecting the restored system to pipelines. The orchestrator gained a check that alerts when an erased identifier appears in any new ingestion. The lesson was that a restore is a time machine, and deletions must be replayed before it rejoins the present.

> [!NOTE]
>
> ### Review Checklist — Privacy Engineering in Pipelines
>
> - □ Personal data is detected in ingestion, in continuous integration and in files.
> - □ Detection proposals are reviewed and recorded as classifications in contracts and catalog.
> - □ Protection is applied by policy from classifications, through shared functions.
> - □ Tokens use secret keys held in a key service; unkeyed hashes are not used.
> - □ Residual risk is measured before protected data is shared beyond the company.
> - □ Format-preserving encryption is used only where formats must be kept and domains are large.
> - □ Every data set with personal data has a deletion hook reached by an orchestrator.
> - □ Snapshot expiry on personal tables fits within the legal deadline.
> - □ Deletions are re-applied after every restore, before systems rejoin pipelines.
> - □ Test environments use masked subsets, synthetic data or fixtures, and are scanned.

*Developed as a case:* [A restore is a time machine](https://cesarcastrocuba.github.io/docforge-data-engineering/site/erase-rotate-restore/index.html).

<a id="sec_16_7"></a>

## 16.7 Chapter Review

<a id="sec_16_7_1"></a>

### 16.7.1 Key Takeaways

- Personal data includes indirect identifiers and behavior linked to a person, not only names.
- Detect personal data where it enters, and keep detecting as sources change.
- Apply masking and tokenization by policy from classifications, not by hand per pipeline.
- Unkeyed hashes are not anonymization; keyed tokens remain personal data.
- Format-preserving encryption is for fixed formats and large domains only.
- A deletion is complete only when every copy, index and old file is gone.
- A restore brings erased people back unless deletions are replayed first.

<a id="sec_16_7_2"></a>

### 16.7.2 Review Questions

1.  Why does pseudonymized data remain personal data (<a href="#sec-detecting-personal-data">Section 16.1</a>)?
2.  When should analysts receive a protected copy rather than dynamically masked data (<a href="#sec-masking-tokenization">Section 16.2</a>)?
3.  Why is format-preserving encryption weak for small domains (<a href="#sec-format-preserving-encryption">Section 16.3</a>)?
4.  How do backups meet both the duty to delete and the duty to recover (<a href="#sec-deletion-requests">Section 16.4</a>)?
5.  What did the service database restore reveal about the deletion log (<a href="#sec-erasing-a-customer-everywhere">Section 16.6</a>)?

<a id="sec_16_8"></a>

## 16.8 Further Reading

<!-- library:further-reading ch16 -->

- Court of Justice of the European Union. Judgment of 4 September 2025, *EDPS v SRB*, C-413/23 P.
- Regulation (EU) 2016/679 (General Data Protection Regulation). 2016.
- Dworkin, M. *Recommendation for Block Cipher Modes of Operation: Methods for Format-Preserving Encryption*. NIST Special Publication 800-38G, 2016.
- Sweeney, L. “k-Anonymity: A Model for Protecting Privacy”. *International Journal of Uncertainty, Fuzziness and Knowledge-Based Systems*, 10(5), 2002.
- Narayanan, A. and Shmatikov, V. “Robust De-anonymization of Large Sparse Datasets”. *IEEE Symposium on Security and Privacy*, 2008.
- Krawczyk, H., Bellare, M. and Canetti, R. *HMAC: Keyed-Hashing for Message Authentication*. RFC 2104, 1997.
- European Data Protection Board. *Guidelines 01/2025 on Pseudonymisation*. EDPB, 2025.
- PCI Security Standards Council. *Payment Card Industry Data Security Standard: Requirements and Testing Procedures, Version 4.0.1*. PCI SSC, 2024.
- Cronk, R. J. *Strategic Privacy by Design*, 2nd ed. IAPP, 2022.
- Microsoft Presidio documentation. microsoft.github.io/presidio.
- Explosion. *spaCy Documentation*. spacy.io.
- Amazon Web Services. *Amazon Macie User Guide*.
- Google Cloud. *Sensitive Data Protection*. docs.cloud.google.com.
- Microsoft. *Microsoft Purview Data Classification*. learn.microsoft.com.
- BigID. *Documentation*. bigid.com.
- Collibra. *Data Classification*. productresources.collibra.com.
- Informatica. *Cloud Data Governance and Catalog*. docs.informatica.com.
- DataCebo. *Synthetic Data Vault Documentation*. docs.sdv.dev.
- Nowok, B., Raab, G. M. and Dibben, C. “synthpop: Bespoke Creation of Synthetic Data in R”. *Journal of Statistical Software* 74(11), 2016.
- MOSTLY AI. *Documentation*. mostly.ai/docs.
- Tonic.ai. *Documentation*. docs.tonic.ai.
- Perforce. *Delphix Documentation*. help.delphix.com.
- K2view. *Test Data Management*. support.k2view.com.

<!-- /library -->

---

← [15. Serving Data](ch15-serving-data.md) · [Contents](../../README.md) · [17. Encryption and Secrets in Data Code](ch17-encryption-and-secrets-in-data-code.md) →
