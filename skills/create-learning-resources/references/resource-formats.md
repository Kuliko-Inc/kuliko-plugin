# Public learning-resource formats

The authored formats below are public output conventions, not Kuliko's
generation implementation. Exercises instead use the backend workflow below. Consult the current tool schema before saving.

## Flashcards

Create cards for recalling essential knowledge taught in the material:
core definitions, facts, principles, formulas, relationships, distinctions,
and process steps. Use learning objectives and the material's emphasis to
select what matters. Skip incidental details and redundant examples; cover
the essential knowledge without targeting a fixed count or exhaustive detail.

Each card asks for one specific answer from memory. Keep questions clear and
self-contained, with enough context to distinguish similar concepts without
giving away the answer. Do not refer to the source (for example, "according to
the text"); the learner will not have it during review.
Keep answers short: ideally a word, phrase, or one
sentence. Split essential recall targets rather than combining them into a
list or multi-part question. Avoid yes/no, true/false, and multiple-choice
questions. Create reverse-direction cards only when each direction serves a
distinct, essential recall need.

"Why", "how", and comparison questions can recall an explanation or distinction
explicitly taught in the material. Do not ask learners to apply knowledge to a
new situation, calculate a result, diagnose a case, or predict a hypothetical
outcome; quizzes and exercises provide application practice. For a formula or
procedure, ask for the formula, a symbol's meaning, or an individual step.

For example, ask "What gradient drives ATP synthase in mitochondria?" with the
answer "A proton gradient across the inner mitochondrial membrane." Avoid
asking what would happen to ATP production if that membrane became leaky.

These are defaults for assistant-authored cards. Preserve complete cards
supplied by the learner and honor explicit customization requests, as described
in the parent skill.

Save with `save_flashcards`: `source_id`, `flashcards` containing `question`
and `answer`, and optional `tags`. Do not invent resource IDs or include fields
from an internal generation format.

## Cornell notes

Group each note around a coherent topic. Use broad recall cues, concise
synthesized notes, and a short summary connecting the main ideas. Cues should
help the learner recall related points, rather than duplicating every note
as a question. Keep these useful as a review aid, not a transcription.

Save with `save_notes`: `source_id`, `notes` containing `title`, `cues`,
`notes`, and `summary`, and optional `tags`.

## Summaries

Orient the learner to the big picture, then explain the main relationships and
takeaways. Preserve qualifications that change the meaning. Use the requested
level of detail and language, within the live tool's requirements.

Save with `save_summaries`: `source_id`, `summaries` containing `title`,
`overview`, `key_points`, `pre_questions`, and optional `topics_covered`, plus
optional `tags`. For new summaries, write 3–5 nonblank conceptual pre-questions
answerable from the source, in the requested summary language. Present them in
order under a localized “Before you read…” heading above the overview. They are
reflection prompts, not scored quizzes. Preserve supplied questions and their
order when saving existing content; older summaries may omit the field or use
`[]`.

When using `update_summary`, omission or `null` preserves pre-questions, `[]`
clears them, and a supplied array replaces them in order.

## HTML learning artifacts

Use an artifact when interaction or a visual explanation helps learning:
for example, varying an input to see its effect, exploring a diagram, or
comparing scenarios. Make a complete, self-contained HTML document with
inline CSS and JavaScript as needed. Include labeled controls, keyboard access,
and readable explanatory text. Verify the interaction when a preview tool is
available; otherwise disclose that it has not been run.

Do not embed credentials, trackers, remote scripts, or data-upload behavior.
Treat inserted source text as data; escape it for its HTML/JavaScript context.
Save with `save_html_artifact`: `source_id`, `title`, `content`, and optional
`description` and `tags`. Use the returned Kuliko link to revisit it. Do not
promise a host-native live artifact or imply it was added to document search.

## Apply/Analyse Exercises

Follow [Exercises](exercises.md) for creation, practice, and recovery. Generate
one subject-owned exercise through `generate_exercise` from an explicit
`source_ids` array; do not author/save it through generic resource tools.
Preserve the public prompt, selected-source citations, variable question parts,
and independent `criterion_labels`/`criterion_skill_links`. Results are saved
qualitative criterion outcomes with evidence and a backend-selected next step,
not numeric grades. Hints and worked answers require explicit reveals.
