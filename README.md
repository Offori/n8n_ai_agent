# Build Your First AI Agent with n8n

This repository walks you through the process of building a free AI agent using [n8n](https://n8n.io/) to automate tasks such as chasing overdue payments for your business. No coding is required, and the entire process is cost-free when self-hosted with Docker.

## Overview

- **Goal**: Create an AI agent to automate chasing overdue payments.
- **Tools Used**: n8n (workflow automation), Docker (self-hosting), Gmail, QuickBooks, and ChatGPT for prompt creation.
- **AI Features**: 
  - Reasoning (can determine the best way to achieve a goal).
  - Tool access (interact with external apps like QuickBooks and Gmail).
  - Memory (remembers previous tasks).

## Prerequisites

- **Docker**: To self-host n8n.
- **n8n Account**: Sign up for an n8n account (free for up to 1,000 workflow executions).
- **Google Account**: For Gmail integration.
- **QuickBooks Account**: For accessing overdue invoices (optional, replace with any app integration).

## Getting Started

### Step 1: Install Docker Desktop

1. Visit the [Docker Desktop website](https://www.docker.com/products/docker-desktop) and download the appropriate version for your operating system.
2. Install Docker and restart your machine if required.
3. If you're on Windows, enable WSL (Windows Subsystem for Linux) when prompted.

### Step 2: Set Up n8n in Docker

1. Open the **Command Prompt** (CMD).
2. Run the following command to create a Docker volume:

    ```bash
    docker volume create n8n_data
    ```

3. Next, run the command to start Docker:

    ```bash
    docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
    ```
    if port issue
   ```bash
   netstat -ano | findstr :5678
   ```
    change the port
   ```bash
   docker run -it --rm --name n8n -p 5679:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
  ```

5. Open a browser and visit `http://localhost:5678` to access n8n.
6. Create an account on n8n and get started on the dashboard.

### Step 3: Create Your First Workflow

1. Once logged in, click on "Create New Workflow".
2. Explore templates by clicking on the "Templates" button and search for "AI" templates to get started quickly.

### Step 4: Configure Your AI Agent

The AI agent has three main components:

1. **Chat Model (LLM)**:
   - Choose an AI model (e.g., Gemini) to power the agent.
   - Obtain an API key for the model and integrate it with n8n.
   
2. **Memory**:
   - Set up a memory node to allow the agent to store past tasks and learn over time.

3. **Tools**:
   - Configure external tools like Gmail and QuickBooks.
   - For example, set up QuickBooks integration to fetch overdue invoices, and Gmail for sending payment reminders.

### Step 5: Automate Overdue Payment Reminders

1. **Fetch Overdue Invoices**:
   - Use the QuickBooks Online tool to fetch overdue invoices and filter them by due date.

2. **Send Payment Reminders**:
   - Set up an email node (Gmail) to send reminders to customers with overdue invoices.
   - Include dynamic fields for the email body, recipient, and subject.

### Step 6: Debugging and Testing

1. Run the workflow and observe logs to see if any errors arise.
2. If there are issues, adjust the agent’s logic and parameters.
3. Use n8n's "split" node to properly handle multiple outputs (e.g., multiple overdue invoices).
4. Add a "Human in the Loop" process for email approvals via Discord, ensuring emails are reviewed before sending.

### Step 7: Final Testing

- Test the workflow end-to-end.
- Approve or reject payment reminders via Discord and see the emails being sent accordingly.

## Conclusion

By following this guide, you will have created an AI agent that automates tasks such as sending payment reminders and interacting with external applications like QuickBooks and Gmail, all without writing any code!

## Additional Resources

- [n8n Documentation](https://n8n.io/docs)
- [QuickBooks API Integration](https://developer.intuit.com/app/developer/qbdesktop/docs/get-started)
- [Google App Passwords](https://support.google.com/accounts/answer/185833?hl=en)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

