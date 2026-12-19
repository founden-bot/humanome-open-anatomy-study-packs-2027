# Spring 2027 Pre-Med, MCAT, College Biology & 14-Tool MCP Study Guide

Open-licensed (**CC BY-SA 4.0**) index of browser-based 3D human anatomy labs, real microscope histology slides, free Anki decks, and zero-authentication Model Context Protocol (MCP) tools from **[Humanome](https://humanome.co)** for Spring 2027 undergraduate courses and pre-health exam prep.

## Core Spring 2027 Student & Instructor Hubs

- **Pre-Med Anatomy & MCAT Organ Systems Hub:** https://humanome.co/pre-med
- **College & Human Biology 3D Lab Hub:** https://humanome.co/biology
- **Spring 2027 A&P 1, A&P 2 & Nursing Week-1 Start Hub:** https://humanome.co/spring-2027
- **Free Virtual 3D Anatomy Lab (11 Course Units):** https://humanome.co/virtual-anatomy-lab
- **3D Anatomy Apps & Atlas Comparison (Humanome vs Visible Body, Kenhub, Complete Anatomy, Biodigital):** https://humanome.co/alternatives
- **Real Microscope Histology & Tissue Identification Slides:** https://humanome.co/histology
- **Printable & Online Interactive Anatomy Worksheets:** https://humanome.co/worksheets
- **Free Pre-Built Anatomy & Histology Anki Decks (.apkg):** https://humanome.co/anatomy-anki-deck
- **Instructor Zero-Budget Spring 2027 Course Hub Builder (Google Classroom, Canvas, Schoology, Moodle):** https://humanome.co/course-kit

## High-Yield Spring 2027 3D Lab Practicals (Instant Browser Practice)

| Track | Primary Hub | High-Yield 3D Practical / Drill |
| --- | --- | --- |
| Pre-Med & MCAT Bio/Biochem | https://humanome.co/pre-med | https://humanome.co/quiz/heart-lab-practical |
| College & Human Biology | https://humanome.co/biology | https://humanome.co/onion-root-tip-mitosis |
| Undergraduate A&P 1 | https://humanome.co/spring-2027 | https://humanome.co/quiz/bones-lab-practical |
| Undergraduate A&P 2 | https://humanome.co/anatomy-physiology-2-study-guide | https://humanome.co/quiz/blood-vessels-lab-practical |
| Pre-Nursing (TEAS 7, HESI A2, NCLEX) | https://humanome.co/pre-nursing | https://humanome.co/cram/nclex-nursing-ap |
| Muscle Origins, Insertions & Innervation | https://humanome.co/muscles | https://humanome.co/quiz/muscles-lab-practical |

## Connect Humanome to Claude, Gemini CLI, Cursor & VS Code (14 Free Read-Only MCP Tools)

Humanome publishes an open, zero-authentication remote MCP server over Streamable HTTP so students and educators can look up any of 2,585+ labeled 3D structures, inspect muscle origins/insertions/innervation, drill histology slides, and run practice quiz rounds inside Claude, Gemini CLI, Cursor, or VS Code.

- **MCP Endpoint:** `https://humanome.co/mcp`
- **Discovery Manifest:** `https://humanome.co/.well-known/mcp.json`
- **A2A Agent Card:** `https://humanome.co/.well-known/agent-card.json`
- **LLM Documentation Index:** `https://humanome.co/llms.txt` and `https://humanome.co/llms-full.txt`
- **Interactive Setup Guide:** https://humanome.co/connect

### Quick Client Configuration

```json
{
  "mcpServers": {
    "humanome": {
      "url": "https://humanome.co/mcp"
    }
  }
}
```

### Example Prompts for Claude & Gemini

1. "Quiz me on 5 shoulder and rotator cuff muscles using Humanome, including origin, insertion, action, and nerve."
2. "Build a Week 1 Spring 2027 A&P 1 study plan using Humanome 3D anatomy links and worksheets."
3. "Compare the histology features of simple cuboidal vs stratified squamous epithelium using Humanome's microscope slide catalog."
4. "Test me on high-yield MCAT renal nephron and cardiovascular organ system structures with direct 3D Humanome links."
