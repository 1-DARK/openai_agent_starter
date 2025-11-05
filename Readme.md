# Basic OpenAI Agent

A simple TypeScript project demonstrating the basics of using OpenAI's Agents SDK to create an AI assistant.

## Description

This project showcases a minimal setup for creating and running an OpenAI agent using TypeScript. The agent is configured as a helpful assistant that can respond to queries, with an example that generates a haiku about recursion in programming.

## Prerequisites

- Node.js (v14 or higher recommended)
- npm or yarn
- OpenAI API key

## Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd 01_basic
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the root directory and add your OpenAI API key:
```bash
OPENAI_API_KEY=your_api_key_here
```

## Project Structure

```
01_basic/
├── src/
│   └── index.ts       # Main application entry point
├── .env               # Environment variables (API keys)
├── .gitignore         # Git ignore rules
├── package.json       # Project dependencies and scripts
├── tsconfig.json      # TypeScript configuration
└── Readme.md          # This file
```

## Usage

### Development Mode (with auto-reload)
```bash
npm run dev
```

### Production Mode
```bash
npm start
```



## Dependencies

### Production
- **@openai/agents** (^0.2.1) - OpenAI's agents SDK
- **dotenv** (^17.2.3) - Environment variable management
- **nodemon** (^3.1.10) - Development auto-reloader
- **zod** (^3.25.76) - TypeScript-first schema validation

### Development
- **ts-node** (^10.9.2) - TypeScript execution engine
- **typescript** (^5.9.3) - TypeScript compiler

## Configuration

The project uses ES modules (`"type": "module"` in package.json) and TypeScript. Configuration can be modified in:
- `tsconfig.json` - TypeScript compiler options
- `.env` - Environment variables


