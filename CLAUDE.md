# CLAUDE.md

## Project Overview

AgentsVille Trip Planner is a multi-agent travel assistant system that demonstrates advanced LLM reasoning techniques for intelligent trip planning. It uses role-based prompting, chain-of-thought (CoT) reasoning, ReAct (Reasoning + Acting) prompting, and feedback loops to plan personalized vacations to a fictional city called AgentsVille.

The system plans trips for June 10-15, 2025 using mocked weather and activity APIs.

## Technology Stack

- **Language:** Python 3
- **LLM Provider:** OpenAI API (GPT-4.1 family via `openai` SDK)
- **Data Validation:** Pydantic v2
- **Data Handling:** pandas
- **Math Evaluation:** numexpr
- **JSON Repair:** json-repair
- **Environment:** Jupyter Notebook (ipykernel)
- **Config:** python-dotenv

## Repository Structure

```
.
├── project_starter.ipynb   # Main notebook - complete workflow with all agents, tools, and evals
├── project_lib.py          # Core library - ChatAgent base class, mocked APIs, data constants, utilities
├── requirements.txt        # Python dependencies
├── .env.example            # Environment variable template (OPENAI_API_KEY)
├── README.md               # Project documentation
└── LICENSE                 # License file
```

## Setup and Running

```bash
pip install -r requirements.txt
```

Set `OPENAI_API_KEY` in a `.env` file or as an environment variable. The notebook supports both the OpenAI API endpoint (`https://api.openai.com/v1`) and a Vocareum endpoint (`https://openai.vocareum.com/v1`).

Run all cells in `project_starter.ipynb` sequentially. The default model is `gpt-4.1-mini`.

## Agent Architecture

### Multi-Agent Workflow

The system uses a two-agent pipeline with an evaluation layer between them:

```
VacationInfo  -->  ItineraryAgent (CoT)  -->  Evaluation Suite (6 evals)
                                                      |
                                                      v
                   ItineraryRevisionAgent (ReAct)  <-- Failures + Traveler Feedback
                                                      |
                                                      v
                                              Final Evaluation (7 evals)  -->  TravelPlan
```

**Phase 1 - Data Collection:** Mocked APIs provide weather forecasts and activity calendars for the trip dates.

**Phase 2 - Initial Planning:** The `ItineraryAgent` generates a day-by-day itinerary using chain-of-thought reasoning in a single LLM call.

**Phase 3 - Evaluation:** Six evaluation functions check the initial plan for correctness (dates, costs, budget, activity existence, interest matching, weather compatibility).

**Phase 4 - Iterative Revision:** The `ItineraryRevisionAgent` runs a ReAct loop (up to 10-15 steps), using tools to fix evaluation failures and incorporate traveler feedback.

**Phase 5 - Final Verification:** All seven evaluations (including feedback incorporation) must pass before the plan is accepted.

### Agent 1: ItineraryAgent (Chain-of-Thought)

**Defined in:** `project_starter.ipynb` cell 14

**Base class:** `ChatAgent` (from `project_lib.py`)

**Reasoning technique:** Chain-of-Thought (CoT) - the agent reasons step-by-step in a single LLM call to produce a complete itinerary.

**System prompt structure:**
- **Role:** Expert travel planning agent specializing in personalized itineraries
- **Task:** Generate a day-by-day itinerary following 6 explicit requirements (weather awareness, interest matching, budget compliance, minimum 1 activity/day, logical daily flow, clear recommendation reasons)
- **CoT process:** Analyze weather -> match activities to interests -> calculate costs -> select balanced activities
- **Output format:** Two sections - `ANALYSIS` (step-by-step reasoning) followed by `FINAL OUTPUT` (JSON conforming to `TravelPlan` schema)
- **Context:** Embedded weather data and activity data as JSON (injected via f-string from pandas DataFrames)

**Key method:**
- `get_itinerary(vacation_info: VacationInfo, model?) -> TravelPlan` - sends vacation info as a user message, parses the JSON response into a validated `TravelPlan` Pydantic model.

**Input:** `VacationInfo` (travelers with interests, destination, dates, budget)

**Output:** `TravelPlan` (city, dates, total cost, list of `ItineraryDay` objects)

### Agent 2: ItineraryRevisionAgent (ReAct)

**Defined in:** `project_starter.ipynb` cell 34

**Base class:** `ChatAgent` (from `project_lib.py`)

**Reasoning technique:** ReAct (Reasoning + Acting) - the agent follows a THOUGHT -> ACTION -> OBSERVATION cycle, calling one tool per turn until the plan passes all evaluations.

**System prompt structure:**
- **Role:** Expert itinerary revision agent
- **Task:** 5-step iterative process: (1) run evals, (2) analyze traveler feedback, (3) refine using tools, (4) verify all criteria pass, (5) return final answer
- **Output format:** `THOUGHT:` (reasoning) followed by `ACTION:` (single JSON tool call: `{"tool_name": "<name>", "arguments": {...}}`)
- **Context:** Vacation info schema, TravelPlan schema, traveler feedback, and tool descriptions

**Key methods:**
- `run_react_cycle(original_travel_plan, max_steps=10, model?, client?) -> TravelPlan` - orchestrates the full ReAct loop. Parses tool calls from LLM output using `json-repair`, executes them, and returns OBSERVATION messages. Terminates when `final_answer_tool` is called.
- `get_observation_string(tool_call_obj) -> str` - dispatches a parsed tool call to the correct Python function and formats the result as an observation string.

