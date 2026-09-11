# Knowledge Base Quality & Verification Checklist

This document details the quality assurance standards, cross-link verification rules, fact-checking criteria, and audit results for the entire OSCP+ knowledge base.

---

## Standard Chapter Verification Criteria

Every technical chapter in modules `00` through `12` must meet the following structural and conceptual requirements:

1. **Metadata Header**:
   - `Difficulty`: Stated clearly (Beginner / Intermediate / OSCP-level).
   - `Prerequisites`: Explicitly linked using repository-relative Markdown links.
   - `Estimated Study Time`: Realistic time commitment specified.
   - `OSCP Relevance`: High / Medium with clear contextual explanation.
2. **Pedagogical Structure**:
   - `Learning Objectives`: Actionable bullet points.
   - `1. What Is It?`: Precise conceptual definition.
   - `2. Why Does It Matter?`: Impact on attack-surface analysis and penetration testing.
   - `3. How Does It Work?`: Step-by-step technical process (with diagrams/tables).
   - `4. Technical Deep Dive`: In-depth theory, protocol mechanics, or OS internals.
   - `5. Enumeration Perspective`: Evidence discovery, banners, and tool output interpretation.
   - `6. Attack Perspective`: Exploitation mechanics, attack chains, and payload delivery.
   - `7. Defensive Perspective`: Hardening, detection rules, and mitigation strategies.
   - `8. Real-World Example`: Sourced incident or historical security case.
   - `9. Practical Lab Exercise`: Guided lab procedure with observation questions.
   - `10. Common Mistakes`: Frequent operational errors and troubleshooting tips.
   - `11. Related Concepts`: Internal cross-links to supporting notes.
   - `12. OSCP Relevance`: Explicitly answers:
     - *Why does an OSCP student need this?*
     - *Where does it appear during enumeration?*
     - *How could it become part of an attack path?*
     - *Which later OSCP topic depends on it?*
   - `13. Key Takeaways`: Summary bullet points.
   - `14. Knowledge Check`: Diagnostic self-assessment questions.
   - `Sources`: Authoritative citations (OffSec, NIST, OWASP, Microsoft, IETF/RFC).

---

## Fact-Checking & Flagging Rules

- Any claim in `CS.txt` requiring updated verification is annotated with:
  `> ⚠️ Needs verification`
- Any technical topic requiring additional research beyond the raw notes in `CS.txt` is annotated with:
  `> ⚠️ This topic requires additional research beyond raw source CS.txt.`
  followed by recommended authoritative sources.

---

## Cross-Reference Integrity Rules

- All internal links must use repository-relative paths (e.g., `../01-networking/02-tcp-ip.md`).
- No broken links or unanchored targets.
- All 96 markdown files must resolve cleanly.
