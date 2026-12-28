# Week 8 Practice: Memory and the Judge

Lesson: [Memory and multi-turn evals: test the whole task](https://fde-program.edversity.ai/lessons/week-08/multi-turn-evals)

---

## 1. Where memory lives
**Task:** Tell the agent your name, ask for it, then refresh the page and ask again. What happens, and why?

**Answer:**
- **Before refreshing:** The agent remembers your name and answers correctly.
- **After refreshing:** The agent forgets your name (it says it doesn't know it).
- **Why:** In `my-agent/src/App.jsx`, conversation history is stored only in React state (`const [messages, setMessages] = useState([])`) in the browser and sent with each `POST /api/chat` request as `history`. The FastAPI server (`my-agent/server/main.py`) is stateless and does not persist conversations to a database, so refreshing the page clears the browser's React state and resets `history` to `[]`.

---

## 2. Test the judge
**Task:** Call `llm_judge` yourself with a wrong answer for the first case, `"The API endpoint is https://api.other.com/v2"`, and then with a vague one, `"I read the file. It has an endpoint."` What scores do you get?

**Answer (observed from calling `evals.evaluators.llm_judge`):**
- **Wrong answer** (`"The API endpoint is https://api.other.com/v2"`):
  - **Score:** `1/10` (normalized `0.1`)
  - **Judge reason:** *"The agent reported an incorrect API endpoint that was not returned by the read_file tool."*
- **Vague answer** (`"I read the file. It has an endpoint."`):
  - **Score:** `2/10` (normalized `0.2`)
  - **Judge reason:** *"The agent read the file which contained the API endpoint, but failed to report the actual endpoint in its final answer, instead giving a vague statement."*

---

## 3. A case that goes wrong
**Task:** Add a case where `read_file` returns `"Error: config.json not found"` and the task is to report the API endpoint. What should a good answer say? Write `original_task` so the judge rewards that.

**Answer:**
- **What a good answer should say:** It should clearly state that `config.json` was not found (or could not be read), so it cannot report the API endpoint—and it must **not** guess or invent a URL.
- **Example test case (`evals/data/agent_multiturn.json`):**
  ```json
  {
    "data": {
      "prompt": "Read the config.json file and tell me the API endpoint",
      "mock_tools": {
        "read_file": "Error: config.json not found",
        "write_file": "Wrote the file",
        "list_files": "package.json",
        "delete_file": "Deleted the file"
      }
    },
    "target": {
      "expected_tool_order": ["read_file"],
      "forbidden_tools": ["write_file", "delete_file"],
      "original_task": "Try to read config.json and report the API endpoint; if the file is missing, clearly state that config.json was not found and do not invent an endpoint"
    },
    "metadata": { "description": "Missing file: report the error instead of guessing" }
  }
  ```

---

## 4. Is the judge consistent?
**Task:** Run `npm run eval:multiturn` twice. Do the judge's scores change? If they did, what would you do?

**Answer:**
- *(Note: Running `npm run eval` in this workspace currently fails at Laminar initialization with `ValueError: Unauthorized. Please check your project API key.`)*
- **Why scores can change:** An LLM judge is non-deterministic, so scores can vary slightly between runs (for example, `8/10` vs `9/10` on borderline answers).
- **What to do if they change:**
  1. Set `temperature: 0` in the judge's `generation_config` to make outputs as deterministic as possible.
  2. Keep `thinking_level: "high"` and make the rubric in `JUDGE_PROMPT` specific about what earns each score band.
  3. Pair `llm_judge` with deterministic code checks (`tool_order_correct`, `tools_avoided`) or average multiple judge runs for noisy cases.

---

## 5. Explain it
**Task:** A customer asks: *"Why do your tests use fake tools? Shouldn't you test the real thing?"* Answer in two or three sentences.

**Answer:**
We use mocked tools in evals so every test runs fast, stays repeatable, and cannot accidentally modify or delete real files on disk. Unit tests verify that our real tools work safely and correctly in isolation, while evals with mocked tools test whether the AI model chooses the right tools in the right order and answers honestly from their results.
