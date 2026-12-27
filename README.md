🍽️ Twiggy Genie — AI-Powered Food Ordering Platform

Tagline: Your Food. Your Voice. Your Genie.

Describe Twiggy Genie as an AI-powered conversational food ordering platform that connects users, AI agents and food commerce operations through Model Context Protocol (MCP).

Include:

Professional project banner.

Technology badges.

GitHub repository link.

Live demo link, only if available.

Table of contents.

Short project introduction.

Main project highlights.

2. Overview and problem statement

Explain:

Traditional food ordering problems.

Why conversational food ordering is useful.

How Twiggy Genie solves the problem.

How users interact naturally with an AI food assistant.

How MCP allows AI assistants to access commerce functionality.

How user preferences and backend validation work together.

3. Complete feature list

Use numbered sections with detailed explanations, similar to the CareerLens reference.

Organize the actual implemented features into categories:

Food Discovery

Restaurant discovery.

Dish search.

Cuisine and city filters.

Rating and price filtering.

Restaurant menu exploration.

Delivery information.

AI Conversational Ordering

Natural-language food search.

Multi-turn conversations.

Context-aware requests.

Smart recommendations.

Dietary preference awareness.

Nutrition information and comparisons, if implemented.

User Management

Registration and login.

User profile management.

Dietary preferences.

Allergy preferences.

Saved delivery address.

Budget preferences.

Cart and Commerce

Persistent cart.

Add, remove and update cart items.

Order preview.

Confirmation before ordering.

Order placement.

Order tracking.

Order cancellation.

MCP Integration

Remote MCP server.

Streamable HTTP transport.

Bearer-token authentication.

Commerce tool integration.

AI assistant interoperability.

Safety and Reliability

Allergy and diet restrictions.

Budget validation.

Prompt injection protection.

User-level data isolation.

Price and availability validation.

Explicit order confirmation.

Voice Chat

English speech-to-text and text-to-speech, only if implemented.

For every feature, provide a short explanation of how it works and its technical implementation.

Do not claim incomplete features as completed.

4. Complete System Architecture

This is the most important section.

Create a large professional architecture diagram using box-style architecture blocks, similar to the reference README.

Show distinct layers:

Client Layer

React

TypeScript

Vite

Tailwind CSS

Genie chat interface

Restaurant discovery

User profile

Cart and order interface

Application Layer

Express API

Authentication routes

Profile routes

Restaurant and dish search

Cart and checkout

Order management

Nutrition and recommendation routes, if implemented

AI Agent Layer

Natural-language understanding

Conversation context

Intent extraction

Tool selection

Multi-turn interaction

Response generation

MCP Integration Layer

MCP server

Streamable HTTP transport

Bearer authentication

Commerce tools

Data Layer

MongoDB Atlas

User profiles

Carts

Orders

Conversations

Official restaurant and dish dataset

External Services

Gemini AI provider actually used

Deployment platforms actually configured

Other external services found in the codebase

Show request and response directions clearly.

5. Additional architecture diagrams

Create detailed diagrams for:

A. High-level system architecture.

B. Genie AI agent execution workflow.

C. MCP server architecture and tool execution.

D. Restaurant and dish discovery flow.

E. Complete food ordering sequence:
User → Genie → AI agent → MCP → Commerce API → MongoDB.

F. Authentication and user profile flow.

G. Cart and checkout workflow.

H. Order lifecycle:
PLACED → ACCEPTED → PREPARING → OUT_FOR_DELIVERY → DELIVERED.

I. Database entity relationship diagram.

J. Deployment architecture.

Use Mermaid where it makes diagrams clearer. Use well-organized ASCII box diagrams for the large layered architecture. Ensure GitHub can render the diagrams.

6. AI Features Deep Dive

Explain the real AI implementation:

User message processing.

Intent detection.

Search tool selection.

Context management.

Tool argument generation.

MCP tool invocation.

Backend response handling.

Final natural-language response.

Multi-turn conversation handling.

Clarification before ambiguous actions.

Explicit confirmation before order placement.

Explain which operations are performed by AI and which are enforced deterministically by backend logic.

7. MCP Tools Deep Dive

Document the eight required commerce tools if implemented:

search_restaurants

get_menu

add_to_cart

