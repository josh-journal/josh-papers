# JOSH papers

Papers for the [Journal of Open Source Hardware](https://josh-journal.online)
(JOSH), an independent initiative for peer-reviewed open-source hardware used
in research. JOSH is not affiliated with Open Journals.

JOSH is a **journal in formation**. During the pilot this repository only
holds **draft PDFs** generated for submissions under review in
[josh-reviews](https://github.com/josh-journal/josh-reviews). Drafts are
stored in branches named `josh-pilot-<issue number>`; they are proofs for
review, not published articles, and have no article DOI.

## Generating a draft (editors)

1. Open **Actions > Draft paper > Run workflow**.
2. Enter the submission's repository URL, the branch and path of `paper.md` if
   they are not the defaults, and the review issue number.
3. The workflow compiles the paper with the JOSH profile of
   [Inara](https://github.com/josh-journal/inara), stores the PDF in the branch
   `josh-pilot-<issue>` and, if the `BOT_TOKEN` secret is configured, posts the
   links in the review issue. The links are also shown in the run summary.

The JOSH Inara image is configured with the repository variables
`INARA_IMAGE` and `INARA_JOURNAL`. Until it exists, the workflow refuses to
publish drafts; the **upstream compatibility test** option compiles with the
upstream JOSS profile only as a private run artifact, which must not be shared
because it carries JOSS branding.

## Planned

Publication workflows (acceptance, JATS and Crossref metadata, a public papers
site) will be added once JOSH has decided its publishing and identifier
arrangements. See the
[deployment plan](https://josh-journal.github.io/josh/deployment_plan.html).

## Licence and attribution

Papers are shared under [CC BY 4.0](LICENSE) unless stated otherwise in the
paper. The draft workflow is inspired by the workflows of
[openjournals/joss-papers](https://github.com/openjournals/joss-papers).
