← [16. Privacy Engineering in Pipelines](ch16-privacy-engineering-in-pipelines.md) · [Contents](../../README.md) · [18. Backup, Restore and Recovery Drills](ch18-backup-restore-and-recovery-drills.md) →

<a id="sec-encryption-secrets-data-code"></a>

# 17. Encryption and Secrets in Data Code

Encryption is often treated as a box to tick. The storage service encrypts at rest, the connection uses TLS, and the audit is satisfied. Then a pipeline writes a decrypted extract to a shared folder, or a password sits in a notebook. Or a missing key blocks the restore of the order database for nine hours. Encryption protects data only when keys are managed, access to them is narrow and the code that touches data respects both. The *Security Architecture Handbook* ([Chapter 15](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch15-cryptography-and-key-management.md#sec-cryptography-key-management)) treats cryptographic architecture: algorithms, key hierarchies and services. The *Data Architecture Handbook*, [Chapter 17 (Encryption and Key Management for Data)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data), designs encryption across stores. This chapter treats what data engineers write. It covers encrypting files and columns, envelope encryption with key services, secrets for pipelines, signing and integrity, and key rotation. It closes with the rotation of the keys of the retailer’s lakehouse.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Pipelines hold passwords or keys in code, configuration or notebooks.
> - Sensitive columns need protection beyond the storage layer’s encryption.
> - Nobody knows how long a key rotation would take or what it would break.
> - Files are exchanged with partners and must be confidential and tamper-evident.
> - An exercise showed that a missing key blocks recovery.

> [!TIP]
>
> ### Key Takeaway
>
> Data code should never see a long-lived secret or a master key. It asks a service for short-lived credentials and data keys, uses them, and lets the service manage, rotate and audit the rest.

<a id="sec-encrypting-files-columns"></a>

## 17.1 Encrypting Files and Columns

Storage services encrypt everything at rest. That protects against stolen disks, not against anyone who can read the bucket. Encryption inside files and columns adds protection that follows the data (<a href="#fig-17-1">Figure 17.1</a>).



<a id="fig-17-1"></a>

![Layers of encryption and what each protects against](../../assets/diagrams/rendered/ch17-layers.png)

*Figure 17.1: Layers of encryption and what each protects against*



<a id="sec_17_1_1"></a>

### 17.1.1 Encryption at Rest by the Platform

**Definition.** Encryption at rest by the platform is the encryption of stored data by the storage service or database. The provider or the customer manages the keys.

**Purpose.** It is the baseline that protects data on media outside the provider’s control.

**What it includes.** Storage encryption enabled by default in most cloud services. Choice of provider-managed keys or customer-managed keys in the company’s key service. Customer-managed keys give control over rotation, revocation and audit. Encryption is transparent to readers with permission, so it does not protect against overly broad access. The *Data Architecture Handbook*, [Chapter 17 (Encryption and Key Management for Data)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data), decides which stores use customer-managed keys.

**Why it is needed.** Platform encryption is necessary and almost free. It is also often mistaken for complete protection. Anyone with read permission on the bucket reads clear data. The layers above address that gap.

<a id="sec_17_1_2"></a>

### 17.1.2 File-Level Encryption

**Definition.** File-level encryption encrypts whole files with a data key before they are written, so that only holders of the key can read them.

**Purpose.** It protects files that travel or sit in shared locations.

**What it includes.** Encryption with an authenticated cipher such as <span data-source="fips-197">AES</span> in Galois/Counter Mode. A data key per file or per batch, wrapped by a key-encryption key, as the next section describes. Metadata that records which key wraps the data key. Use for exports to partners, archives, files in transit through shared storage and backups. Libraries such as authenticated encryption toolkits handle the details.

**Why it is needed.** A file copied to a partner’s bucket or a shared folder leaves the protections of the original store. File-level encryption keeps it protected wherever it goes. Only the intended recipient, with access to the key, can read it.

<a id="sec_17_1_3"></a>

### 17.1.3 Column-Level Encryption

**Definition.** Column-level encryption encrypts selected columns of a table, so that readers without the key see ciphertext in those columns.

**Purpose.** It protects sensitive fields in tables that many people can read for other columns.

**What it includes.** Encryption of values before writing, in the pipeline. Formats that support modular encryption, such as Parquet’s specification for encrypted columns and footers. Different keys for different columns, so that access can be granted per column. Readers with key access decrypt transparently through the engine or library. Encrypted columns cannot be filtered or joined by value unless encryption is deterministic.

**Why it is needed.** Analysts may need a table’s purchase amounts but not its phone numbers. Column-level encryption lets one table serve both without copies. It is heavier than masking by policy and suits fields that must stay protected even if policies fail.

<a id="sec_17_1_4"></a>

### 17.1.4 Deterministic and Randomized Encryption

**Definition.** Deterministic encryption gives the same ciphertext for the same value and key; randomized encryption gives a different ciphertext each time.

**Purpose.** The choice decides whether encrypted values can be joined and grouped, and how much they reveal.

**What it includes.** Randomized encryption with a fresh nonce per value hides equality and is the safer default. Deterministic encryption enables equality joins, grouping and lookups, at the cost of revealing which rows share a value. Deterministic modes resistant to nonce misuse, such as AES-SIV, are preferred over ad hoc schemes. For joins on personal data, tokenization from <a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a> often fits better.

**Why it is needed.** Teams that encrypt deterministically everywhere leak frequency information: the most common ciphertext is probably the most common value. Teams that encrypt randomly everywhere cannot join. Choosing per column avoids both mistakes.

<a id="sec_17_1_5"></a>

### 17.1.5 Encryption in Transit

**Definition.** Encryption in transit protects data moving between systems, typically with Transport Layer Security.

**Purpose.** It prevents reading and tampering on the network.

**What it includes.** TLS for connections to databases, storage, streams and interfaces, with certificate validation turned on. Mutual TLS between services where identities must be checked both ways. Encrypted connections enforced by the server, so that clients cannot fall back to clear text. Current protocol versions, such as TLS 1.3 where supported. Drivers configured to verify certificates rather than to trust everything.

**Why it is needed.** A connection string with “verify certificates: false” is common in data code. It was added to fix an error once and never removed. It allows an attacker in the network path to read the data. Enforcing verification removes that silent weakness.

<a id="sec_17_1_6"></a>

### 17.1.6 Performance and Cost of Encryption

**Definition.** The performance and cost of encryption are the extra compute, latency and key service calls that encryption adds to pipelines.

**Purpose.** Knowing them lets engineers design encryption that pipelines can afford.

**What it includes.** Symmetric encryption on modern processors with hardware support is fast, often a small share of pipeline time. Key service calls cost money and add latency, so data keys are cached for a limited time and reused for many values. Column encryption prevents some engine optimizations on encrypted columns. Compression before encryption, because ciphertext does not compress.

**Why it is needed.** A pipeline that calls the key service for every row will be slow and expensive. A pipeline that caches a data key for an hour and encrypts millions of values with it is fast. The design, not the cipher, decides the cost.

<a id="tbl-17-1"></a>



Table 17.1: Layers of encryption

| Layer | Protects against | Visible to authorized readers | Typical owner |
|:---|:---|:---|:---|
| Storage encryption | Stolen media, provider staff | Clear | Platform team |
| File encryption | Files copied out of place | Clear with key | Pipeline team |
| Column encryption | Broad table access | Clear with column key | Pipeline team and owner |
| Deterministic column encryption | Broad access, keeps joins | Clear with key; equality visible | Pipeline team |
| TLS in transit | Network reading, tampering | Clear | Platform and pipeline teams |



**Example.** The retailer’s payroll export went every month from the lakehouse to an external payroll provider. The file was written to a shared transfer bucket, readable by the transfer team. A review found that 14 people could read the clear file during the two days it waited. The pipeline now encrypts the file with a data key wrapped by a key that only the provider’s identity can use. The transfer team moves an encrypted file. The provider decrypts it on receipt with its own access to the key service.

> [!WARNING]
>
> ### Common Pitfall
>
> Disabling certificate checks. Drivers configured to accept any certificate turn TLS into encryption with an unknown party. Enforce verification in shared connection settings and test that a wrong certificate fails.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a sensitive column is protected.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Masking by policy at query time | Engine policies are trusted, one copy | Light; protection depends on policy correctness |
> | Column-level encryption | Protection must survive policy failure | Strong; key management and engine limits |
> | Tokenization | Joins and counts by value needed | Joinable; vault or keyed function to operate |

<a id="sec-envelope-encryption"></a>

## 17.2 Envelope Encryption with Key Services

Master keys should never leave a hardware-backed service. Envelope encryption lets code encrypt large data with local keys while the master keys stay in the service (<a href="#fig-17-2">Figure 17.2</a>).



<a id="fig-17-2"></a>

![Envelope encryption: data keys encrypt data, key-encryption keys in the service wrap data keys](../../assets/diagrams/rendered/ch17-envelope.png)

*Figure 17.2: Envelope encryption: data keys encrypt data, key-encryption keys in the service wrap data keys*



<a id="sec_17_2_1"></a>

### 17.2.1 Data Keys and Key-Encryption Keys

**Definition.** A data key encrypts data; a key-encryption key encrypts, or wraps, data keys.

**Purpose.** The two-level hierarchy lets large data be encrypted locally while the most valuable keys stay protected.

**What it includes.** Data keys generated by the key service on request, returned in plain and wrapped form. The plain data key used in memory to encrypt, then discarded. The wrapped data key stored beside the ciphertext. Key-encryption keys held in the key service, often in hardware security modules, not exportable from the service; imported key material can be escrowed outside it. Hierarchies with more levels for large estates, such as a key per domain wrapping keys per table.

**Why it is needed.** Sending every byte to a key service would be slow and costly. Keeping master keys in application memory would be dangerous. Envelope encryption gives local speed and central control. It is the pattern behind most cloud storage encryption.

<a id="sec_17_2_2"></a>

### 17.2.2 Key Services

**Definition.** A key service is a managed system that creates, stores, uses and audits cryptographic keys, typically backed by hardware security modules.

**Purpose.** It gives data code cryptographic operations without exposing keys.

**What it includes.** Operations such as generate data key, encrypt, decrypt, sign and verify, called through an interface. Access policies that state which identities may use which keys for which operations. Audit logs of every use. Rotation features for key-encryption keys. Regional placement and residency options. Cloud providers offer key services; self-hosted secret and key managers exist too.

**Why it is needed.** A key service turns key management from a craft into a configuration. Policies replace files on servers, and audit logs replace trust. The code becomes simpler, because it calls an interface instead of handling raw keys.

<a id="sec_17_2_3"></a>

### 17.2.3 Envelope Encryption in Pipelines

**Definition.** Envelope encryption in pipelines is the use of the data key pattern inside batch and streaming jobs.

**Purpose.** It lets pipelines encrypt and decrypt at scale without leaking keys.

**What it includes.** A job requests a data key per file, partition or time window. It encrypts values or files locally and writes the wrapped key with the output. Readers unwrap the key through the service if their identity is permitted. Plain data keys live only in memory for a limited time and are never logged. Encryption libraries manage caching, nonces and formats. A short example with the Python `cryptography` library; `wrap` and `unwrap` are the two calls to the key service:

``` python
import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

def encrypt_file(plain: bytes, table: str, wrap) -> dict:
    data_key = AESGCM.generate_key(bit_length=256)
    nonce = os.urandom(12)                   # never reused with this key
    # The table name is bound as associated data: a file copied to
    # another table fails to decrypt.
    body = AESGCM(data_key).encrypt(nonce, plain, table.encode())
    wrapped, kek_id = wrap(data_key)         # call to the key service
    return {"body": body, "nonce": nonce, "wrapped_key": wrapped,
            "kek_id": kek_id, "table": table}

def decrypt_file(f: dict, unwrap) -> bytes:
    data_key = unwrap(f["wrapped_key"], f["kek_id"])  # policy checked here
    return AESGCM(data_key).decrypt(f["nonce"], f["body"], f["table"].encode())
```

The plain data key exists only inside the function. A test that moves a file to another table and expects decryption to fail proves that the binding works.

**Why it is needed.** Each team that invents its own encryption code makes its own mistakes: reused nonces, keys in logs, missing authentication. A shared library on the envelope pattern encodes the right choices once. Teams then encrypt by calling a function.

<a id="sec_17_2_4"></a>

### 17.2.4 Key Access Policies

**Definition.** Key access policies define which identities may use each key for which operations.

**Purpose.** They make keys the place where access to encrypted data is decided.

**What it includes.** Policies per key that list service identities and roles. Separation of encrypt and decrypt, so that a producer can write without being able to read. Conditions such as source network or required context values. Separate keys per domain, data class and environment. Review of policies as code, in pull requests. Alerts on use by unexpected identities.

**Why it is needed.** With envelope encryption, whoever can unwrap the data key can read the data. The key policy is therefore the real access control. A broad key policy undoes all the work of encrypting.

<a id="sec_17_2_5"></a>

### 17.2.5 Encryption Context and Binding

**Definition.** Encryption context is additional data bound to an encryption operation, which must be presented again to decrypt.

**Purpose.** It ties ciphertext to its intended use and records that use in audit logs.

**What it includes.** Context values such as table name, partition or purpose. The key service checks that decryption presents the same context. Audit logs record the context, which shows what was decrypted. Policies can require specific context values for specific identities. Context is not secret, so it must not hold sensitive values.

**Why it is needed.** Without context, a wrapped key copied from one table could be used to decrypt another if the identity has access. Context prevents such mix-ups and makes audit logs meaningful: “the margin job decrypted the sales table for March”.

<a id="sec_17_2_6"></a>

### 17.2.6 Keys and Recovery

**Definition.** Keys and recovery is the planning that ensures keys needed to read backups and archives are available when systems must be restored.

**Purpose.** It prevents encryption from turning a recovery into a loss.

**What it includes.** Inventory of keys that protect each backup and archive. Escrow of those keys in a separate, protected location, such as a dedicated partition of a hardware security module in the recovery organization. Tests that restore and decrypt from the escrowed keys alone. Retention of old key versions as long as data encrypted with them is kept. The *Security Architecture Handbook* ([Chapter 21](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture)) describes the retailer’s recovery vault and the escrowed keys.

**Why it is needed.** The retailer’s first cyber recovery exercise stopped for about nine hours because the order database key had not been escrowed. Encryption without key recovery is a form of deletion. Keys belong in recovery plans with the data they protect.

<a id="tbl-17-2"></a>



Table 17.2: Market examples of key management (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Key services of cloud providers | <span data-product="aws-kms">AWS Key Management Service</span>, <span data-product="azure-key-vault">Azure Key Vault</span>, <span data-product="google-cloud-kms">Google Cloud Key Management</span> | Managed, hardware-backed, integrated with that cloud’s storage; keys stay in that cloud |
| Self-hosted key and secret managers | <span data-product="hashicorp-vault">HashiCorp Vault</span> (IBM), <span data-product="openbao">OpenBao</span> | Run anywhere, many clouds; operation and availability are yours |
| Encryption libraries for applications | <span data-product="aws-encryption-sdk">AWS Encryption SDK</span>, <span data-product="google-tink">Google Tink</span>, <span data-product="libsodium">libsodium</span> | Envelope patterns and safe defaults in code; key storage comes from a service |



Examples, not recommendations; check the provider’s current documentation.

<a id="tbl-17-3"></a>



Table 17.3: Elements of envelope encryption

| Element | Holds | Lives in | Rotated by |
|:---|:---|:---|:---|
| Key-encryption key | Wraps data keys | Key service, hardware module | Service, yearly or on event |
| Table key | Wraps the data keys of one table | Beside table metadata (wrapped) | Re-wrapped when the key-encryption key rotates |
| Data key | Encrypts data | Memory (plain), beside data (wrapped) | New key per file, wrapped by a table key |
| Encryption context | Binds use | Request and audit log | n/a |
| Key policy | Who may use the key | Key service, as code | Pull request |
| Escrowed key copy | Recovery | Separate recovery location | With each rotation |



**Example.** The retailer’s lakehouse tables were first encrypted with one customer-managed key for all storage. Every pipeline identity could use it. A review showed that a reporting job could, in principle, decrypt the payroll tables. The team split keys by domain and data class: one key per domain for general data and separate keys for personal and payroll data. Key policies listed the jobs allowed to decrypt each one. The payroll key ended with four identities instead of 260.

> [!WARNING]
>
> ### Common Pitfall
>
> One key for everything. A single key used by every pipeline gives every pipeline access to every encrypted data set. Split keys by domain and class, and make key policies as narrow as table permissions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how keys are divided.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One key per environment | Small estate, few classes | Simple; broad access through one key |
> | Keys per domain and data class | Most platforms | Narrow access; more keys and policies |
> | Keys per table or data product | Highly sensitive data, strict separation | Narrowest; many keys to manage and rotate |

*Developed as a case:* [A restore is a time machine](https://cesarcastrocuba.github.io/docforge-data-engineering/site/erase-rotate-restore/index.html).

<a id="sec-secrets-for-pipelines"></a>

## 17.3 Secrets for Pipelines

Pipelines connect to databases, interfaces and services. Each connection needs a credential. How those credentials are stored and delivered decides much of the platform’s security (<a href="#fig-17-3">Figure 17.3</a>).



<a id="fig-17-3"></a>

![From long-lived secrets in code to short-lived credentials by identity](../../assets/diagrams/rendered/ch17-secrets.png)

*Figure 17.3: From long-lived secrets in code to short-lived credentials by identity*



<a id="sec_17_3_1"></a>

### 17.3.1 Why Secrets Leak

**Definition.** Secret leakage is the exposure of passwords, keys or tokens to people or systems that should not have them.

**Purpose.** Understanding how secrets leak shows where controls must be placed.

**What it includes.** Secrets in source code, committed and pushed. Secrets in notebooks, shared and exported. Secrets in configuration files copied between environments. Secrets in logs, printed during debugging. Secrets in container images and job definitions. Secrets in chat messages and tickets. Each path is common in data work, where exploration and production mix.

**Why it is needed.** A single leaked database password can expose the whole customer table. Public reports on leaked secrets in code repositories show millions of exposures a year. Data code, with its notebooks and quick scripts, is a frequent source.

<a id="sec_17_3_2"></a>

### 17.3.2 Secret Stores

**Definition.** A secret store is a service that holds secrets encrypted, controls access to them and delivers them to authorized workloads at run time.

**Purpose.** It removes secrets from code and configuration.

**What it includes.** Secrets stored under names, with versions. Access policies per secret, by workload identity. Delivery through an interface, environment injection by the orchestrator or mounted files. Audit of every read. Rotation features that update the secret and notify consumers. Code that refers to a secret by name, never by value.

**Why it is needed.** When a secret lives in a store, a code leak does not leak it. When it must change, it changes in one place. The audit log shows which job read it and when.

<a id="sec_17_3_3"></a>

### 17.3.3 Workload Identity

**Definition.** Workload identity is the authentication of a job or service to other systems with an identity issued by the platform, without a stored secret.

**Purpose.** It removes the need for long-lived credentials altogether.

**What it includes.** Identities assigned to jobs, containers or functions by the cloud or orchestrator. Short-lived tokens obtained automatically from the platform. Federation that lets workloads in one platform access another, such as a build system reaching a cloud. Permissions granted to the identity, not to a password. Databases and storage that accept these identities directly.

**Why it is needed.** A credential that does not exist cannot leak. Workload identity is the most effective control against secret leakage. Where a system supports it, it should replace stored passwords.

<a id="sec_17_3_4"></a>

### 17.3.4 Dynamic Secrets

**Definition.** Dynamic secrets are credentials created on demand for a single run or short period and revoked afterwards.

**Purpose.** They limit the damage of a leaked credential to a short window.

**What it includes.** A secret manager that creates a database user for a job when it starts. Validity of minutes or hours, matched to the job’s duration. Automatic revocation when the lease ends. Permissions scoped to the job’s needs. Useful for systems that do not support workload identity directly.

**Why it is needed.** A static database password used by a pipeline for five years has been seen by many engineers. It has been copied into many places. A dynamic credential that expires after an hour is worth little to anyone who finds it.

<a id="sec_17_3_5"></a>

### 17.3.5 Secrets in Notebooks and Development

**Definition.** Secrets in notebooks and development concern how engineers and analysts access systems while exploring, without leaking credentials.

**Purpose.** It closes the most common path of secret leakage in data work.

**What it includes.** Personal identities with single sign-on for interactive work, not shared service accounts. Notebook environments that fetch credentials from the store by name. Scanning of notebooks and repositories for secrets before commit and in continuous integration. Removal of outputs that show secrets before sharing. Separate, limited credentials for development environments.

**Why it is needed.** Notebooks are shared, exported and committed far more casually than code. A password typed into a cell travels with every copy. Personal identities and store lookups keep notebooks free of secrets.

<a id="sec_17_3_6"></a>

### 17.3.6 Detecting Leaked Secrets

**Definition.** Detecting leaked secrets is the scanning of code, history, logs and artefacts for credentials, followed by revocation of any found.

**Purpose.** It catches leaks quickly and limits their impact.

**What it includes.** Scanners in pre-commit hooks and in continuous integration. Scans of repository history, since removing a secret from the latest version leaves it in old commits. Scans of logs and job outputs. Provider programmes that notify when their keys appear in public repositories. A procedure: revoke first, then investigate. The *Secure Software Delivery Handbook* treats secret scanning in delivery pipelines.

**Why it is needed.** Leaks will happen despite every control. What matters is how fast they are found and how fast the secret stops working. A secret revoked within an hour of a commit is a minor incident. One found after a year is a breach investigation.

<a id="tbl-17-4"></a>



Table 17.4: Approaches to secrets

| Approach | Secret exists | Lifetime | Leak impact | Fits |
|:---|:---|:---|:---|:---|
| Secret in code | Yes, in repository | Years | High | Never |
| Secret store | Yes, in store | Months | Medium | Systems without identity support |
| Dynamic secret | Yes, per run | Minutes to hours | Low | Databases, legacy services |
| Workload identity | No | Token minutes | Very low | Cloud services, modern databases |



**Example.** A scan of the retailer’s data repositories found 213 secrets, including 31 still valid. Nine were database passwords for production systems, three in notebooks shared with a vendor. All valid secrets were revoked in a day. Pipelines on the cloud platform moved to workload identities. Connections to three legacy databases used dynamic credentials issued per job. A pre-commit scan and a continuous integration check were added. In the following year, the checks blocked 48 commits with secrets, and none reached the main branch.

> [!WARNING]
>
> ### Common Pitfall
>
> Removing a secret from the latest commit only. The secret remains in repository history and in every clone. Revoke it first, then clean history if needed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a pipeline authenticates to a system.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Workload identity | The system accepts platform identities | No secret to leak; best default |
> | Dynamic secrets from a manager | The system needs a user and password | Short-lived; a manager to operate |
> | Static secret in a store | Neither option available | Better than code; rotate and audit it |

<a id="sec-signing-and-integrity"></a>

## 17.4 Signing and Integrity

Encryption keeps data secret. Integrity proves that data has not been changed and comes from whom it claims. Data pipelines need both (<a href="#fig-17-4">Figure 17.4</a>).



<a id="fig-17-4"></a>

![Checksums, signatures and manifests protect integrity along a pipeline, with the retailer’s example](../../assets/diagrams/rendered/ch17-integrity.png)

*Figure 17.4: Checksums, signatures and manifests protect integrity along a pipeline, with the retailer’s example*



<a id="sec_17_4_1"></a>

### 17.4.1 Checksums

**Definition.** A checksum is a value computed from data that changes if the data changes.

**Purpose.** It detects corruption and incomplete transfers.

**What it includes.** Cryptographic hashes such as SHA-256 to detect corruption, and tampering only when the hash travels separately or is signed. Faster non-cryptographic checksums for detecting accidental corruption. Checksums computed by the producer and verified by the consumer. Storage services that compute checksums on upload. Comparison of row counts and sums as a logical checksum for tables.

**Why it is needed.** A file truncated in transfer can still be parsed, with half its rows. A checksum catches the truncation before the data is loaded. Many silent errors in data exchange are found this way.

<a id="sec_17_4_2"></a>

### 17.4.2 Digital Signatures

**Definition.** A digital signature is a value created with a private key over data, which anyone with the public key can verify.

**Purpose.** It proves who produced data and that it has not changed since.

**What it includes.** Signing keys held in a key service or hardware module. Signatures over files or manifests rather than over every record. Verification by consumers with the producer’s public key or certificate. Timestamps from a trusted source where the time of signing matters. Signing services that use short-lived certificates tied to workload identities, a practice from software supply chains.

**Why it is needed.** A file from a partner that claims to be today’s price list might have been replaced in transit or in storage. A signature that verifies proves its origin and integrity. For regulated or financial data, that proof may be required.

<a id="sec_17_4_3"></a>

### 17.4.3 Manifests

**Definition.** A manifest is a file that lists the files of a delivery with their sizes, checksums and metadata.

**Purpose.** It lets consumers verify that a delivery is complete and unchanged.

**What it includes.** Names of all files in a batch, with sizes and hashes. Row counts and totals for each file. Producer, time and version. A signature over the manifest. Consumers that read the manifest first and refuse to load incomplete or mismatched deliveries. Open table formats keep similar metadata in their snapshots, as <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a> describes.

**Why it is needed.** A consumer that loads files as they appear may load a partial batch. A manifest written last and verified first turns “some files” into “all files or none”. It is the file-based equivalent of a transaction.

<a id="sec_17_4_4"></a>

### 17.4.4 Tamper-Evident Logs

**Definition.** A tamper-evident log is a record in which any change to past entries can be detected.

**Purpose.** It protects audit trails and evidence from silent alteration.

**What it includes.** Hash chains, where each entry includes the hash of the previous one. Storage with write-once retention, such as object lock in compliance mode. Periodic anchoring of the latest hash in an independent system. Use for deletion evidence, access logs and records of controls. Verification tools that recompute the chain.

**Why it is needed.** Evidence that can be edited is weak evidence. A deletion log or an access record that an administrator could alter will be questioned. Tamper-evident storage makes alteration visible, which makes the log trustworthy.

<a id="sec_17_4_5"></a>

### 17.4.5 Integrity of Pipeline Code

**Definition.** Integrity of pipeline code is the assurance that the code running in production is the code that was reviewed and built.

**Purpose.** It prevents tampered jobs from altering or stealing data.

**What it includes.** Builds in controlled pipelines with provenance records. Signed container images and packages, verified at deployment. Pinned dependencies with checked hashes. Deployment only from the main branch through the delivery pipeline. The *Secure Software Delivery Handbook* treats supply chain integrity, and the same controls apply to data code.

**Why it is needed.** A pipeline job has wide access to data. A modified dependency or a job deployed from a laptop can copy that data out. Integrity controls on code protect the data that code touches.

<a id="tbl-17-5"></a>



Table 17.5: Mechanisms for integrity of pipeline code and data

| Mechanism | Detects | Proves origin | Typical use |
|:---|:---|:---|:---|
| Checksum | Corruption, truncation | No | Every file transfer |
| Signature | Tampering | Yes | Partner files, regulated outputs |
| Manifest | Incomplete delivery | With signature | Multi-file batches |
| Tamper-evident log | Altered history | With anchoring | Evidence and audit |
| Signed builds | Tampered code | Yes | Pipeline deployments |



**Example.** The retailer received daily price files from 120 suppliers through a transfer service. Once, a supplier’s file was truncated in transfer, and 4,000 products lost their prices in the purchasing system for a day. The retailer asked suppliers to send a manifest with row counts and SHA-256 hashes. The ingestion step verified the manifest before loading. Twenty large suppliers also signed their manifests. In the first year, the check refused 37 incomplete deliveries, each fixed by a resend before buyers noticed.

> [!WARNING]
>
> ### Common Pitfall
>
> Checksums computed by the consumer. A hash computed after the file arrived proves only that it arrived as it is now. The producer must compute and send it, so that the consumer can compare.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what integrity proof a file exchange requires.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Checksums in a manifest | Internal transfers, accidental errors | Cheap; no proof of origin |
> | Signed manifest | External partners, financial data | Origin and integrity; key management for partners |
> | Signed manifest plus tamper-evident archive | Regulated evidence | Strongest; most setup |

<a id="sec-key-rotation"></a>

## 17.5 Key Rotation in Practice

Keys age. They may leak without anyone knowing, and policies or standards set limits on their use. Rotation replaces them, and it must not break the data they protect (<a href="#fig-17-5">Figure 17.5</a>).



<a id="fig-17-5"></a>

![Rotating a key-encryption key re-wraps data keys without re-encrypting data](../../assets/diagrams/rendered/ch17-rotation.png)

*Figure 17.5: Rotating a key-encryption key re-wraps data keys without re-encrypting data*



<a id="sec_17_5_1"></a>

### 17.5.1 Why and When to Rotate

**Definition.** Key rotation is the replacement of a key by a new version, with data and systems moved to the new version.

**Purpose.** It limits how much data a single key exposes and how long a compromised key remains useful.

**What it includes.** Scheduled rotation, such as yearly for key-encryption keys, by policy or standard. Rotation on event, such as suspected compromise or the departure of an administrator with access. Rotation of secrets and credentials, which is often more frequent. Retirement of old versions after all data has moved. Rotation plans tested before they are needed.

**Why it is needed.** A key that has never been rotated is a key whose rotation nobody knows how to perform. On the day of a suspected compromise, the team learns under pressure. Regular rotation keeps the procedure practiced.

<a id="sec_17_5_2"></a>

### 17.5.2 Rotation in Envelope Encryption

**Definition.** Rotation in envelope encryption replaces key-encryption keys and re-wraps data keys, without re-encrypting the data itself.

**Purpose.** It makes rotation of large estates fast and cheap.

**What it includes.** The key service creates a new version of the key-encryption key. New data keys are wrapped with the new version. A job unwraps each stored data key with the old version and wraps it with the new one. Data files are not touched. Old versions remain available for decryption until re-wrapping completes, then are disabled. Many services rotate keys automatically and keep old versions for decryption.

**Why it is needed.** Re-encrypting 0.9 petabytes would take days and cost a lot of compute. Re-wrapping a few thousand table keys takes hours. Envelope encryption makes rotation practical at the scale of a lakehouse.

<a id="sec_17_5_3"></a>

### 17.5.3 Rotating Data Keys

**Definition.** Rotating data keys is the replacement of the keys that encrypt data, which requires re-encrypting the data.

**Purpose.** It is needed when a data key itself may be exposed.

**What it includes.** New data keys for new data happen naturally, with a key per file wrapped by a key per table. Re-encryption of old data is done by rewriting files with new keys, often during compaction, as <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a> describes. Prioritization by sensitivity and exposure. Tracking of files still under old keys. Full re-encryption reserved for real compromise of data keys.

**Why it is needed.** A data key exposed in a log reveals the files it encrypted, whatever happens to the master key. Re-wrapping does not help. Only rewriting those files with new keys does, which is why data keys should be narrow.

<a id="sec_17_5_4"></a>

### 17.5.4 Rotating Secrets without Downtime

**Definition.** Rotating secrets without downtime is a sequence that lets consumers move to a new credential before the old one stops working.

**Purpose.** It avoids outages caused by rotation itself.

**What it includes.** Create a new credential while the old one remains valid. Update the secret store. Consumers pick up the new value at their next fetch or restart. Monitor use of the old credential. Revoke it when its use has stopped. Two valid credentials at once, for a short overlap, are the key. Workload identities avoid this sequence entirely.

**Why it is needed.** Rotations that revoke first and update consumers later cause outages. After one such outage, teams stop rotating. A sequence with overlap makes rotation boring, which is how it should be.

<a id="sec_17_5_5"></a>

### 17.5.5 Caching and Long-Running Jobs

**Definition.** Caching and long-running jobs concerns jobs that hold keys or credentials in memory for longer than a rotation allows.

**Purpose.** It prevents rotations from breaking streaming jobs and long batches.

**What it includes.** Limits on how long plain data keys and credentials are cached, such as one hour. Refresh logic that fetches new keys or tokens when the cached ones expire. Handling of errors from revoked credentials by refetching rather than failing. Tests that rotate keys while a streaming job runs. Alerts when a job uses a key version scheduled for retirement.

**Why it is needed.** Streaming jobs run for weeks. A plain data key in memory keeps working after its wrapping key version is disabled; the danger is a wrapped key stored in state or a checkpoint, which cannot be unwrapped after a restart. Cache limits shorten the exposure of plain keys and force regular refetching. Rotations test such jobs whether anyone planned it or not.

<a id="sec_17_5_6"></a>

### 17.5.6 Preparing for Post-Quantum Cryptography

**Definition.** Preparing for post-quantum cryptography is making data code ready to replace public-key algorithms that quantum computers could break.

**Purpose.** It protects data with long retention from being recorded now and decrypted later.

**What it includes.** An inventory of algorithms in use: key exchange in connections, signatures on files and code, and wrapping in key services. Crypto-agility: algorithms named in configuration and shared libraries, never hard-coded in jobs. Hybrid key exchange in TLS where clients and servers support it. Symmetric data encryption with 256-bit keys, which remains strong. Tests that switch algorithms in a staging environment. Plans that follow the NIST standards <span data-source="fips-203">ML-KEM</span>, <span data-source="fips-204">ML-DSA</span> and <span data-source="fips-205">SLH-DSA</span> (FIPS 203, 204 and 205, 2024).

**Why it is needed.** Archives and backups kept for ten years outlive today’s public-key algorithms. Data captured in transit today could be decrypted when large quantum computers exist. Pipelines that can change an algorithm by configuration will migrate in weeks. Pipelines with algorithms buried in code will need a rewrite.

**Example.** The retailer’s inventory found RSA key wrapping in two partner file exchanges and in signatures on exported finance files. The shared crypto library gained configurable algorithms. Partner exchanges moved to hybrid TLS, and file keys for partners were encapsulated with hybrid ML-KEM, then wrapped with <span data-source="fips-197">AES</span>. Finance signatures were planned for ML-DSA. The finance archive, kept for ten years, was put first because its signatures must stay verifiable for that long.

<a id="sec_17_5_7"></a>

### 17.5.7 Evidence of Rotation

**Definition.** Evidence of rotation is the record that keys and secrets were rotated as policy requires.

**Purpose.** It satisfies audits and shows that the procedure works.

**What it includes.** Key service logs showing new versions and retirement of old ones. Inventory of data keys and their wrapping key versions after re-wrapping. Lists of secrets with last rotation date. Alerts for keys or secrets beyond their maximum age. Reports per domain for the governance office.

**Why it is needed.** Auditors ask when keys were last rotated. A team that answers with a report from the key service closes the question in minutes. A team that searches tickets spends days.

<a id="tbl-17-6"></a>



Table 17.6: Rotations and what they change

| Rotation | What changes | Data rewritten | Typical frequency |
|:---|:---|:---|:---|
| Key-encryption key | New version wraps data keys | No | Yearly, or on event |
| Data key | New key encrypts data | Yes, for old data | Per file or window; on exposure |
| Static secret | New password or token | No | Quarterly, or on event |
| Dynamic secret | New credential per run | No | Every run |
| Workload identity token | Automatic | No | Minutes |



**Example.** Before its first planned rotation, the retailer ran the procedure in a test environment with 200 tables. Re-wrapping took 14 minutes. A Spark job that stored a wrapped data key in its checkpoint failed on restart after the old version was disabled. The team changed the shared crypto library to keep no wrapped keys in checkpoints and set a one-hour cache limit. The library also refetched keys on decryption errors. The test passed on the second attempt.

> [!WARNING]
>
> ### Common Pitfall
>
> Disabling the old key too early. Data keys still wrapped by the old version become unreadable. Disable old versions only after an inventory shows that no data key depends on them, and keep escrowed copies for backups.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how key-encryption keys are rotated.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Automatic rotation by the key service | Service keeps old versions for decryption | Simple; old versions live on |
> | Scheduled re-wrap job with inventory | Old versions must be retired | Full control; job and inventory to maintain |
> | Rotation only on event | Low-risk keys, strict change control | Least effort; procedure rarely practiced |

*Developed as a case:* [A restore is a time machine](https://cesarcastrocuba.github.io/docforge-data-engineering/site/erase-rotate-restore/index.html).

<a id="sec-rotating-the-lakes-keys"></a>

## 17.6 Worked Example — Rotating the Lake’s Keys

**Context and constraints.** The retailer’s lakehouse held about 0.9 petabytes in about 2,400 tables. Each table had its own table key, which wrapped the keys of its files. Key-encryption keys per domain and data class in the cloud key service wrapped the table keys. Policy required yearly rotation of key-encryption keys and retirement of old versions within 30 days. The recovery vault of the *Security Architecture Handbook* needed escrowed copies of every key version that protected its backups. Nobody had rotated the keys since the lakehouse was built.

**Alternatives considered.** The platform team considered three methods.

<a id="tbl-17-7"></a>



Table 17.7: Options considered for rotating the lake’s keys

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Re-encrypt all data with new keys | Clean break | Rejected: days of compute and high cost for no added safety unless a data key itself was exposed |
| Automatic rotation, never retire old versions | No work | Rejected: policy required retirement; old versions would accumulate |
| Re-wrap all table keys with an inventory, then retire | Hours, not days; meets policy | Chosen |



**Outcome.** The team built a re-wrap job that read the inventory of table keys from the catalog. For each table, it unwrapped the table key with the old key version and wrapped it with the new one. The table name served as encryption context. It wrote progress to the inventory. The key material of each new version was generated in the retailer’s own hardware security module and imported into the key service; the original went to the recovery vault before re-wrapping began. Old versions were disabled for daily use after the inventory showed zero dependencies and a restore test from the vault succeeded. Their escrowed copies stay in the vault until the last backup they protect has expired, as <a href="#sec_17_2_6">Section 17.2.6</a> requires.

<a id="tbl-17-8"></a>



Table 17.8: Results of the key rotation

| Measure | Value |
|:---|:---|
| Tables re-wrapped | ~2,400 |
| Data rewritten | 0 bytes |
| Duration of re-wrap | ~3 hours |
| Key service calls | ~7,200 (unwrap, wrap, check per table) |
| Jobs that failed when old versions were disabled | 1 streaming job |
| Time to retire old versions | 12 days |





<a id="fig-17-6"></a>

![Rotating the lakehouse keys: the order of steps, the gates before old versions are disabled, and the job the inventory missed](../../assets/diagrams/rendered/ch17-retailer-rotation.png)

*Figure 17.6: Rotating the lakehouse keys: the order of steps, the gates before old versions are disabled, and the job the inventory missed*



**Costs and measures.** Building the job and inventory took three weeks for one engineer. The rotation itself cost little: key service calls and three hours of a small job. The escrow step added a day of coordination with the security team. The next yearly rotation ran from the same job in under three hours, with no failures (<a href="#fig-17-6">Figure 17.6</a>).

**Failure scenario.** On the day the old versions were disabled, one streaming job that wrote the refrigeration readings stopped. It ran an old version of the shared crypto library, from before the library stopped keeping wrapped keys in checkpoints. At start, it had stored its data key in wrapped form in its checkpoint, wrapped with the old version. The inventory listed table keys, not keys held in job checkpoints. An hour after the disablement, a worker restarted and tried to unwrap the stored key. The key service refused, and the job could no longer write. About 25 minutes of readings were buffered in the stream and replayed after a restart with the current library.

The review found 11 more jobs on old library versions. They had survived only because each had restarted after the new versions became primary. The keys in their checkpoints were therefore wrapped with the new version. The team added a check in the deployment pipeline that rejects jobs using library versions below a minimum. The rotation runbook gained a step: list running jobs and their library versions before disabling anything. The lesson was that rotation tests not only keys but every job that ever cached one.

> [!NOTE]
>
> ### Review Checklist — Encryption and Secrets in Data Code
>
> - □ Platform encryption at rest uses customer-managed keys for sensitive stores.
> - □ Files that leave their store are encrypted with data keys wrapped by a key service.
> - □ Sensitive columns are encrypted or tokenized according to their need for joins.
> - □ TLS certificate verification is enforced in shared connection settings.
> - □ Master keys never leave the key service, and key policies are narrow and reviewed as code.
> - □ Keys protecting backups are escrowed and tested in restores.
> - □ Pipelines use workload identities or dynamic secrets; no secret lives in code or notebooks.
> - □ Repositories, history and logs are scanned for secrets, and leaks are revoked first.
> - □ Deliveries carry manifests with producer checksums, signed for external partners.
> - □ Key rotation is scheduled, tested and backed by an inventory before old versions are disabled.

*Developed as a case:* [A restore is a time machine](https://cesarcastrocuba.github.io/docforge-data-engineering/site/erase-rotate-restore/index.html).

<a id="sec_17_7"></a>

## 17.7 Chapter Review

<a id="sec_17_7_1"></a>

### 17.7.1 Key Takeaways

- Storage encryption protects media, not data from people who can read the bucket.
- Envelope encryption gives local speed with central control of master keys.
- Key policies are the real access control for encrypted data; keep them narrow.
- A key that cannot be recovered turns encryption into deletion; escrow and test it.
- The safest secret is one that does not exist: prefer workload identities.
- Producers compute checksums and sign manifests; consumers verify before loading.
- Rotation is routine only when it has an inventory and every job refreshes its keys.

<a id="sec_17_7_2"></a>

### 17.7.2 Review Questions

1.  What does storage encryption at rest fail to protect against (<a href="#sec-encrypting-files-columns">Section 17.1</a>)?
2.  How does envelope encryption make rotation of a large lakehouse fast (Sections <a href="#sec-envelope-encryption">17.2</a> and <a href="#sec-key-rotation">17.5</a>)?
3.  Why is workload identity safer than a secret store (<a href="#sec-secrets-for-pipelines">Section 17.3</a>)?
4.  What does a signed manifest prove that a checksum computed on arrival does not (<a href="#sec-signing-and-integrity">Section 17.4</a>)?
5.  Why did the refrigeration job fail during rotation, and what prevented a repeat (<a href="#sec-rotating-the-lakes-keys">Section 17.6</a>)?

<a id="sec_17_8"></a>

## 17.8 Further Reading

<!-- library:further-reading ch17 -->

- National Institute of Standards and Technology. *Advanced Encryption Standard (AES)*, FIPS 197. 2001, updated 2023.
- National Institute of Standards and Technology. *Module-Lattice-Based Key-Encapsulation Mechanism Standard*. FIPS 203, 2024.
- National Institute of Standards and Technology. *Module-Lattice-Based Digital Signature Standard*. FIPS 204, 2024.
- National Institute of Standards and Technology. *Stateless Hash-Based Digital Signature Standard*. FIPS 205, 2024.
- National Institute of Standards and Technology. *Transition to Post-Quantum Cryptography Standards*. NIST IR 8547, 2026.
- Barker, E. *NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management: Part 1 – General*. NIST, May 2020.
- Dworkin, M. *Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC*. NIST Special Publication 800-38D, 2007.
- Harkins, D. *Synthetic Initialization Vector (SIV) Authenticated Encryption Using AES*. RFC 5297,
  2008. 
- Rescorla, E. *The Transport Layer Security (TLS) Protocol Version 1.3*. RFC 8446. IETF, 2018.
- Apache Parquet. “Parquet Modular Encryption”. parquet.apache.org.
- Ferguson, N., Schneier, B. and Kohno, T. *Cryptography Engineering*. Wiley, 2010.
- Sigstore project (OpenSSF). *Sigstore documentation*. Consulted December 2026.
- OWASP. *Secrets Management Cheat Sheet*. cheatsheetseries.owasp.org.
- Amazon Web Services. *AWS Key Management Service Developer Guide*. docs.aws.amazon.com.
- Microsoft. *Azure Key Vault Documentation*. learn.microsoft.com.
- Google Cloud. *Cloud Key Management Service*. docs.cloud.google.com.
- HashiCorp. *Vault Documentation*. developer.hashicorp.com.
- OpenBao. *OpenBao Documentation*. openbao.org.
- Amazon Web Services. *AWS Encryption SDK Developer Guide*. docs.aws.amazon.com.
- Google. *Tink Cryptographic Library*. developers.google.com/tink.
- libsodium. *libsodium Documentation*. doc.libsodium.org.

<!-- /library -->

---

← [16. Privacy Engineering in Pipelines](ch16-privacy-engineering-in-pipelines.md) · [Contents](../../README.md) · [18. Backup, Restore and Recovery Drills](ch18-backup-restore-and-recovery-drills.md) →
