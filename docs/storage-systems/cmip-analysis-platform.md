# CMIP Analysis Platform

The CMIP Analysis Platform gives researchers convenient access to
climate data from the Coupled Model Inter-comparison Project (CMIP) on
CISL’s GLADE disk storage resource. It keeps one shared copy of the data,
readable by all users: when you download a data set that is missing, it
joins the shared copy for everyone after you.

!!! note
    The mirror holds CMIP6 data, and CMIP7 data as users download it, in ESGF's own directory
    layout, under
    ```pre
    /glade/campaign/collections/cmip.mirror/CMIP6/
    /glade/campaign/collections/cmip.mirror/MIP-DRS7/CMIP7/
    ```
    The CMIP6 table below is updated weekly. More than half of the CMIP6 files sit in an
    older layout, with one more directory, named after the variable, below the version
    (`.../v<version>/<variable>/<file>` instead of `.../v<version>/<file>`). They are in the
    CMIP6 catalog, but `cmip-search`, `cmip-download` and intake-esgf do not see
    them, so a search counts them as missing and a download fetches them again.

## CMIP6 data sets on GLADE

<iframe frameborder="1" height="1200" scrolling="yes" src="https://status.cisl.ucar.edu/uss/CMIP_AP/available_cmip6.html" width="640"></iframe></p>

<!-- ### CMIP5 -->

<!-- <p><iframe frameborder="1" height="1200" scrolling="yes" src="https://status.cisl.ucar.edu/uss/CMIP_AP/available_cmip5.html" width="640"></iframe></p> -->

## CMIP7 data sets on GLADE

