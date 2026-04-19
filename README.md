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


### Understanding function calling

### What is function calling? 
    
Function calling (sometimes called "tool use") is a capability that allows an LLM to:

1. Recognize when a user request would benefit from invoking a specific function

2. Generate a structured JSON object with the parameters needed for that function

3. Let your application execute the function with those parameters

4. Receive the function's result and incorporate it into its response


Rather than the LLM just describing what to do, function calling empowers the LLM to trigger concrete actions in your application.

Why function calling matters for Flutter apps
Function calling creates a powerful bridge between natural language and application features:

1. **Direct action:** Users can describe what they want in natural language, and the app responds with concrete actions

2. **Structured output:** The LLM produces clean, structured data rather than text that needs parsing

3. **Complex operations:** Enables the LLM to access external data, perform calculations, or modify application state

4. **Better user experience:** Creates seamless integration between conversation and functionality

In your Colorist app, function calling allows users to say "I want a forest green" and have the UI immediately update with that color, without having to parse RGB values from text.

### The function calling process
Let's understand what happens when Gemini uses function calling:
1. **Function selection:** The LLM decides if a function call would be helpful based on the user's request
2. **Parameter generation:** The LLM generates parameter values that fit the function's schema
3. **Function call format:** The LLM sends a structured function call object in its response
4. **Application handling:** Your app would receive this call and execute the relevant function (implemented in the next step)
5. **Response integration:** In multi-turn conversations, the LLM expects the function's result to be returned

### Technical details: How Gemini decides when to use functions
Gemini makes intelligent decisions about when to use functions based on:

1. **User intent:** Whether the user's request would be best served by a function
2. **Function relevance:** How well the available functions match the task
3. **Parameter availability:** Whether it can confidently determine parameter values
4. **System instructions**: Guidance from your system prompt about function usage

By providing clear function declarations and system instructions, you've set up Gemini to recognize color description requests as opportunities to call the set_color function.


### Understanding the function calling pipeline

Before diving into implementation, let's understand the complete function calling pipeline:

#### The end-to-end flow
1. **User input:** User describes a color in natural language (e.g., "forest green")
2. **LLM processing:** Gemini analyzes the description and decides to call the set_color function
3. **Function call generation:** Gemini creates a structured JSON with parameters (red, green, blue values)
4. **Function call reception:** Your app receives this structured data from Gemini
5. **Function execution:** Your app executes the function with the provided parameters
6. **State update:** The function updates your app's state (changing the displayed color)
7. **Response generation:** Your function returns results back to the LLM
8. **Response incorporation:** The LLM incorporates these results into its final response
9. **UI update:** Your UI reacts to the state change, displaying the new color

The complete communication cycle is essential for proper LLM integration. When an LLM makes a function call, it doesn't simply send the request and move on. Instead, it waits for your application to execute the function and return results. The LLM then uses these results to formulate its final response, creating a natural conversation flow that acknowledges the actions taken.


---

## 📎 Resources

* 📄 **Read the complete system prompt:** [`assets/system_prompt.md`](assets/system_prompt.md)