**Traveler feedback incorporated:** `"I want to have at least two activities per day."`

**ReAct cycle flow:**
1. LLM generates `THOUGHT:` and `ACTION:` with a tool call
2. Python parses the JSON tool call (with json-repair for malformed JSON)
3. Tool is executed, result returned as `OBSERVATION:` user message
4. Cycle repeats until `final_answer_tool` is called or `max_steps` reached

### Base Class: ChatAgent

**Defined in:** `project_lib.py` lines 33-132

Manages conversation history and wraps OpenAI API calls. Both agents inherit from this class.

**Key methods:**
- `add_message(role, content)` - appends to message history, prints formatted output
- `reset()` - clears history, re-adds system prompt
- `get_response(add_to_messages?, model?, client?) -> str` - calls OpenAI chat completion
- `chat(user_message, ...) -> str` - convenience method combining add_message + get_response

## Tools (Available to ItineraryRevisionAgent)

All four tools are defined in `project_starter.ipynb` cells 25-30 and collected in `ALL_TOOLS`:

| Tool | Purpose | Arguments | Returns |
|------|---------|-----------|---------|
| `calculator_tool` | Accurate math evaluation (avoids LLM arithmetic errors) | `input_expression: str` | `float` |
| `get_activities_by_date_tool` | Query available activities for a date/city | `date: str, city: str` | `List[dict]` |
| `run_evals_tool` | Run all 7 evaluation functions on a travel plan | `travel_plan: TravelPlan` | `dict` with `success` and `failures` |
| `final_answer_tool` | Signal completion and return final plan | `final_output: TravelPlan` | `TravelPlan` |

## Evaluation System

Seven evaluation functions verify itinerary quality. Defined in `project_starter.ipynb` cells 17-33:

| Eval Function | What It Checks | Method |
|---------------|----------------|--------|
| `eval_start_end_dates_match` | Arrival/departure dates match itinerary start/end dates | Programmatic comparison |
| `eval_total_cost_is_accurate` | Stated total cost equals sum of activity prices | Programmatic sum |
| `eval_total_cost_is_within_budget` | Total cost <= budget | Programmatic comparison |
| `eval_itinerary_events_match_actual_events` | All activities exist in `ACTIVITY_CALENDAR` (no hallucinations) | Lookup by activity_id |
| `eval_itinerary_satisfies_interests` | Each traveler has at least one activity matching their interests | Interest set intersection |
| `eval_activities_and_weather_are_compatible` | No outdoor-only activities during rain/thunderstorm | LLM-based (GPT-4.1-nano) |
| `eval_traveler_feedback_is_incorporated` | Feedback requirement met (2+ activities/day) | LLM-based (GPT-4.1) |

Evaluations raise `AgentError` on failure. The `get_eval_results()` helper collects all failures into an `EvaluationResults` object.

## Data Models (Pydantic)

All defined in `project_starter.ipynb` cells 8 and 13:

- **`VacationInfo`** - travelers (name, age, interests), destination, arrival/departure dates, budget
- **`Traveler`** - name, age, list of `Interest` enum values
- **`TravelPlan`** - city, start/end dates, total cost, list of `ItineraryDay`
- **`ItineraryDay`** - date, weather, list of `ActivityRecommendation`
- **`ActivityRecommendation`** - activity details + reasons for recommendation
- **`Activity`** - activity_id, name, start/end times, location, description, price, related interests
- **`Weather`** - temperature, unit, condition
- **`Interest`** (enum, 16 values) - art, cooking, comedy, dancing, fitness, gardening, hiking, movies, music, photography, reading, sports, technology, theatre, tennis, writing

## Mocked APIs

Defined in `project_lib.py`. All data is for AgentsVille, June 10-15, 2025.

- **`call_weather_api_mocked(date, city)`** - returns weather forecast dict for a given date
- **`call_activities_api_mocked(date?, city?, activity_ids?)`** - returns filtered activity list (22 total activities across 6 days)
- **`call_activity_by_id_api_mocked(activity_id)`** - returns a single activity by ID
- **`WEATHER_FORECAST`** - 6-day forecast (clear, partly cloudy, thunderstorm, rainy, rainy, sunny)
- **`ACTIVITY_CALENDAR`** - 22 activities with prices ranging from 15-25 currency units
- **`INCLIMATE_WEATHER_CONDITIONS`** - `["thunderstorm", "rainy"]`

## Utility Functions

Defined in `project_lib.py`:

- **`print_in_box(text, title, cols, tab_level)`** - formatted console output with box-drawing characters
- **`do_chat_completion(messages, model, client, **kwargs)`** - OpenAI API wrapper supporting both regular and structured (JSON schema) responses
- **`narrate_my_trip(vacation_info, itinerary, client, model, filename)`** - generates a narrative summary via LLM and optional text-to-speech audio (gpt-4o-mini-tts)

## Key Implementation Notes

- The `ItineraryAgent` system prompt embeds weather and activity data directly via f-strings from pandas DataFrames at prompt construction time
- The `ItineraryRevisionAgent` system prompt embeds Pydantic JSON schemas, tool descriptions, and traveler feedback via f-strings
- JSON parsing from LLM output uses `json-repair` library to handle malformed responses
- The weather/activity compatibility evaluation uses a separate LLM call (GPT-4.1-nano) with its own system prompt including examples
- The feedback evaluation uses a more powerful model (GPT-4.1) for nuanced assessment
- OpenAI's `client.beta.chat.completions.parse()` is used when `response_format` is specified for structured output
