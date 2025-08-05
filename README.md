# Weather MCP Server

A Model Context Protocol (MCP) server that provides weather information using the National Weather Service API.

## Features

- **Weather Forecast**: Get detailed weather forecasts for any location using coordinates
- **Weather Alerts**: Retrieve active weather alerts for US states
- **Real-time Data**: Uses National Weather Service API for accurate, up-to-date information

## Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd build_mcpserver
```

2. Install dependencies:

```bash
npm install
```

3. Build the project:

```bash
npm run build
```

## Usage

### Development

```bash
npm run dev
```

### Production

```bash
npm run build
node build/index.js
```

## MCP Tools

### get_forecast

Get weather forecast for a specific location.

**Parameters:**

- `latitude` (number): Latitude of the location (-90 to 90)
- `longitude` (number): Longitude of the location (-180 to 180)

**Example:**

```json
{
  "name": "get_forecast",
  "arguments": {
    "latitude": 34.0522,
    "longitude": -118.2437
  }
}
```

### get_alerts

Get weather alerts for a US state.

**Parameters:**

- `state` (string): Two-letter state code (e.g., "CA", "NY")

**Example:**

```json
{
  "name": "get_alerts",
  "arguments": {
    "state": "CA"
  }
}
```

## Configuration

### Cursor IDE Integration

Add the following to your `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "weather": {
      "command": "node",
      "args": ["/path/to/build_mcpserver/build/index.js"]
    }
  }
}
```

## API Reference

This server uses the National Weather Service API:

- Base URL: `https://api.weather.gov`
- Documentation: [National Weather Service API](https://www.weather.gov/documentation/services-web-api)

## Development

### Project Structure

```
build_mcpserver/
├── src/
│   └── index.ts          # Main MCP server implementation
├── build/
│   └── index.js          # Compiled JavaScript output
├── package.json          # Dependencies and scripts
├── tsconfig.json         # TypeScript configuration
└── README.md            # This file
```

### Scripts

- `npm run build`: Compile TypeScript to JavaScript
- `npm run dev`: Build and run in development mode

## Dependencies

- `@modelcontextprotocol/sdk`: MCP SDK for server implementation
- `zod`: Schema validation for parameters
- `typescript`: TypeScript compiler

## License

This project is open source and available under the MIT License.
