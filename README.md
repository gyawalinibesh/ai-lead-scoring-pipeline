# \# AI Lead Scoring \& Outreach Pipeline (8-Stage n8n + Local LLM)

# 

# An 8-stage B2B lead acquisition, hygiene, enrichment, and scoring pipeline built in \*\*n8n\*\* using deterministic JavaScript pre-processing and a \*\*local Ollama (`llama3.2`)\*\* OpenAI-compatible endpoint.

# 

# Designed to run locally at \*\*$0 API cost\*\* while remaining drop-in compatible with cloud LLM APIs (`api.openai.com`, etc.) via a single `Config` node.

# 

# \---

# 

# \## Before \& After (Sample Run Output)

# 

# | Company | Domain | Title | Score | Tier | Status | Generated Hook (Truncated) |

# | :--- | :--- | :--- | :---: | :---: | :---: | :--- |

# | \*\*Basecamp\*\* | `basecamp.com` | CEO | 9 | A | `OK` | \*"Hi Test, Basecamp's 20 million users are a testament to..."\* |

# | \*\*Buffer\*\* | `buffer.com` | Head of Marketing | 9 | A | `OK` | \*"Hi Test, I noticed Buffer's website mentions they support a wide range of platforms..."\* |

# 

# \*(Full synthetic output in \[`samples/sample\_cleaned.json`](samples/sample\_cleaned.json) and \[`samples/sample\_cleaned.csv`](samples/sample\_cleaned.csv). All contact emails are fake `example.com` / `example.org` test addresses.)\*

# 

# \---

# 

# \## Architecture (8 Stages)

