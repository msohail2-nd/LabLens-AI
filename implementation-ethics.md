# LabLens AI | Implementation and Ethics Reflection

**Muhammad Sohail · ESTM 60224 · Final project · December 2026**  
*Student-review draft: confirm that the first-person reflections and descriptions of personal decisions accurately represent your experience before submission.*

## Product judgment

I chose laboratory record continuity because the problem is familiar from experimental research. A researcher may know that an experiment was completed but still have difficulty recovering its procedure, conditions, observations or supporting files. The earlier discovery work showed that researchers often invest effort in maintaining multiple recordkeeping systems. It also showed that some laboratories have effective existing methods. This distinction matters: a new AI application is not useful merely because existing tools are fragmented. It has to improve a specific research task without creating unnecessary duplication or undermining systems that already work.

The original concept included an AI-assisted record workspace with structured summaries and broader retrieval. The checkpoint revision focused instead on a smaller and testable experience: retrieving evidence for a prior experiment and exposing missing context. LabLens complements existing LIMS and electronic notebooks rather than replacing them. The central task is to recover information, not to make a scientific decision. This narrower scope allowed the project to demonstrate meaningful user control even without connecting a live AI model.

## Building with AI and human judgment

Replit Agent assisted with the web implementation, deterministic record-search behavior, local TXT/CSV handling, automated tests and project documentation. ChatGPT helped develop prompts, compare the original product concept with peer feedback, plan revisions and prepare the demo explanation. The current interactive demo is not itself generative AI: its matching and conflict flagging use rule-based TypeScript, while the broader AI workspace is illustrative. This distinction is important because using an AI coding assistant does not establish that the product's future AI functionality works.

A concrete scope revision was the response to the suggestion to support user-uploaded research data. Rather than building a general server-side upload and storage workflow, the project implements only small TXT/CSV files processed in browser memory. This makes the intended interaction testable while avoiding unnecessary storage of research records. The restriction sacrifices convenience and file coverage, but it is appropriate for a prototype whose privacy and retrieval capabilities have not been validated. Similarly, the product was directed not to guess the reason for conflicting solvent ratios; the scientific question remains open. These choices are recorded in the [checkpoint feedback response](revision.md#anonymized-feedback-and-response) and [AI-use disclosure](ai-use-disclosure.md).

AI-assisted development made it easier to add functionality and test cases quickly, but it did not remove the need to decide which claims were justified. An attractive static dashboard could be mistaken for a real working system. Even passing automated tests can create excessive confidence if their scope is not understood. The revised documentation therefore identifies static features as illustrative, working features as deterministic and model-powered behavior as planned. The project should be evaluated on what users can actually do, not on how convincing the interface looks.

## Risk 1 — Scientific accuracy and over-reliance

An AI system that combines laboratory records might select the wrong condition, omit a contradictory observation or generate an explanation that is not supported by the original notes. In the fictional NiO-17 example, one note describes a 3:1 solvent ratio and another describes 1:1. There is no recorded explanation for that change. A confident but unsupported interpretation could lead a student to repeat the wrong procedure, report inaccurate information to an advisor or weaken the reproducibility of published work. Labmates and future researchers who rely on those records could also be affected.

The implemented response is evidence visibility and researcher review. The demo shows the original excerpts and conflicting conditions, flags the missing rationale and does not choose a correct ratio. The review acknowledgement leaves the question open instead of silently resolving it. The challenge and risk component tests passed, and the published-site sample walkthrough showed the unresolved review state. These observations support one specific safeguard for the fictional example. They do not prove that all scientific conflicts can be found or that a future AI model will avoid hallucinations. Acknowledgement is also temporary, not a documented scientific approval. More representative synthetic tests and review criteria are needed before extending this behavior.

## Risk 2 — Confidentiality, ownership and privacy

Laboratory notes can contain unpublished discoveries, experimental procedures, collaborators' work or information with intellectual-property implications. A graduate researcher might have access to a file without having permission to send it to an external AI provider. Unauthorized disclosure could affect the researcher, principal investigator, institution or collaborating organization. A product that promises to connect every research source must therefore make permission and data handling central design decisions rather than treating them as features to add later.

The current demo processes supported files in browser memory rather than sending research-record contents to the signup API. It limits file count and size, and public materials use fictional examples. The beta form is separate and persists signup information, not research notes. The local-file component test reported no call to its stubbed fetch function. This is a useful narrow check, but it is not a full security audit; it cannot establish protection from all network channels, extensions, hosting behavior or future changes. I would not use confidential laboratory data with the prototype. A future implementation would need explicit authorization, access controls, retention and deletion policies, secure integration design and clear disclosure of any model-provider data processing.

## Connections to course concepts

**Human oversight and risk-based control.** The October 29, 2026 class discussion with Frederick Qin (Hark) addressed the balance between user approval and autonomous action. Too many confirmations can make a system frustrating, but insufficient oversight can create consequential mistakes. In LabLens, retrieving existing excerpts is a relatively low-risk task, whereas resolving contradictory experimental conditions or recommending a procedure has greater consequences. The review step is therefore placed where interpretation matters. The system supports the researcher rather than authorizing a scientific conclusion.

**Privacy versus personalization.** The same class discussion considered how an assistant becomes more useful as it gains information, while users need genuine control over what is retained and accessed. LabLens has a similar tension: access to more notes and instruments might improve contextual retrieval, but also increases potential exposure of unpublished research. The local-only sample design is a deliberate way to test usefulness while limiting data collection. Trust should depend on observable controls and evaluation, not a broad claim that the system is secure.

Course reference: ESTM 60224, October 29, 2026 guest-speaker lecture, Frederick Qin (Hark); personal weekly notes on privacy, personalization and human oversight.

## Entrepreneurial learning and next steps

The project illustrates why an AI venture should first establish a narrow user problem and evidence of a valuable workflow. The checkpoint's five passing component cases and 13-test suite establish that specific programmed behaviors execute, while the peer review motivated practical changes. They do not establish commercial demand, user time savings, general scientific accuracy or the value of adding a model. Building more features would not answer those uncertainties by itself.

For a future venture or my ESTEEM capstone, I would apply the same distinction between an appealing concept, an executable prototype and evidence of real user value. I would define a measurable task, compare current alternatives, test with representative data and record both failures and successful outcomes. For LabLens, the next priority is to expand the synthetic evidence dataset and verify the local file path in a real browser. A model-powered comparison should follow only if the simpler approach has clear limitations that AI might address. The central lesson is that AI should improve the user's ability to make informed decisions without taking responsibility for decisions the system cannot justify.

**Project evidence:** [Revision report and evaluation](revision.md) · [README](README.md) · [AI-use disclosure](ai-use-disclosure.md)
