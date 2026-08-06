# AI Customer Request Router

## Problem

Customer support teams receive customer emails that must be manually
read, classified, and forwarded to the appropriate department.

## Solution

An n8n workflow that automatically:

1. Receives customer emails
2. Extracts customer information
3. Normalizes the incoming data
4. Uses an AI Agent to classify the request
5. Determines the responsible department
6. Determines request priority
7. Routes the request
8. Sends an internal notification
9. Sends an acknowledgment to the customer

## Architecture

Email
↓
Data Normalization
↓
AI Classification
↓
Structured Output
↓
Business Routing
↓
Department Notification
↓
Customer Acknowledgment

## AI Output

{
  "request_type": "...",
  "department": "...",
  "priority": "...",
  "requested_action": "..."
}

## Technologies

- n8n
- Gmail
- AI Agent
- LLM
- JavaScript
- Structured JSON
- Switch routing

## Current Status

Day 1 — Working MVP

## Future Improvements

- Input validation
- Duplicate detection
- Error handling
- Audit logging
- Human approval
- Multiple departments
- RAG-based business policies
- Monitoring
