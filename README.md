# DSPy Agent with MLflow Tracing - Lesson 3

This repository contains Lesson 3 of the DSPy tutorial series, focusing on debugging DSPy agents using MLflow tracing. The lesson demonstrates building an intelligent airline customer service agent using the DSPy ReAct framework.

## Overview

The project showcases how to:
- Build an intelligent agent using DSPy's ReAct (Reasoning and Acting) framework
- Implement MLflow tracing for debugging and monitoring agent behavior
- Create a customer service agent that can handle flight bookings, cancellations, and inquiries
- Use structured data models with Pydantic for type safety

## Features

### Airline Customer Service Agent
The agent can handle various customer service tasks including:
- **Flight Search**: Find available flights by date, origin, and destination
- **Flight Booking**: Book flights for users and generate confirmation numbers
- **Itinerary Management**: Retrieve and cancel existing bookings
- **User Management**: Look up user profiles and information
- **Ticket Filing**: Create support tickets for requests that can't be handled automatically

### MLflow Integration
- **Automatic Logging**: All agent interactions are automatically logged to MLflow
- **Tracing**: Complete execution traces for debugging agent decision-making
- **Experiment Tracking**: Organized tracking of different agent runs and experiments

## Technical Components

### Data Models (Pydantic)
- `Date`: Structured date and time representation
- `UserProfile`: User information (ID, name, email)
- `Flight`: Flight details (ID, schedule, route, pricing)
- `Itinerary`: Complete booking information
- `Ticket`: Customer support ticket structure

### Database Simulation
The project includes mock databases for:
- User profiles (Adam, Bob, Chelsie, David)
- Flight inventory with various routes and times
- Booking itineraries
- Support tickets

### Available Tools
The agent has access to the following tools:
1. `fetch_flight_info()` - Search for flights by criteria
2. `fetch_itinerary()` - Retrieve booking details
3. `pick_flight()` - Select optimal flight from search results
4. `book_itinerary()` - Create new flight bookings
5. `cancel_itinerary()` - Cancel existing bookings
6. `get_user_info()` - Look up user profiles
7. `file_ticket()` - Create support tickets

## Setup and Installation

### Prerequisites
- Python 3.8+
- OpenAI API key
- MLflow setup

### Required Dependencies
```bash
pip install dspy mlflow openai pydantic
```

### Configuration
1. Set up your OpenAI API key (handled by `helper.py`)
2. Configure MLflow tracking URI
3. Initialize the DSPy language model with GPT-4o-mini

## Usage

### Running the Notebook
1. Start the Jupyter notebook environment
2. Run all cells in sequence
3. The agent will be configured with MLflow autologging enabled
4. Test the agent with sample requests like:
   ```python
   result = react(user_request="please help me book a flight from SFO to JFK on 09/01/2025, my name is Adam")
   ```

### Example Interactions
The agent can handle natural language requests such as:
- "Book a flight from SFO to JFK on September 1st, 2025 for Adam"
- "Cancel my booking with confirmation number ABC123"
- "Show me my itinerary for confirmation XYZ789"
- "Find flights from San Francisco to Orange County"

## MLflow Debugging

### Viewing Traces
- The notebook displays MLflow traces inline
- Click "View in MLflow UI" for full-screen trace visualization
- Traces show complete agent reasoning and tool usage

### Experiment Organization
- All runs are organized under the "dspy_lesson_3" experiment
- Each agent interaction creates a detailed trace
- Tool calls and responses are logged for analysis

## Project Structure

```
react agent dspy/
├── Lesson_3.ipynb          # Main tutorial notebook
├── helper.py               # Utility functions for API keys and MLflow setup
├── requirements.txt        # Python dependencies
└── README.md              # This file
```

## Learning Objectives

By working through this lesson, you will learn to:
1. Implement a multi-tool ReAct agent using DSPy
2. Structure complex data with Pydantic models
3. Debug agent behavior using MLflow tracing
4. Handle real-world customer service scenarios
5. Monitor and analyze agent performance

## Key Concepts

### DSPy ReAct Framework
The ReAct (Reasoning and Acting) framework enables agents to:
- Reason about what actions to take
- Execute tools based on reasoning
- Process tool results and continue reasoning
- Provide comprehensive responses to users

### MLflow Tracing Benefits
- **Visibility**: See exactly how the agent makes decisions
- **Debugging**: Identify issues in agent reasoning or tool usage
- **Optimization**: Analyze performance patterns for improvements
- **Reproducibility**: Track and replay agent interactions

## Notes

- The notebook takes approximately 30 seconds to initialize
- This is part of a larger DSPy tutorial series
- The agent uses simulated data for demonstration purposes
- All flight bookings and user data are mock implementations

## Support

For additional help and resources:
- Check the "Appendix – Tips, Help, and Download" lesson
- Access helper files through the notebook's File menu
- Use the MLflow UI for detailed trace analysis

## Next Steps

After completing this lesson, consider:
- Experimenting with different prompts and user scenarios
- Analyzing MLflow traces to understand agent decision patterns
- Extending the agent with additional tools and capabilities
- Exploring more complex multi-step reasoning scenarios