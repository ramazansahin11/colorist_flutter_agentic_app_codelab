# 🎨 Colorist Flutter Agentic App Codelab

Welcome to the **Colorist Flutter Agentic App Codelab**! This repository contains the source code for a simple but powerful app that allows users to chat with an AI colorist agent to generate beautiful color palettes based on natural language input.

The app uses the **Gemini model** to interpret inputs and generate palettes, and is built using **Flutter** for the frontend, **Riverpod** for state management, and the **Colorist UI** package for polished user interface components.

---

## 📖 1. Effective Prompting for Color Description

### Understanding System Prompts

#### What are System Prompts?
A **system prompt** is a special type of instruction given to a Large Language Model (LLM) that sets the context, behavior guidelines, and expectations for its responses. Unlike standard user messages, system prompts:

* Establish the LLM's **role and persona**
* Define **specialized knowledge** or capabilities
* Provide strict **formatting instructions**
* Set **constraints** on responses
* Describe how to **handle various scenarios**

> 💡 **Tip:** Think of a system prompt as giving the LLM its "job description" — it tells the model precisely how to behave throughout the entire conversation.

#### Why System Prompts Matter
System prompts are critical for creating consistent, useful LLM interactions because they:

- **Ensure consistency:** Guide the model to provide responses in a predictable format.
- **Improve relevance:** Focus the model on your specific domain (in this case, colors).
- **Establish boundaries:** Define exactly what the model should and shouldn't do.
- **Enhance user experience:** Create a more natural, helpful interaction pattern.
- **Reduce post-processing:** Get responses in formats that are easier to parse or display programmatically.

For the **Colorist app**, we need the LLM to consistently interpret nuanced color descriptions and provide precise RGB values in a specific, parsable format.

---

### 🏗️ Understanding the System Prompt Structure

Let's break down what a well-crafted system prompt does in our app:

1. **Definition of Role:** Establishes the LLM as a "color expert assistant".
2. **Task Explanation:** Defines the primary task as interpreting natural language color descriptions into precise RGB values.
3. **Response Format:** Specifies exactly how RGB values should be formatted for consistency.
4. **Example Exchange:** Provides concrete examples of the expected interaction pattern.
5. **Edge Case Handling:** Instructs the model on how to handle unclear or ambiguous color descriptions.
6. **Constraints and Guidelines:** Sets mathematical boundaries, such as keeping RGB values strictly between `0.0` and `1.0`.

This structured approach ensures that the LLM's responses are not only visually informative but also perfectly formatted for easy programmatic extraction.

### The importance of prompt engineering for specialized tasks

System prompts are both art and science. They're a critical part of LLM integration that can dramatically affect how useful the model is for your specific application. What you've done here is a form of prompt engineering - tailoring instructions to get the model to behave in ways that suit your application's needs.

Effective prompt engineering involves:

1. **Clear role definition:** Establishing what the LLM's purpose is
2. **Explicit instructions:** Detailing exactly how the LLM should respond
3. **Concrete examples:** Showing rather than just telling what good responses look like
4. **Edge case handling:** Instructing the LLM on how to deal with ambiguous scenarios
5. **Formatting specifications:** Ensuring responses are structured in a consistent, usable way

The system prompt you've created transforms the generic capabilities of Gemini into a specialized color interpretation assistant that provides responses formatted specifically for your application's needs. This is a powerful pattern you can apply to many different domains and tasks.

---

## 📎 Resources

* 📄 **Read the complete system prompt:** [`assets/system_prompt.md`](assets/system_prompt.md)
