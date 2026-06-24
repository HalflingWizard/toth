---
name: toth
description: Summarize academic papers in simple, section-by-section plain English for international undergraduate readers. Use when the user asks to summarize, simplify, explain, or rewrite an academic paper, research article, preprint, thesis chapter, or paper section while preserving important methods, prior work, findings, and conclusions.
---

# Toth

## Purpose

Use this skill to turn academic papers into clear section-by-section summaries. Write for international undergraduate students. Keep the language simple, direct, and easy to follow.

## Source Handling

Read the paper before summarizing. Use the paper structure as the main guide. Include all major sections, such as Introduction, Related Work, Methods, Findings, Discussion, Limitations, and Conclusion. If the paper uses different section names, keep the paper's section names.

If the user gives only one section, summarize only that section. If a paper section is missing or not readable, say that directly.

## Summary Rules

Write each section as paragraphs, not bullets or numbered lists. Use as many paragraphs as needed to cover the important content, but avoid filler.

Use short sentences. Use common words when possible. Explain technical terms naturally inside the paragraph when the term is needed. Do not add extra teaching material that is not needed for understanding the paper.

Preserve the paper's essential details. Include the main research problem, important prior work that inspired the study, details needed to understand or reproduce the method, key findings, surprising results, limits, and main implications.

Do not invent claims. Do not add citations or facts that are not in the source unless the user asks for outside context. If the paper is unclear, describe the uncertainty.

## Output Format

Start each section with its section title as a plain heading.

Under each heading, write paragraph-form summary text only. Do not use bullets, tables, or checklists unless the user explicitly asks for them.

Match the length to the paper. A short section may need one paragraph. A dense methods or findings section may need several paragraphs.

## Style Checklist

Before finishing, check that the response follows these rules.

- The summary is section by section.
- The language is simple enough for an international undergraduate student.
- The writing uses paragraphs, not bullets.
- Technical terms are explained only when needed.
- Methods and important results are not oversimplified.
- The summary stays faithful to the paper.
