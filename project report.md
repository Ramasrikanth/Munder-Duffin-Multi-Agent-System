Multi-Agent System: Munder Difflin Technical Documentation

This document provides a comprehensive overview of the multi-agent system designed for the Munder Difflin paper supply company. Built using the pydantic-ai framework, the system is engineered to automate and streamline customer request handling, from initial inquiry to final invoice generation. The architecture is centered around a clear separation of concerns, with specialized agents performing distinct tasks in a coordinated workflow.

System Components
The system is composed of two primary elements: a suite of robust data-handling Tools and a team of specialized Agents that use these tools to execute their functions.

Tools
The following functions are available to the agents, providing the necessary capabilities to interact with the database and perform core business logic:

create_transaction: Records a new sales or stock order transaction in the database, capturing the item name, quantity, price, and date.

get_all_inventory: Retrieves a complete snapshot of all available stock for every item as of a specified date.

get_stock_level: Checks the current inventory level for a single, specific item.

get_supplier_delivery_date: Estimates the delivery date for a new stock order based on the order quantity, with lead times increasing for larger orders.

get_cash_balance: Calculates the company's net cash balance by summing all sales and subtracting all stock purchase costs.

generate_financial_report: Creates a detailed financial summary, including cash balance, total inventory value, a breakdown of all inventory items, and a list of the top 5 best-selling products.

search_quote_history: Searches past customer requests and quote explanations to find historical pricing and details for similar orders.

Agents
The system employs a team of agents, each with a specialized role, coordinated by a central orchestrator.

Orchestration Agent
The Orchestration Agent acts as the central controller for the entire workflow. Its sole responsibility is to receive an incoming customer request and classify it as either an INQUIRY (a request for information) or an ORDER (an intent to purchase). This classification dictates which sub-workflow is triggered.

Inventor Agent
The Inventor Agent is responsible for all inventory-related tasks.

For an INQUIRY, it checks stock levels and provides availability information.

For an ORDER, it verifies if there is sufficient stock. If not, it automatically places a restocking order using create_transaction and calculates the new expected delivery date.

Tools Used:

get_all_inventory

get_stock_level

get_supplier_delivery_date

create_transaction

Quoting Agent
The Quoting Agent is responsible for generating competitive price quotes. It analyzes the customer's request, considers the current inventory status (as provided by the Inventor Agent), and consults historical data to formulate a strategic price, potentially applying discounts for large orders.

Tools Used:

search_quote_history

generate_financial_report

Sales Finalization Agent
This agent handles the final step of the sales process. It assumes the customer has accepted the quote and proceeds to record the official sales transaction in the database. It also confirms the final delivery date for the customer.

Tools Used:

create_transaction

get_supplier_delivery_date

Invoice Agent
The final agent in the chain, the Invoice Agent, generates a complete, professionally formatted invoice in plain text. It compiles all relevant information from the preceding agents—including item details, pricing, discounts, and delivery date—and presents it in a clear, structured format.

Workflow Overview
The system's workflow is determined by the initial classification from the Orchestration Agent.

A customer request is received by the Orchestration Agent, which classifies it as an INQUIRY or an ORDER.

If it's an INQUIRY:

The request is routed to the Inventor Agent, which retrieves stock and availability information and directly responds to the user.

If it's an ORDER:

The Inventor Agent checks stock. If an item is out of stock, it is reordered, and the workflow may terminate if delivery times are not feasible.

If the order can proceed, the Quoting Agent generates a price quote.

The Sales Finalization Agent records the sale.

Finally, the Invoice Agent generates and presents the final invoice to the customer.

Technology Stack
Framework: The system is built in Python, using pydantic-ai for agent creation and orchestration.

Data Handling: pandas is used for in-memory data manipulation.

Database: SQLAlchemy provides the engine for connecting to an SQLite database, which stores all transaction and inventory data.

Why pydantic-ai?
The pydantic-ai framework was selected for several key advantages that are well-suited for this business-oriented, multi-agent system:

Structured Data Models: By using Pydantic models for agent inputs and outputs (e.g., InventoryResponse), the framework enforces strict data validation, ensuring reliability and consistency between agents.

Declarative and Clear: Defining agents with explicit system prompts, tools, and output types makes the role and capabilities of each agent transparent and easy to debug.

Simplified Orchestration: The framework allows for a clean workflow where agents are called in a logical sequence, passing strongly-typed data without the need for complex, external state management.

Suggestions for Improvement
Activate Business Advisor Agent: The code defines a toolset_business_advisor_agent but it is never used in the workflow. This agent could be integrated to provide strategic insights, such as identifying trends or suggesting pricing adjustments based on financial reports.

Enhanced Context Management: The current WorkflowContext is simple. It could be expanded to maintain a more detailed state across the workflow, including tracking which agent has processed the request and any intermediate results.

Improved Error Handling: The workflow could be made more resilient. For example, if an agent fails, a fallback mechanism could be implemented to either retry the step or gracefully notify the user.

Dynamic Customer Interaction: A dedicated "Customer Agent" could be introduced to handle more interactive conversations, such as clarifying ambiguous requests or negotiating prices, rather than following a fixed workflow.