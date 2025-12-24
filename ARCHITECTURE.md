# Embabel Agent Framework Architecture

This document outlines the architecture of the Embabel Agent Framework, a multi-module Maven project designed for building AI agents on the JVM.

## Core Modules and Their Roles

The framework is organized into several key modules, each with a specific responsibility:

- **`embabel-agent-api`**: This is the central module of the framework. It provides the core APIs and abstractions for creating agents, actions, goals, and conditions. It defines the programming model and is the primary dependency for any project using Embabel.

- **`embabel-agent-autoconfigure`**: This module contains the Spring Boot auto-configuration classes. It simplifies the setup and configuration of the Embabel agent platform by automatically configuring the necessary beans and components based on the classpath and application properties.

- **`embabel-agent-starters`**: This is a collection of starter modules that provide a convenient way to add Embabel to a project. The main starter, `embabel-agent-starter`, includes the necessary dependencies to get started with the framework. Other starters, like `embabel-agent-starter-bedrock`, provide support for specific LLM providers.

- **`embabel-agent-dependencies`**: This is a Bill of Materials (BOM) that manages the versions of all Embabel modules and their dependencies. It ensures that all modules use a consistent set of dependencies.

- **`embabel-agent-rag`**: This module provides support for Retrieval-Augmented Generation (RAG), a technique for improving the quality of LLM responses by providing them with relevant information from a knowledge base.

- **`embabel-agent-shell`**: This module provides a command-line interface (CLI) for interacting with agents. It is useful for testing and debugging agents.

- **`embabel-agent-test`**: This module provides utilities for testing agents.

## Data Flow

The data flow in the Embabel Agent Framework can be summarized as follows:

1. **User Input**: A user interacts with the agent, either through a CLI, a web interface, or another application.

2. **Agent Platform**: The user input is received by the `AgentPlatform`, which is the main entry point for the framework. The platform is responsible for managing the lifecycle of agents and orchestrating their execution.

3. **Goal Identification**: The platform identifies the user's goal based on the input. This can be done in several ways, depending on the mode of execution (Focused, Closed, or Open).

4. **Planning**: Once the goal is identified, the platform uses a planning algorithm (by default, Goal-Oriented Action Planning) to create a plan to achieve the goal. The plan is a sequence of actions that the agent will execute.

5. **Action Execution**: The platform executes the actions in the plan one by one. Each action can be a simple code execution, an interaction with a domain model, or a call to an LLM.

6. **Condition Evaluation**: After each action is executed, the platform re-evaluates the conditions to determine if the goal has been achieved.

7. **Response Generation**: Once the goal is achieved, the platform generates a response and sends it back to the user.

This data flow is designed to be flexible and extensible, allowing developers to create sophisticated agents that can adapt to new information and achieve complex goals.
