# LangSmith

- Create account in LangSmith
- Create an API key in LangSmith
- Add the following to env
```
LANGSMITH_API_KEY=
LANGSMITH_TRACING=true
LANGSMITH_PROJECT=
```
- Run the code
- Head to LangSmith, select the project, select tracing from the side pane.
- Each entry for SunnableSequence, with human and AI message, tokens spent, time and other metrics.

Example: [A sample LangSmith runnable](https://smith.langchain.com/o/029c2c6c-9118-487d-a2d3-e0b893d9fcf9/a/hello-world/projects/p/cb9dc16b-dd92-472d-a479-d19d8e5c022b?tab=0&runview=traces&searchModel=%7B%22filter%22%3A%22run_type%3Allm%22%7D&peek=01a2503a-6709-73e5-9e6c-7959a8c71aeb&peeked_trace=01a2503a-6709-73e5-9e6c-7959a8c71aeb&start_time=2026-12-07T11%3A18%3A54.473581Z&peek_project=cb9dc16b-dd92-472d-a479-d19d8e5c022b)