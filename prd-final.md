# LabLens AI | Final Product Requirements Document

**Muhammad Sohail · ESTM 60224 · Final project · December 2026**  
**Submitted version:** November 17 prototype revision (no additional development required)  
[Working prototype](https://lab-lens-ai-landing-page.replit.app) · [Repository](https://github.com/msohail2-nd/LabLens-AI)

## 1. Problem and primary user

Graduate researchers in experimental laboratories often record procedures, observations and results in separate notebooks, spreadsheets, instrument exports, presentations and shared folders. When they revisit an experiment, they may need to reconstruct its history from several locations. Earlier customer discovery identified examples of researchers maintaining their own recordkeeping workarounds. Some existing systems already work well, so the opportunity is not to replace every laboratory notebook or LIMS, but to help researchers recover evidence and understand what remains undocumented.

The primary user is a graduate student conducting laboratory research who needs to find earlier experimental conditions, observations or results before continuing a project, preparing an update or writing a paper. The intended benefit is recovering experiment context without manually reconstructing scattered records. The broader academic and industrial laboratory markets remain possible future audiences; this prototype focuses on the individual researcher experience.

## 2. Central user journey

The submitted prototype demonstrates one record-to-evidence task with fictional data:

1. Open the published site, select **Try the research demo**, then **Try sample notes**.
2. Search for `NiO-17` using **Find record**. Alternatively, load up to three small non-confidential TXT/CSV files for the local search flow.
3. Inspect the matching evidence cards, original excerpts, dates and fictional attributions. The sample contains a baseline solvent ratio of 3:1 at 25 °C, a later ratio of 1:1 at 60 °C, and a revision CSV without the reason for the change.
4. Review the unresolved discrepancy under **Needs review**. Select **I reviewed this evidence** to acknowledge it. This action neither selects the correct ratio nor closes the question or modifies the source data.

The user receives a traceable record of what is documented and what remains unknown. The demo does not provide scientific advice.

## 3. Features and implementation status

| Capability | Status in submitted prototype |
|---|---|
| Landing page and navigation | Functional |
| Search of bundled fictional records, evidence excerpts and dates | Functional; deterministic matching in the browser |
| TXT/CSV file selection and local parsing | Functional in tested component flow; limited to three files and 500 KB each |
| Narrow solvent-ratio conflict detection and acknowledgement | Functional, with transient review state |
| Product dashboard and AI summary examples | Illustrative / simulated; not an operational workspace |
| Beta-interest form | Implemented separately through an API; not a research-record storage service |
| Natural-language semantic retrieval and source-cited AI synthesis | Planned; no live model is connected |
| Instrument, LIMS and ELN connectors, persistent research storage, saved review history | Planned; not implemented |

## 4. AI role and value

The proposed AI would receive authorized experimental notes, dates, instrument exports and a researcher's question. Its task would be to retrieve relevant records even when wording differs, extract experimental conditions, summarize changes with source references and explicitly identify unresolved questions. It would operate between the user's search and the evidence result. Researchers would retain control of scientific interpretation, checking source excerpts and accepting, correcting or rejecting any proposed summary.

Rules, keyword search and structured templates are useful alternatives because their behavior is predictable. The current implementation deliberately uses these simpler methods to evaluate the interaction. A future model might add value when notes are inconsistent, synonyms differ or the researcher cannot recall an exact filename. That advantage has not been measured. The deterministic prototype and static AI illustration do not establish model accuracy, reasoning ability or retrieval improvements over a conventional search baseline.

## 5. Implementation overview

The web interface uses React, TypeScript, Vite and Tailwind CSS. Fictional bundled data or selected TXT/CSV text is parsed into records in browser memory. Deterministic search and limited pattern matching produce evidence cards and identify the example discrepancy. A page-level state records review acknowledgement. No model endpoint or research-record database participates in this flow.

`Sample notes / local files → browser parsing → rule-based matching → source cards + review question → researcher acknowledgement`

The beta-interest form is a separate pathway with validation, an Express API and PostgreSQL persistence for signup details. It is not intended for experimental records. The prototype must be used with fictional or non-confidential information. See the [README](README.md) for architecture, access instructions and data-flow details.

## 6. Evidence and product decisions

The [checkpoint evaluation](revision.md#five-executed-evaluation-cases), [feedback response](revision.md#anonymized-feedback-and-response) and [before-and-after comparison](revision.md#same-task-before-and-after) support three decisions:

- **Make the concept executable.** Peer feedback identified a static landing-page/dashboard concept. The revised sample flow retrieves a dated source with an original excerpt and fictional attribution. The Typical 1 test passed. The before/after comparison uses the same user task but different example records, so it is evidence of a functional improvement, not a controlled identical-input benchmark.
- **Expose uncertainty instead of guessing.** The Challenge and Risk cases confirmed that both solvent ratios are displayed, the missing rationale is flagged and the question remains open after acknowledgement. The owner's published-site walkthrough also showed these behaviors for the bundled sample. This supports evidence visibility and review control for one narrow example, not scientific correctness across all experiments.
- **Limit file ingestion.** Peer feedback motivated optional local TXT/CSV input. The Typical 2 component test rendered selected note evidence without calling the stubbed fetch function, while the invalid-input case handled empty TXT, malformed CSV and unsupported PDF. This supports the tested interaction, but is not a full browser/network privacy audit.

The checkpoint records five passing evaluation cases within a suite of 13 passing automated tests across three files. Type checks and the production web build passed. These are engineering checks, not five independent user studies or measurements of time saved. Peer feedback supports refining the workflow; adoption, willingness to pay and general retrieval quality remain unvalidated.

## 7. Limitations and next priorities

The current prototype supports small fictional or non-confidential text/CSV examples. It cannot interpret spectra, PDFs or arbitrary laboratory file formats, perform general scientific reasoning, or connect across real laboratory systems. Conflict detection is limited to specific patterns; review acknowledgement is not a saved approval or audit trail. Browser-local processing reduces exposure in the demonstrated flow but does not establish security or privacy guarantees.

The highest-priority next step is to evaluate source matching and unresolved-question handling on a broader synthetic dataset, using a keyword-search baseline and researcher-reviewed success criteria. Manual real-browser file-selection and network checks would strengthen the evidence. Only after those checks should a model-powered retrieval experiment be considered, with explicit authorization, privacy controls and human verification. The submitted prototype remains unchanged; these are future priorities, not claims of additional work.