CMIP7 data is being published on ESGF now, and the mirror's CMIP7 tree grows as users download
it. To see what is on GLADE, open the CMIP7 catalog (see
[Using the data in Python](#using-the-data-in-python)), or search with `cmip-search` as shown
below: its report counts the files already on GLADE.

---
## Downloading additional data sets
If what you need is not already on GLADE, the `cmip-search` and
`cmip-download` tools may be used to download additional data sets, for
CMIP6 or CMIP7. These tools are based on the
[intake-esgf](https://intake-esgf.readthedocs.io/en/latest/) project. The older `esgfsearch` and `esgfdownload` commands
still work as before, for CMIP6 only.

This process assumes you are familiar with the typical CMIP *facets* and associated
nomenclature. If not, please refer to the
[intake-esgf beginners guide](https://intake-esgf.readthedocs.io/en/latest/beginner/) for an
introduction, the [CMIP6 Core Controlled Vocabularies](https://wcrp-cmip.github.io/CMIP6_CVs/)
for CMIP6, and the [CMIP7 guidance](https://wcrp-cmip.github.io/cmip7-guidance/) for CMIP7.

### Searching
The `cmip-search` tool can be used to identify available data sets and
refine matching criteria prior to initiating the download
process. It searches ESGF, counts what is already in our
shared `/glade/campaign/collections/cmip.mirror/` repository, and reports
what a download would add. It never downloads anything.

`cmip-search` takes the CMIP facets as command-line arguments. CMIP6 is the default project; add
`--project CMIP7` for CMIP7.

!!! example "Using `cmip-search`"

    Here we look for a single variable, `tas`, which represents the near-surface air
    temperature, in the `historical` experiment, for two models, at a monthly output frequency.

    === "CMIP6"

        ```bash
        cmip-search \
          --experiment_id historical \
          --source_id CanESM5 CESM2 \
          --frequency mon \
          --variable_id tas
        ```

        ```pre
        cmip-search · CMIP6
          source_id      CanESM5, CESM2
          experiment_id  historical
          variable_id    tas
          frequency      mon
          looks in       /glade/campaign/collections/cmip.mirror
          downloads to   /glade/campaign/collections/cmip.mirror/.tmp/$USER

        76 datasets
          activity_id     CMIP
          institution_id  CCCma, NCAR
          member_id       r10i1p1f1, r10i1p2f1, r11i1p1f1, r11i1p2f1, … (65 values)
          table_id        Amon
          grid_label      gn

        Found        91 files  5.7 GiB  in 76 datasets
        On disk      91 files  5.7 GiB  in the mirror or your staging area
        To download   0 files      0 B
        ```

        Every one of these files is already on GLADE, so there is nothing to download.

    === "CMIP7"

        ```bash
        cmip-search --project CMIP7 \
          --experiment_id historical \
          --source_id ACCESS-ESM1-6 FGOALS-g3-5 \
          --frequency mon \
          --region glb \
          --variable_id tas \
          --variable_branding_suffix tavg-h2m-hxy-u
        ```

        ```pre
        cmip-search · CMIP7
          source_id                 ACCESS-ESM1-6, FGOALS-g3-5
          experiment_id             historical
          variable_id               tas
          frequency                 mon
          region                    glb
          variable_branding_suffix  tavg-h2m-hxy-u
          looks in                  /glade/campaign/collections/cmip.mirror
          downloads to              /glade/campaign/collections/cmip.mirror/.tmp/$USER

        22 datasets
          drs_specs       MIP-DRS7
          activity_id     CMIP
          institution_id  ACCESS-Consortium, CAS
          variant_label   r10i1p1f1, r1i1p1f1, r2i1p1f1, r3i1p1f1, … (12 values)
          grid_label      g115, g100

        Found        192 files   2.2 GiB  in 22 datasets
        On disk         1 file  88.9 MiB  in the mirror or your staging area
        To download  191 files   2.2 GiB

        To download them: cmip-download --project CMIP7 --experiment_id historical --source_id ACCESS-ESM1-6 FGOALS-g3-5 --frequency mon --region glb --variable_id tas --variable_branding_suffix tavg-h2m-hxy-u
        ```

    The output repeats the search criteria and summarizes the matching data sets. The final
    lines show:

    1. The total number and volume of files matching the search criteria,
    2. the subset of these files already on GLADE, and
    3. the amount of data that must be downloaded to complete the request.

    When there is something to download, the last line is the `cmip-download` command that
    fetches it.

By default, `cmip-search` matches every ensemble member (`member_id` in CMIP6, `variant_label`
in CMIP7), which may result in much more data than necessary depending on your use case. When
only a single variant is required, commonly `r1i1p1f1`, select it with `--member_id` or
`--variant_label`.

CMIP7 names some facets differently. `cmip-search --facets CMIP7` lists its search terms, and a
CMIP6 term on a CMIP7 search stops with the term to use instead:

| CMIP6 | CMIP7 |
|:--|:--|
| `--member_id r1i1p1f1` | `--variant_label r1i1p1f1` |
| `--table_id Amon` | `--frequency mon --region glb`, and `--variable_branding_suffix` to pick one version of a variable (`tas` comes as `tavg-h2m-hxy-u`, `tmaxavg-h2m-hxy-u` and `tminavg-h2m-hxy-u`) |
| `--activity_drs` | `--activity_id` |
| `--mip_era` | none: `--project` picks it |

For a complete list of options, run `cmip-search --help`.

### Downloading
When you are satisfied with your search criteria, replace
`cmip-search` with `cmip-download` to begin the download process. It shows the same report and
asks before it downloads (`--force` skips the question). Files already on GLADE are used where
they are, not downloaded again.

New files are placed into a temporary staging directory,
```pre
/glade/campaign/collections/cmip.mirror/.tmp/$USER/
```
where you can use them right away. A system process runs every 6 hours and copies new user
downloads into the shared `/glade/campaign/collections/cmip.mirror/` space, where everyone can
read them. A staged file is removed automatically once it has gone unread for more than 3 days,
or you may delete your downloads yourself once they are in the shared repository.

`cmip-download` supports additional command line arguments that may be useful:

- `--list-paths`: will list the GLADE paths of all the NetCDF files satisfying your query, once
  the download is complete,
- `--download-log`: will output the [download log](https://intake-esgf.readthedocs.io/en/latest/logging/) when complete.
  This option can be useful in identifying the reason for any download failures,
- `-n`: will search and report without downloading, as `cmip-search` does,
- `--json`: will print the report in a machine-readable form, for scripts.

Run `cmip-download --help` to see all supported options.

### Long downloads
Large queries may result in thousands of files and a terabyte (or more) of data, which may take
several hours to completely download. `cmip-download` keeps a record of each of your downloads,
so you can leave one running and pick it up again later:

- `cmip-download --background ...` asks its question, then keeps downloading after you log out.
  It prints where its output goes and how to stop it.
- If you started a download in the foreground, press Ctrl-Z, then type `bg`: it continues in the
  background the same way.
- `cmip-download --status` lists your recent downloads and their state (running, paused,
  interrupted, stopped, partial, or complete), and what your staging area holds.
- `cmip-download --resume` picks up the newest download that did not finish (or `--resume N`,
  run `N` from `--status`). Its search runs again, and only the files still missing download.

??? example "Searching, downloading, and checking a CMIP7 data set (click to expand)"

    **Search:**

    Here we search for one variant of one model's monthly near-surface air temperature:
    ```bash
    cmip-search --project CMIP7 \
      --source_id FGOALS-g3-5 \
      --experiment_id historical \
      --variable_id tas \
      --frequency mon \
      --region glb \
      --variable_branding_suffix tavg-h2m-hxy-u \
      --variant_label r1i1p1f1
    ```
    The search finds a single file of 88.9 MiB, not yet on GLADE:
    ```pre
    1 dataset
      drs_specs       MIP-DRS7
      activity_id     CMIP
      institution_id  CAS
      grid_label      g100

    Found         1 file  88.9 MiB  in 1 dataset
    On disk      0 files       0 B  in the mirror or your staging area
    To download   1 file  88.9 MiB
    ```

    **Download:**

    We then run `cmip-download` with the same arguments, adding `--list-paths`:
    ```pre
    cmip-download --project CMIP7 \
      --source_id FGOALS-g3-5 \
      --experiment_id historical \
      --variable_id tas \
      --frequency mon \
      --region glb \
      --variable_branding_suffix tavg-h2m-hxy-u \
      --variant_label r1i1p1f1 \
      --list-paths

    [...]

    Found         1 file  88.9 MiB  in 1 dataset
    On disk      0 files       0 B  in the mirror or your staging area
    To download   1 file  88.9 MiB
    Download 1 file (88.9 MiB) to /glade/campaign/collections/cmip.mirror/.tmp/$USER? [y/N] y
    Downloaded 1 file · 88.9 MiB in 14 s (6.3 MiB/s)
    The files can be used now from your staging area; ingest moves them into the mirror (next run about
    Sat 00:23).
    /glade/campaign/collections/cmip.mirror/.tmp/$USER/MIP-DRS7/CMIP7/CMIP/CAS/FGOALS-g3-5/historical/r1i1p1f1/glb/mon/tas/tavg-h2m-hxy-u/g100/v20261201/tas_tavg-h2m-hxy-u_mon_glb_g100_FGOALS-g3-5_historical_r1i1p1f1_185001-202112.nc
    ```

    **Check:**

    `cmip-download --status` shows the download and what waits in the staging area:
    ```pre
    Your downloads (newest first)
      #  started  state     project   files      size  search
      1  20:28    complete  CMIP7    1 of 1  88.9 MiB  source_id=FGOALS-g3-5;experiment_id=historical;...

    Your staging area /glade/campaign/collections/cmip.mirror/.tmp/$USER
      waiting for ingest              1 file   88.9 MiB
      in the mirror too               1 file  247.3 KiB  ingested; the staged copy goes after 3 days unused
      next ingest         about Dec 05 00:23
    ```

    As we can see from the `--list-paths` output, the file is in temporary storage and available
    for immediate access. **If we were to rerun the same query the following day, the file would
    be sourced from the shared repository because the system ingestion process will have
    completed.**

## Using the data in Python

The mirror carries two [intake-esm](https://intake-esm.readthedocs.io/) catalogs, one per
project, listing the newest version of each file on GLADE. They are refreshed automatically: the
CMIP6 catalog is checked every Monday and the CMIP7 catalog every morning, and each is rebuilt
when the mirror has changed.

=== "CMIP6"

    ```python
    import intake

    col = intake.open_esm_datastore(
        '/glade/campaign/collections/cmip.mirror/catalog/intake-esm-datastore/catalogs/glade-cmip6.json')
    sub = col.search(source_id='MIROC6', experiment_id='historical', table_id='Amon',
                     variable_id='tas', member_id='r1i1p1f1')
    dsets = sub.to_dataset_dict()
    ```

=== "CMIP7"

    ```python
    import intake

    col = intake.open_esm_datastore(
        '/glade/campaign/collections/cmip.mirror/catalog/intake-esm-datastore/catalogs/glade-cmip7.json')
    sub = col.search(source_id='FGOALS-g3-5', experiment_id='historical', variable_id='tas',
                     frequency='mon', variable_branding_suffix='tavg-h2m-hxy-u')
    dsets = sub.to_dataset_dict()
    ```

To search ESGF itself from Python, use intake-esgf with the mirror first: it reads the files GLADE
already has and downloads only the rest. After you have run `cmip-search` or `cmip-download`
once, your intake-esgf settings (`~/.config/intake-esgf/conf.yaml`) already point at the mirror,
with your staging directory for new downloads. intake-esgf searches CMIP7 by default, so pass
the project explicitly:

```python
from intake_esgf import ESGFCatalog

cat = ESGFCatalog().search(project='CMIP6', source_id='CESM2', experiment_id='historical',
                           table_id='Amon', variable_id='tas', member_id='r1i1p1f1')
dsets = cat.to_dataset_dict()
```

For anything more than a few files, and for data you want shared with other users, download with
`cmip-download`: it opens the files' permissions so the system process can copy them into the
shared repository, and keeps a record you can pick up with `--status` and `--resume`.

Three Jupyter notebooks walk through these steps: a quick start, intake-esgf with the mirror
first, and a first look at CMIP7. Copy them from
```pre
/glade/u/apps/opt/cmipap-configuration/current/docs/notebooks/
```
and run them on the **NPL 2026b** kernel in [JupyterHub](../compute-systems/jupyterhub/index.md).

## Slides

Companion slides, with a backup section on how the platform is run:

<iframe src="https://docs.google.com/presentation/d/1lump3Fu1oIMJr9uMYndDYkEtcKVzEg-NNStCggnG4KI/embed?start=false&loop=false&delayms=3000" frameborder="0" width="1280" height="836" allowfullscreen="true" mozallowfullscreen="true" webkitallowfullscreen="true"></iframe>

[Slides](https://docs.google.com/presentation/d/1lump3Fu1oIMJr9uMYndDYkEtcKVzEg-NNStCggnG4KI)
