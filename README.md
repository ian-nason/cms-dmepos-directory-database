# CMS DMEPOS Supplier Directory

Complete current CMS Medical Equipment Suppliers CSV snapshot retrieved 2026-12-20; 56,628 public business records. No historical directory claim.

provider_id is the CMS source identifier, not an assumed NPI. One record can list multiple specialties, provider types, and supplies. Source spelling acceptsassignement and all pipe-separated values are preserved. Directory inclusion does not establish coverage of a particular item or an individual payment. Addresses and telephone numbers are public business data.

[Official CMS source](https://data.cms.gov/provider-data/dataset/ct36-nrcq). Source-lock records immutable raw/compressed checksums, source URLs and retrieved metadata. Complete source files are retained under sources/; for market, these provenance archives also include non-DME categories, while the database contains DME only. Every ingested cell was compared with independent Python CSV parsing. CMS API counts and three middle-file records were independently checked. Metadata tables are excluded from catalog counts.

```python
import datapond
con = datapond.connect('cms-dmepos-directory')
try:
    con.execute("SET threads=1; SET memory_limit='128MiB'; SET max_temp_directory_size='0B'")
    print(con.execute("SELECT provider_id, businessname, practicestate FROM supplier_directory LIMIT 5").fetchall())
finally:
    con.close()
```

```r
library(datapond)
con <- dp_connect('cms-dmepos-directory')
tryCatch({
  DBI::dbExecute(con, "SET threads=1")
  DBI::dbExecute(con, "SET memory_limit='128MiB'")
  DBI::dbExecute(con, "SET max_temp_directory_size='0B'")
  print(DBI::dbGetQuery(con, "SELECT provider_id, businessname, practicestate FROM supplier_directory LIMIT 5"))
}, finally=dp_disconnect(con))
```

Public-client verification is recorded separately at publication. Small results can still require remote scans; DuckDB memory bounds do not bound all process memory. Preserve CMS attribution and any third-party notices; no blanket CC0 claim. No restricted claims or employer data are included. Other CMS families are separately scoped in the registry and BACKLOG.json.

Immutable release: https://huggingface.co/datasets/Nason/cms-dmepos-directory-database/tree/9ec445954e2f7725f0fbbde0c6834cf072d35086 (previous release: https://huggingface.co/datasets/Nason/cms-dmepos-directory-database/tree/9d92808fbf3e3f0757d1d5e7a45b73c09a243604)


### Standalone source checkout

Install requirements.txt and run the family-specific build_*.py script from this checkout. Frozen source inventories resolve beside the script. build.py supplies shared helpers; its utilization plan is required only when running utilization builds. Program archives are built by build_program.py followed by build_program_archive.py. Builders refresh from the inventoried official URLs; for exact past releases use the retained immutable source archives and verify source-lock hashes. The published database and original source archives are unchanged by this source-layout repair.
