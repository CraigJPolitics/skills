# Documentation Search Skill

## Purpose
This skill enables efficient searching and retrieval of programming documentation, API references, and code examples from the web using Playwright browser automation.

## Capabilities
- Navigate to documentation websites (e.g., MDN, Stack Overflow, GitHub docs, framework-specific docs)
- Search for specific API methods, functions, or patterns
- Extract code examples and implementation patterns
- Compare multiple documentation sources
- Save relevant snippets for later reference

## Usage Instructions

### 1. Identify the Documentation Need
When you encounter an unknown library, framework, or API:
- Determine the exact library/package name
- Identify the specific functionality you need to research
- Note any version constraints

### 2. Use Context7 MCP Tools (Primary Method)
Before using web scraping, always try the Context7 MCP tools first:
- Call `mcp--context7--resolve-library-id` to find the library
- Call `mcp--context7--query-docs` to get documentation

### 3. Fallback to Playwright Web Search
When Context7 doesn't have the documentation:
- Navigate to official documentation sites
- Search for relevant sections
- Extract code examples and API information

### 4. Search Patterns
Common documentation sources to check:
- Official framework docs (React, Vue, Next.js, etc.)
- MDN Web Docs for web APIs
- GitHub repositories for library-specific docs
- Stack Overflow for implementation examples
- Vercel/Netlify docs for deployment

### 5. Extract and Apply
- Copy relevant code examples
- Note any version-specific syntax
- Document any gotchas or edge cases
- Apply findings to the current coding task

## Example Workflow
1. User needs to implement authentication with JWT
2. Search Context7 for "jsonwebtoken" or "jwt auth"
3. If not found, navigate to npmjs.com or GitHub
4. Extract usage patterns and code examples
5. Apply to the current project

## Limitations
- Always respect robots.txt and terms of service
- Rate limit requests to avoid blocking
- Prefer official documentation over third-party sources
- Verify information across multiple sources when possible
