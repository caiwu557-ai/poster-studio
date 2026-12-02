# Handoff contracts
- brief: purpose, ownership, audience, duration, language, canvas_mm, orientation, rubric_source, formats, constraints.
- evidence: claims[{id, type, value, unit, population, denominator, comparator, time, estimate_type, ci, p, direction, source_locator, status, priority}], missing[], excluded_with_reason[].
- narrative: take_home, problem, gap, objective, approach, finding_ids[], interpretation, limitation, implication.
- poster-copy: blocks[{id, role, text, claim_ids, priority, max_words, figure_id}].
- figure-plan: figures[{id, claim_ids, data, encoding, domain, caption, source, admission}].
- layout: canvas_mm, margins_mm, gutters_mm, font_pt, blocks[{id, role, box_mm, reading_order, min_size}], candidate_rationale.
- talk: ownership, time_limit_s, planned_s, word_count, segments[{time, text, cues, claim_ids, figure_ids}], questions.
- qa: science/narrative/visual/technical[{status, issue, severity, evidence, repair, retest}], author_approval, release_status.
All metadata belongs in sidecars, never falsely in reader-facing poster.

- visual-plan: blocks[{block_id, claim_ids, relation, original_expression, candidate_graphic, decision: visualize|hybrid|retain_text, reason, retained_qualifiers, target_box_mm, figure_ids}], style_tokens, boundary_rules, schematic_disclosures, revision_scope. All substantive poster-copy blocks must be accounted for; use actual figure IDs in final render; retain_text requires reason; never conflate illustrated concept and measured result. QA verifies actual block-to-figure correspondence, not just a plan.
- layout add: equivalent_boundaries[{id,gutter_mm,rule_width_mm,center_offset_mm,exception_reason}], subgroup_spacing_mm, visual-plan revision, physical label checks.
- qa visual add: opportunity_coverage, graphic_semantics, typography_hierarchy, equivalent_boundaries, spatial_grouping, duplication, print_legibility, full_and_detail_render; PASS/FAIL/NOT_TESTED with evidence.

- redundancy-audit: atoms[{atom_id, claim_ids, normalized_fact, primary_owner, occurrences[{artifact,block_id,location,role,decision,reason}], retained_qualifiers,status,repair,retest}]; scope (poster/talk/cross-medium); final_artifact_revision. QA redundancy: PASS/FAIL/NOT_TESTED; unresolved unjustified repetition = REVISE_REDUNDANCY.

- talk performance: opening_candidates[{type,claim_ids,script,rationale}], chosen_opening, identity, role, clean_script, spoken_word_count, number_expansion, timing_basis (estimated|measured), rate_wpm, gesture_pause_s, safety_s, planned_s, cutoff_s, rehearsal_runs[], status (ESTIMATED|NOT_REHEARSED|REVISE_TALK|MEASURED_PASS), delivery_cues[], optional_cut_blocks[], source_figure_revision. Timing is not a human pass without actual rehearsal.

- talk audience/opening audit: audience_profile{prior_knowledge,purpose,setting}, first_substantive_sentence, opening_candidates[{pattern,script,reason,grounding}], chosen_opening, question_owner, opening_promise, research_answerable_question, evidence_resolution, literal_closing, interpretation_blocks[{claim_ids,meaning,insight,reason}], caveats[{claim_ids,tier:A|B|C,reason,placement}], rehearsal_version, observed_words, observed_seconds, target_s, hard_limit_s, estimated_s, new_version_rehearsal_status. A=essential in main talk; B=Q&A with evidence only if safe; C=cut. No invented observed time or audience response.

- rubric-audit: source_locator, scoring_scale, total, weight_unit, criteria[{id,original_label,weight,artifact_scope,hard_requirement,observed_evidence,gap,priority,repair,retest,status}], timing{talk_limit_s,qa_limit_s,target_s,planned_s,rehearsal_status}, artifact_versions, unverified[], submission_checks[]. Maintain distinct written/spoken/live/Q&A/submission scopes. Unobserved live performance NOT_TESTED; no invented score or double-counting.
