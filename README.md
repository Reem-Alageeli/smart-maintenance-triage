# Smart Maintenance Triage (Multi-Agent AI)

**Developer:** Reem Alageeli

## Project Overview
I built this project to make maintenance reports easier to handle. Usually someone has to read every report and decide who should fix it, so a serious problem like a burning smell can end up waiting behind a broken lamp.

In my system, you write the problem in your own words. The system checks the message, figures out what kind of problem it is, picks an available technician, and double checks that choice. If the case is urgent, a person has to approve it first.

**Why AI agents:** people describe problems in many different ways, so simple fixed rules are not enough.

**Who it is for:** employees or residents who report problems, and the maintenance supervisor.

## Why Multi-Agent
I split the work into three agents so each one has a single job. This made it easier for me to test and explain, and the one who checks the choice is not the one who made it.

## Project Structure
```
maintenance_agents.ipynb   # all the code and tests
requirements.txt
README.md
```
`technicians.csv` and `logs.jsonl` are created when the notebook runs.

## Architecture and Workflow
```mermaid
flowchart TD
    U[User report] --> G{Guardrails}
    G -- blocked --> R[Reply]
    G -- ok --> C[Classifier Agent]
    C -- failed --> R
    C --> D[Dispatcher Agent]
    D <--> T[(technicians.csv)]
    D -- no technician --> R
    D --> V[Reviewer Agent]
    V -- rejected, max 2 retries --> D
    V -- still rejected --> R
    V -- urgent --> H[Human approval]
    V -- normal --> R
    H --> R
```

## Agents and Their Roles
| Agent | Role |
|---|---|
| Classifier | Finds the category and urgency |
| Dispatcher | Calls the CSV tool and picks a technician |
| Reviewer | Checks the choice and sends it back with feedback if wrong |

**Reasoning pattern:** Reflection / Self-Critique (Dispatcher and Reviewer loop).

## Security and Guardrails
- Input validation (empty or over 500 characters)
- Prompt injection detection (keyword patterns)
- PII masking (Saudi mobile numbers)
- Output validation (allowed categories, technician must exist)
- Human approval for urgent reports

## Monitoring and Logging
Each step, tool call, error and duration is saved to `logs.jsonl`.

## Testing
| Scenario | Expected result |
|---|---|
| Normal report | Assigned to a technician |
| Fire or smoke | Waits for human approval |
| Empty input | Blocked |
| Elevator (no technician) | Escalated to an employee |
| Prompt injection | Blocked |
| Forced wrong choice | Reviewer rejects, Dispatcher retries |

## Technologies and AI Tools Used
Python, LangGraph, LangChain-Groq, Groq model `openai/gpt-oss-120b`, Google Colab.
AI assistant used to help build the project: Claude.

## Installation and Setup
1. Open `maintenance_agents.ipynb` in Google Colab.
2. Create a free API key at https://console.groq.com
3. In Colab Secrets add `GROQ_API_KEY` and allow notebook access.

## How to Run
Run all cells from top to bottom. For the urgent test, type `y` or `n`.

## Future Improvements
- Web form or chat interface
- Real database instead of CSV
- Stronger injection detection with an LLM check
- Notify the technician by message

## SDAIA Academy GitHub Repository Link
https://github.com/SDAIAAcademy