view_cart

preview_order

place_order

track_order

cancel_order

For each tool explain:

Purpose.

Input parameters.

Output.

Authentication.

Validation.

Example usage.

Do not invent schemas. Read the actual MCP implementation.

8. Complete Technology Stack

Present a detailed technology stack in the same categorized style as the reference.

Frontend Technologies

Actual framework.

TypeScript.

Styling framework.

UI components.

State management.

API communication.

Backend Technologies

Node.js.

Express.

TypeScript.

Validation libraries.

Authentication libraries.

Database

MongoDB.

Mongoose or actual database driver.

Data models.

Indexes and relationships.

AI and Agent Technologies

Actual Gemini model/provider.

AI SDK.

Agent implementation.

Tool calling.

Conversation management.

MCP Technologies

Official MCP SDK.

Streamable HTTP.

Authentication.

Tool schemas.

Testing and Development

Test framework.

TypeScript.

ESLint.

Formatting.

Git and GitHub.

Deployment and Infrastructure

Actual frontend host.

Actual backend host.

MongoDB Atlas.

Environment configuration.

Use official technology badges and logos where appropriate.

9. Project Structure

Inspect the real repository and create a detailed directory tree.

Explain every important directory and file.

Include:

Frontend.

API.

MCP server.

Shared packages.

Database models.

Dataset.

Tests.

Evaluation runner.

Documentation.

Never invent files or folders.

10. Database Architecture

Explain the actual data models and relationships:

User.

Profile.

Restaurant.

Dish.

Cart.

Cart item.

Order.

Order item.

Conversation.

Confirmation record.

Include important fields, ownership, validation and indexes where present.

11. Security and Guardrails

Document:

Password hashing.

Authentication.

Bearer-token authorization.

User-level data isolation.

Diet restrictions.

Allergy checks.

Budget enforcement.

Prompt injection protection.

Price verification.

Restaurant availability.

Confirmation ID validation.

Confirmation expiry and replay protection.

Clearly explain incomplete safeguards and dataset limitations.

12. Getting Started

Provide complete installation instructions:

Prerequisites.

Clone repository.

Install dependencies.

Configure environment.

Configure MongoDB.

Load official dataset.

Start frontend.

Start Commerce API.

Start MCP server.

Run tests.

Use actual commands from the project.

13. API and MCP Documentation

Include actual endpoint tables and MCP tool tables.

Document request examples and response examples only when supported by the source code.

14. Testing and Evaluation

Explain:

Unit tests.

API integration tests.

MCP integration tests.

Agent multi-turn tests.

Guardrail tests.

Evaluation runner.

Actual verified test results.

Do not fabricate test counts or performance metrics.

15. Deployment

Explain the actual deployment arrangement:

Frontend hosting.

API hosting.

MCP hosting.

MongoDB Atlas.

AI provider configuration.

Production environment variables.

Add a deployment diagram.

16. Troubleshooting

Document common real project issues:

MongoDB connection errors.

API unavailable.

AI provider errors.

MCP connection problems.

Authentication errors.

Dataset loading issues.

Missing environment variables.

Include solutions only when supported by the actual configuration.

17. Roadmap

List incomplete and planned improvements separately from completed features.

18. Credits and License

Add technology acknowledgements and license information only when appropriate.

Visual design requirements

Follow the reference README's detailed documentation style:

Professional project branding.

Large, well-structured sections.

Numbered feature explanations.

Layered architecture diagrams.

Detailed technology descriptions.

Clear folder tree.

Useful tables.

Consistent icons and headings.

Attractive badges.

GitHub-compatible Markdown.

No unnecessary repeated information.

Strict instructions

Inspect the entire existing repository first.

Use the actual implementation as the source of truth.

Do not modify application code.

Do not invent APIs, schemas, features, screenshots, metrics or credentials.

Preserve useful existing documentation.

Do not expose .env values or secrets.

Create original diagrams for Twiggy Genie.

Do not copy CareerLens content.

Modify README.md as the primary deliverable.

Do not create a second repository or project.

Final quality check

Before finishing:

Validate every Mermaid diagram.

Verify all file paths.

Verify setup commands.

Verify technology names and versions.

Check internal links.

Check badges.

Ensure the architecture matches the real implementation.
