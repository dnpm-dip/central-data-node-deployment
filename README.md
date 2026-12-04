# DNPM - Central Clinical Data Node Deployment Setup


**WORK IN PROGRESS**

## How to deploy
After having checked out this repository into a folder on the server, run
"init.sh" to set up some folders, then run "docker compose up -d"

## How to extract site availability logs
With a running docker composite, call "docker compose run --rm databaseDump". 
This creates a folder called "siteAvailabilityLogDump" inside the "ccdn-data"
docker volume and saves a .json dump named `<collection>_<today's date>.json` there
(e.g. `siteAvailabilityReports_2026-10-06.json`).

You can define output filename and a filter query by defining variables like so:
```
FILTER='{\"site\":\"UKJ\"}' FILENAME=ukjLog.json docker compose run --rm databaseDump
```

To dump a different collection of the `ccdn` database (default: `siteAvailabilityReports`), set `COLLECTION`:
```
COLLECTION=backup FILENAME=backup.json docker compose run --rm siteLogDump
```

## Backup encryption keypair
Submissions, reports and deletion events are backed up into the `backup` collection of the
MongoDB, with their content encrypted (RSA-OAEP-SHA256 + AES-256-CBC hybrid scheme). The CCDN
only needs the **public** key; the private key is only needed for extraction and should be kept
off the server, protected by a passphrase.

Create the keypair once, offline (not on the PROD server):
```
# private key, 4096 bit RSA, AES-256-encrypted with a passphrase (prompts for it)
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:4096 -aes256 -out private.pem
# public key in X.509 SubjectPublicKeyInfo format ("-----BEGIN PUBLIC KEY-----")
openssl pkey -in private.pem -pubout -out public.pem
```
Copy only `public.pem` to `config/public.pem` of this deployment (the container reads it from
`/ccdn_config/public.pem`, see `CCDN_BACKUP_ENCRYPTION_PUBLIC_KEY_PATH`) and restart the ccdn
service. Without it, the backups fail (logged as errors), everything else keeps working.
Don't use `openssl rsa -RSAPublicKey_out`: its `BEGIN RSA PUBLIC KEY` (PKCS#1) format can't be read by the CCDN.

## How to extract backups
With the mongodb service running, `./backup-extract.sh` streams the matching backup documents out
of the MongoDB and decrypts them directly into a target folder, without an intermediate dump. It
asks for the target folder, shows the free space there and the estimated size of the decrypted
data, and stops before the target filesystem runs full (keeping `--min-free` MB, default 500, free).
Rerunning with the same target folder skips already extracted files, so an interrupted
extraction can be resumed. The private key is asked for (`-k`), as is its passphrase (once).

Filters apply to the unencrypted fields `tan`, `site`, `usecase`, `type` (`submission`, `report`,
`deletion`) and `submittedAt`:
```
# only list what would be extracted, and the estimated size
./backup-extract.sh --list --site UKT,UKFR --usecase MTB
# all submissions of Q1 2026
./backup-extract.sh --type submission --from 2026-01-01 --to 2026-04-01
# raw MongoDB filter on the unencrypted fields
./backup-extract.sh --filter '{"site": {"$ne": "UKT"}}'
```
See `./backup-extract.sh --help` for all options. Output is `<target>/<site>/<usecase>/<tan>.<type>.json`
plus an index `<target>/manifest.tsv`. The decrypted files contain clinical data: delete them
(and the private key) from the server once they're no longer needed.

Deletion notices of type `manual-deletion` (see below) are not encrypted; they are extracted as
`<tan>.manual-deletion.json` with their plain fields, including the comment in `content`.

## How to manually delete backups
With the mongodb service running, `./backup-delete.sh` deletes the backed up submission and report
of the given TANs from the `backup` collection, along with their ciphertext parts in `largeBackupParts`
and the report in `quarter-reports`. Deletion events are never touched. For each deleted
submission-report pair, it inserts a deletion notice with the same plain fields (`tan`, `site`,
`usecase`, `submittedAt` = time of the deletion), type `manual-deletion` and the unencrypted comment
as `content` (`no-comment` if none was given):
```
# show what would be deleted
./backup-delete.sh --dry-run TAN1 TAN2
# delete, with a comment
./backup-delete.sh -c "Withdrawn consent, ticket #123" TAN1 TAN2
```
Each TAN must have exactly one submission and one report with matching `site`, `usecase` and
`submittedAt`, otherwise nothing at all is deleted; `--no-pair-check` deletes anyway, inserting one
notice per `site` and `usecase` found. It warns about TANs with deletion events or without any
submission or report. See `./backup-delete.sh --help` for all options.

## How to run evaluations on the backups
The `evaluation` service runs the [evaluation module](https://github.com/dnpm-dip/cdn-evaluation-module),
which computes statistics on the backups (and exports them decrypted). It is excluded from
`docker compose up` (profile `evaluation`) and run on demand with the mongodb service running:
```
# list the available statistics and their parameters / show all options
docker compose run --rm evaluation list
docker compose run --rm evaluation help
# quarterly submission counts of 2026 for two sites
docker compose run --rm evaluation run submission-counts --site UKT,UKFR --from 2026-01-01 --until 2027-01-01 --param period=quarter
```
Put the backup private key (see above) temporarily into `evaluation/key/private.pem` (folder and
file name can be changed with `EVALUATION_KEY_DIR` and `EVALUATION_KEY_FILENAME` in `.env`).
Its passphrase is prompted for, or taken from `CCDN_BACKUP_KEY_PASSPHRASE` in the host
environment. The results are written to `evaluation/output` (`EVALUATION_OUTPUT_DIR`) as
`<statistic>_<time>.json` plus one CSV per table; with `-e CCDN_EVALUATION_OUTPUT_DIR=` the JSON goes
to stdout instead. For more heap, e.g. with large submissions, set `JAVA_OPTS=-Xmx4g` in the host
environment. The container runs as root, so the result files belong to root.
`export-datenkranz` takes the submitter, GRZ and data node IDs of the sites from the node's own
`config/config.json`; another file can be given as container path in `CCDN_BFARM_MAPPINGS_CONFIG_FILE`.

The results of `export` and `export-datenkranz` contain clinical data: delete them, like the
private key, from the server once they're no longer needed.
