# sdc_pusher

Command-line scripts that copy the posts of an Exponential site with the Sensor extension (citizen reports) to
"Stanza del cittadino" through its API. They were written by Opencontent for one migration and are kept here for
reference. They contain values of that migration, for example a web address and names in Italian: read the scripts and
adapt them before you use them for another site.

## Requirements

- Exponential on PostgreSQL, with the Sensor extensions of Opencontent (`OpenPaSensorRepository`)
- The PHP packages `guzzlehttp/guzzle` and `ramsey/uuid`
- The extension SQLIImport, which reads the CSV files

## Scripts

Run them in the root directory of the Exponential installation, with the siteaccess of the administration.

| Script | What it does |
| --- | --- |
| `push_posts.php` | Sends the posts with their files. Posts listed in `application_id_map.csv` are skipped |
| `generate_pdf.php` | Makes the PDF file of one post; `push_posts.php` calls it |
| `generate_iter_query.php` | Writes the history of the posts to `export_iter.csv` |
| `generate_message_query.php` | Writes comments and answers to `export_messages-open.csv` |
| `get_token.php` | Signs in and shows the access token of the API |

Try it with one post first. Nothing is sent with `--dry-run`:

    php <path>/push_posts.php -s<siteaccess> --baseurl=<address> --username=<name> --password=<password> \
        --office=<id> --id=<post id> --dry-run --verbose

- **Test mode is on by default:** the name, e-mail address and tax number of the author are replaced by made-up ones.
  `--no-dev` sends the real ones.
- `--slack-endpoint=<address>` reports errors to Slack. Give the address on the command line and never save it in a file
  of this repository. Without the option, nothing is reported.
- The scripts keep a table `sdc_payload` in the database of the site. It remembers what was sent. `--clear` empties it.
- The files the scripts write (`pdf/`, `missing-messages.csv`, `export_*.csv`) contain personal data. Git ignores them.
