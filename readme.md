# LangChain Python Practice  

Welcome to my journey of exploring the fascinating world of **LangChain**, **LLMs**, **OpenAI**, and **GCP Account**! This README is a snapshot of the fun, technical experiments I conducted and the things I learned along the way.  

## What I Learned  

### 1. **Setting Up a GCP Account**  
Getting started with Google Cloud Platform (GCP) was an exciting experience since I got 300$ free credits. From creating projects to managing APIs, I learned how to integrate cloud services seamlessly into my workflows.  

### 2. **LangSmith and LangChain**  
LangSmith and LangChain opened up a whole new dimension of building applications powered by **Large Language Models (LLMs)**. I explored how to chain prompts, manage memory, and create dynamic workflows.  

### 3. **OpenAI Integration**  
Integrating OpenAI's API was a not a breeze because of budget issues, but I would love to experiment with openai's GPT models to generate text, summarize content, and even write code!  

---

## Things I Implemented  
### Example 1: Using LangChain to Summarize Text with Google Gemini  
```bash  
from google.ai.generativelanguage_v1beta.types import Tool as GenAITool

resp = llm.invoke(
    "When is the next total solar eclipse in India?",
    tools=[GenAITool(google_search={})],
)

print(resp.content)
```  

**Output:**  
```
The next total solar eclipse in India will occur on March 20, 2034. However, India will experience a partial solar eclipse on August 2, 2027.
```  

---

### Example 2: Querying Google Gemini Models  
```bash  
from google.ai.generativelanguage_v1beta.types import Tool as GenAITool

resp = llm.invoke(
    "how can i write a fibonacci sequence with loop range 5, use python",
    tools=[GenAITool(code_execution={})],
)

for c in resp.content:
    if isinstance(c, dict):
        if c["type"] == "code_execution_result":
            print(f"Code execution result: {c['code_execution_result']}")
        elif c["type"] == "executable_code":
            print(f"Executable code: {c['executable_code']}")
    else:
        print(c)
```  

**Output:**  
```python  
Okay, I can help you with that. Here's how you can write a Fibonacci sequence with a loop that iterates 5 times in Python. I'll provide the code and explain it.
```python
def fibonacci_loop(n):
  """
  Generates a Fibonacci sequence up to n terms using a loop.

  Args:
    n: The number of Fibonacci numbers to generate.

  Returns:
    A list containing the Fibonacci sequence.
  """
  if n <= 0:
    return []
  elif n == 1:
    return [0]
  else:
    list_fib = [0, 1]
    while len(list_fib) < n:
      next_fib = list_fib[-1] + list_fib[-2]
      list_fib.append(next_fib)
    return list_fib

# Example usage:
num_terms = 5
fibonacci_sequence = fibonacci_loop(num_terms)
print(fibonacci_sequence)
```


**Explanation:**

1.  **`fibonacci_loop(n)` function:**
    *   Takes an integer `n` as input, representing the desired number of Fibonacci terms.
    *   Handles edge cases:
        *   If `n` is 0 or negative, it returns an empty list.
        *   If `n` is 1, it returns a list containing only 0.
    *   Initializes a list `list_fib` with the first two Fibonacci numbers, 0 and 1.
    *   Uses a `while` loop to generate the remaining terms. The loop continues as long as the length of `list_fib` is less than `n`.
    *   Inside the loop:
        *   Calculates the next Fibonacci number (`next_fib`) by adding the last two numbers in `list_fib`.
        *   Appends `next_fib` to `list_fib`.
    *   Returns the `list_fib` containing the Fibonacci sequence.

2.  **Example Usage:**
    *   Sets `num_terms` to 5, indicating that you want the first 5 Fibonacci numbers.
    *   Calls the `fibonacci_loop()` function with `num_terms` to generate the sequence.
    *   Prints the resulting Fibonacci sequence.

```


## Why This Was Fun  

- **Creativity Unleashed:** Building workflows with LangChain felt like solving puzzles with infinite possibilities.  
- **Cloud Power:** GCP made getting started fun and exciting effortless.  
- **LLM Magic:** Watching GPT models generate meaningful outputs was nothing short of magical.  

---

## What's Next?  

I plan to dive deeper into LangChain's advanced features, explore more OpenAI models, and leverage GCP for larger-scale applications. Stay tuned for updates!  

---  
Feel free to clone this repository and explore the code snippets yourself. Happy coding!  
